# Server Pattern

The log, the wake signal, and the route, on Bun + Fastify 5 + TypeScript. The code here
was run on Bun 1.4.3 and Fastify 5.12.

## Contents

- [How It Fits Together](#how-it-fits-together)
- [The Feed](#the-feed)
- [The Log on SQLite](#the-log-on-sqlite)
- [The Route](#the-route)
- [Wiring It Up](#wiring-it-up)
- [More Than One Process](#more-than-one-process)
- [Testing](#testing)
- [Sources](#sources)

## How It Fits Together

| Piece | Job |
|-------|-----|
| `LiveLog` | The durable log, in the service's own database |
| `Waker` | Wakes sleeping requests when a scope changes. Carries no event |
| `LiveFeed` | Reads the log for both forms, stream and JSON |
| Route | Checks access, counts held requests, picks the form, sets headers |

Each connection **pulls** from the log at its own pace. Nothing pushes events into a queue per
client. That one choice settles three problems:

- **Backpressure.** A slow client simply reads later. No queue grows in memory.
- **Replay and live are the same code.** Both are "read after my cursor".
- **A lost wake costs one heartbeat at most**, because each heartbeat reads the log again.

## The Feed

```typescript
// src/live/feed.ts
export interface LiveEvent {
  id: string // the cursor of this event
  type: string // what kind of change: 'order.updated'
  subjects: Record<string, string> // which records: { order: '42' }
  at: string // ISO 8601
}

export interface Batch {
  events: LiveEvent[]
  cursor: string // carry on from here
  reset: boolean // the old cursor is unusable: read everything afresh
}

/** The durable log. Implement it on the service's own database. */
export interface LiveLog {
  bounds(scope: string): Promise<{ floor: number; head: number }>
  read(scope: string, after: number, limit: number): Promise<LiveEvent[]>
}

/** Wakes sleeping requests. Carries a scope name, never an event. */
export class Waker {
  private sleepers = new Map<string, Set<() => void>>()

  /** Start listening for a wake now; await `done` later. */
  arm(scope: string, ms: number, signal: AbortSignal) {
    const { promise: done, resolve } = Promise.withResolvers<void>()
    const cancel = () => {
      clearTimeout(timer)
      signal.removeEventListener('abort', cancel)
      const set = this.sleepers.get(scope)
      set?.delete(cancel)
      if (set?.size === 0) this.sleepers.delete(scope)
      resolve()
    }
    const timer = setTimeout(cancel, ms)
    signal.addEventListener('abort', cancel)
    const set = this.sleepers.get(scope) ?? new Set()
    this.sleepers.set(scope, set.add(cancel))
    if (signal.aborted) cancel()
    return { done, cancel }
  }

  wake(scope: string) {
    for (const cancel of this.sleepers.get(scope) ?? []) cancel()
  }

  wakeAll() {
    for (const scope of this.sleepers.keys()) this.wake(scope)
  }

  get size() {
    let n = 0
    for (const set of this.sleepers.values()) n += set.size
    return n
  }
}

export class LiveFeed {
  constructor(
    readonly log: LiveLog,
    readonly waker = new Waker(),
  ) {}

  /** Everything after `cursor`. With no cursor: no events, just the cursor for now. */
  async after(scope: string, cursor: string | undefined, limit = 500): Promise<Batch> {
    const { floor, head } = await this.log.bounds(scope)
    if (cursor === undefined) return { events: [], cursor: String(head), reset: false }

    const seq = /^\d{1,15}$/.test(cursor) ? Number(cursor) : -1
    // Older than the log keeps, or ahead of it (a restored or rebuilt database).
    if (seq < floor || seq > head) return { events: [], cursor: String(head), reset: true }

    const events = await this.log.read(scope, seq, limit)
    return { events, cursor: events.at(-1)?.id ?? cursor, reset: false }
  }

  /**
   * The JSON form: answer at once if there is news, else hold up to `waitMs`.
   * Null means access was lost while the request was held.
   */
  async poll(
    scope: string,
    cursor: string | undefined,
    opts: { waitMs: number; signal: AbortSignal; allowed: () => Promise<boolean> },
  ): Promise<Batch | null> {
    const { waitMs, signal, allowed } = opts
    const deadline = Date.now() + waitMs
    for (;;) {
      const nap = this.waker.arm(scope, Math.max(0, deadline - Date.now()), signal)
      try {
        if (!(await allowed())) return null
        const batch = await this.after(scope, cursor)
        const waiting = cursor !== undefined && !batch.reset && batch.events.length === 0
        if (!waiting || Date.now() >= deadline || signal.aborted) return batch
        await nap.done
      } finally {
        nap.cancel()
      }
    }
  }

  /** The stream form: one text/event-stream body. */
  async *stream(
    scope: string,
    cursor: string | undefined,
    opts: { heartbeatMs: number; signal: AbortSignal; allowed: () => Promise<boolean> },
  ): AsyncGenerator<string> {
    const { heartbeatMs, signal, allowed } = opts
    // Spread reconnects out, so a restart does not bring every client back at once.
    yield `retry: ${1000 + Math.floor(Math.random() * 3000)}\n\n`

    while (!signal.aborted) {
      // Arm before reading. The other order loses an event that lands in between.
      const nap = this.waker.arm(scope, heartbeatMs, signal)
      try {
        if (!(await allowed())) return // ends the stream; the reconnect gets the 401 or 403
        const batch = await this.after(scope, cursor)
        if (cursor === undefined || batch.reset) {
          yield frame(batch.cursor, {}, batch.reset ? 'reset' : 'ready')
        }
        for (const event of batch.events) yield frame(event.id, event)
        const quiet = cursor === batch.cursor
        cursor = batch.cursor
        if (!quiet) continue // there may be more to read
        yield ': keep-alive\n\n'
        await nap.done
      } finally {
        nap.cancel()
      }
    }
  }
}

function frame(id: string, data: unknown, event?: string) {
  // JSON.stringify never emits a raw newline, so one data: line is enough.
  return `id: ${id}\n${event ? `event: ${event}\n` : ''}data: ${JSON.stringify(data)}\n\n`
}
```

Points that are easy to get wrong:

- **Arm the wake before reading the log.** If you read first, a change that lands before you
  start waiting is missed until the next heartbeat.
- **Send `ready` with an `id:` on a first connection.** The browser then has a cursor to
  resume from even if the connection drops before any change happens.
- **A cursor ahead of the log also gets `reset`.** That happens when a database is restored
  or rebuilt. If the restored log can grow past old cursors before clients return, put a
  log generation in the cursor as well (`g2.1042`). Clients must treat the cursor as opaque.

## The Log on SQLite

For a service that runs as one process.

```typescript
// src/live/sqlite-log.ts
import type { Database } from 'bun:sqlite'
import type { LiveEvent, LiveLog, Waker } from './feed'

export const schema = `
  CREATE TABLE IF NOT EXISTS live_scopes (
    scope TEXT PRIMARY KEY,
    head  INTEGER NOT NULL,           -- newest cursor handed out
    floor INTEGER NOT NULL DEFAULT 0  -- newest cursor pruned away
  );
  CREATE TABLE IF NOT EXISTS live_events (
    scope    TEXT NOT NULL,
    seq      INTEGER NOT NULL,
    type     TEXT NOT NULL,
    subjects TEXT NOT NULL,
    at       TEXT NOT NULL,
    PRIMARY KEY (scope, seq)
  );
  CREATE INDEX IF NOT EXISTS live_events_at ON live_events (at);
`

type Row = { seq: number; type: string; subjects: string; at: string }

export class SqliteLiveLog implements LiveLog {
  constructor(
    private db: Database,
    private waker: Waker,
  ) {}

  /** Call inside the db.transaction() that makes the change, so both land or neither does. */
  append(scope: string, type: string, subjects: Record<string, string>) {
    const { head } = this.db
      .query<{ head: number }, [string]>(
        `INSERT INTO live_scopes (scope, head) VALUES (?, 1)
         ON CONFLICT (scope) DO UPDATE SET head = head + 1 RETURNING head`,
      )
      .get(scope)!
    this.db
      .query('INSERT INTO live_events (scope, seq, type, subjects, at) VALUES (?, ?, ?, ?, ?)')
      .run(scope, head, type, JSON.stringify(subjects), new Date().toISOString())
    // bun:sqlite transactions are synchronous, so a microtask runs after the commit.
    queueMicrotask(() => this.waker.wake(scope))
  }

  async bounds(scope: string) {
    return (
      this.db
        .query<{ floor: number; head: number }, [string]>(
          'SELECT floor, head FROM live_scopes WHERE scope = ?',
        )
        .get(scope) ?? { floor: 0, head: 0 }
    )
  }

  async read(scope: string, after: number, limit: number): Promise<LiveEvent[]> {
    return this.db
      .query<Row, [string, number, number]>(
        `SELECT seq, type, subjects, at FROM live_events
         WHERE scope = ? AND seq > ? ORDER BY seq LIMIT ?`,
      )
      .all(scope, after, limit)
      .map((r) => ({ id: String(r.seq), type: r.type, subjects: JSON.parse(r.subjects), at: r.at }))
  }

  /** Run on a timer. `floor` moves with the delete, so old cursors get a reset. */
  prune(before: Date) {
    this.db.transaction(() => {
      const cutoff = before.toISOString()
      this.db
        .query(
          `UPDATE live_scopes SET floor = gone.seq
           FROM (SELECT scope, MAX(seq) AS seq FROM live_events WHERE at < ? GROUP BY scope) AS gone
           WHERE live_scopes.scope = gone.scope`,
        )
        .run(cutoff)
      this.db
        .query(
          `DELETE FROM live_events WHERE seq <=
             (SELECT floor FROM live_scopes s WHERE s.scope = live_events.scope)`,
        )
        .run()
    })()
  }
}
```

Write the notice inside the transaction that makes the change:

```typescript
db.transaction(() => {
  db.query('UPDATE orders SET status = ? WHERE id = ?').run('shipped', '42')
  liveLog.append('acme', 'order.updated', { order: '42' })
})()
```

`floor` is what makes `reset` work. Without it, a pruned log looks the same as a quiet one,
and an old client silently misses changes.

## The Route

One URL per scope. The `Accept` header picks the form.

```typescript
// src/live/routes.ts
import { Readable } from 'node:stream'
import type { FastifyPluginAsync, FastifyReply, FastifyRequest } from 'fastify'
import type { LiveFeed } from './feed'

interface LiveRouteOptions {
  feed: LiveFeed
  /** The same check the read routes make, from live state. */
  canRead: (request: FastifyRequest, scope: string) => Promise<boolean>
  principalId: (request: FastifyRequest) => string
  heartbeatMs?: number
  maxHeldPerPrincipal?: number
  /** False on a host that cannot hold a stream. Every answer is then JSON. */
  streams?: boolean
}

type Live = { Params: { scope: string }; Querystring: { after?: string; wait?: number } }

const liveRoutes: FastifyPluginAsync<LiveRouteOptions> = async (fastify, opts) => {
  const { feed, canRead, principalId, streams = true } = opts
  const { heartbeatMs = 15_000, maxHeldPerPrincipal = 20 } = opts
  const closing = new AbortController()
  const held = new Map<string, number>()

  // Held requests would otherwise keep fastify.close() waiting.
  fastify.addHook('preClose', async () => closing.abort())

  /** Check access and take a slot. Returns the signal that ends the request, or null if refused. */
  async function admit(request: FastifyRequest<Live>, reply: FastifyReply) {
    if (!(await canRead(request, request.params.scope))) {
      reply.code(403).send({ error: 'forbidden' })
      return null
    }
    const who = principalId(request)
    const count = held.get(who) ?? 0
    if (count >= maxHeldPerPrincipal) {
      reply.code(429).header('retry-after', '5').send({ error: 'too_many_streams' })
      return null
    }
    const gone = new AbortController()
    // The client may have left during the await above; 'close' will not fire again.
    if (reply.raw.destroyed) gone.abort()
    else {
      held.set(who, count + 1)
      reply.raw.once('close', () => {
        gone.abort()
        const left = (held.get(who) ?? 1) - 1
        if (left > 0) held.set(who, left)
        else held.delete(who)
      })
    }
    return AbortSignal.any([gone.signal, closing.signal])
  }

  fastify.get<Live>(
    '/:scope',
    {
      exposeHeadRoute: false, // a HEAD twin would run the stream with nobody reading it
      schema: {
        querystring: {
          type: 'object',
          properties: {
            after: { type: 'string' },
            wait: { type: 'integer', minimum: 0, maximum: 25, default: 0 },
          },
        },
      },
    },
    async (request, reply) => {
      const signal = await admit(request, reply)
      if (!signal) return reply

      const { scope } = request.params
      const { after, wait = 0 } = request.query
      // The header wins: a native reconnect repeats the original URL, stale ?after= and all.
      const header = request.headers['last-event-id']
      const cursor = typeof header === 'string' && header !== '' ? header : after

      const allowed = () => canRead(request, scope)

      if (!streams || !wantsStream(request.headers.accept)) {
        reply.header('cache-control', 'no-store')
        const batch = await feed.poll(scope, cursor, { waitMs: wait * 1000, signal, allowed })
        return batch ?? reply.code(403).send({ error: 'forbidden' })
      }

      reply
        .header('content-type', 'text/event-stream')
        .header('cache-control', 'no-store, no-transform')
        .header('incremental', '?1')
        .header('x-accel-buffering', 'no')
      return reply.send(
        Readable.from(feed.stream(scope, cursor, { heartbeatMs, signal, allowed })),
      )
    },
  )
}

/** Stream only for a client that names the type. A wildcard gets JSON, which anyone can read. */
export function wantsStream(accept = '') {
  const weight = (type: string) => {
    for (const range of accept.toLowerCase().split(',')) {
      const [name, ...params] = range.split(';').map((part) => part.trim())
      if (name === type) return Number(params.find((p) => p.startsWith('q='))?.slice(2) ?? 1)
    }
    return 0
  }
  const stream = weight('text/event-stream')
  return stream > 0 && stream >= weight('application/json')
}

export default liveRoutes
```

Why it is written this way:

- **Only a client that names `text/event-stream` gets a stream.** `curl` and `fetch()` send `*/*`
  by default. A script that never asked for a stream should not hang on one. When both types are
  named with equal weight, the stream wins, since the client said it can read it.
- **It never answers 406.** Any `Accept` it does not recognize gets JSON.
- **`streams: false` turns the stream off** for a host that cannot hold one. Clients follow by
  long poll without a change. If the host cannot hold a request at all, ignore `wait` as well: the
  clients slow down when empty answers come back at once.
- **There is no `Vary: Accept`.** Both answers are `no-store`, so no cache keeps either one. If you
  ever make the JSON form cacheable, add it.

- **An async generator in `Readable.from()`, sent with `reply.send()`.** Fastify pipes it, so
  the generator pauses when the socket is full. Hooks, CORS, and logging keep working, which
  they do not all do after `reply.hijack()`.
- **`reply.raw` `close` ends the generator.** Destroying the stream is not enough alone: a
  generator that is waiting on a promise cannot stop until the promise settles.
- **`exposeHeadRoute: false`.** Fastify adds a `HEAD` route for every `GET`. For a stream
  body it drains the stream, and this one never ends.
- **`preClose` ends held requests.** `fastify.close()` waits for requests in flight. Clients
  reconnect to the next process and resume.
- **`canRead` runs again on every pass, in both forms.** Losing access ends a stream within one
  heartbeat, and turns a held poll into a 403. Either way no further notice goes out. A poll that
  checks only when it arrives will hand one more notice to someone who was removed while it was
  held. The check must read live state. Do not compare against
  the principal that was resolved when the stream opened.

The `@fastify/sse` plugin is the official alternative (0.7.0 on 2026-12-31). It handles
framing and `Accept` negotiation, and it sends what you hand it. You still need the log, the
wake signal, and the resume logic, and with those in place the framing is one small function.

## Wiring It Up

```typescript
const waker = new Waker()
const liveLog = new SqliteLiveLog(db, waker)
const feed = new LiveFeed(liveLog, waker)

await fastify.register(liveRoutes, {
  prefix: '/api/live',
  feed,
  canRead: async (request, scope) => {
    const session = await resolveApiPrincipal(request) // live lookup, not request.principal
    return session !== null && (await memberships.has(session.principal.id, scope))
  },
  principalId: (request) => request.principal!.id,
})

const KEEP_MS = 7 * 24 * 60 * 60 * 1000
const pruner = setInterval(() => liveLog.prune(new Date(Date.now() - KEEP_MS)), 60 * 60 * 1000)
fastify.addHook('onClose', async () => clearInterval(pruner))
```

The global auth gateway from `jarvus-fastify` still runs first and answers 401. Declare a
capability on the route as you would on any other: an undeclared route needs the highest
privilege.

## More Than One Process

Two things change. The log must be shared, and a write in one process must wake requests held
by another. Keep the feed and the route as they are, and swap the log.

```typescript
// src/live/pg-log.ts
import type { SQL, TransactionSQL } from 'bun'
import type { LiveLog, Waker } from './feed'

export const schema = `
  CREATE TABLE IF NOT EXISTS live_scopes (
    scope text PRIMARY KEY,
    head  bigint NOT NULL,
    floor bigint NOT NULL DEFAULT 0
  );
  CREATE TABLE IF NOT EXISTS live_events (
    scope    text NOT NULL,
    seq      bigint NOT NULL,
    type     text NOT NULL,
    subjects jsonb NOT NULL,
    at       timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (scope, seq)
  );
  CREATE INDEX IF NOT EXISTS live_events_at ON live_events (at);
`

/** Call last in the transaction that makes the change: it locks the scope until commit. */
export async function append(
  tx: TransactionSQL,
  scope: string,
  type: string,
  subjects: Record<string, string>,
) {
  await tx`
    WITH next AS (
      INSERT INTO live_scopes (scope, head) VALUES (${scope}, 1)
      ON CONFLICT (scope) DO UPDATE SET head = live_scopes.head + 1
      RETURNING head
    )
    INSERT INTO live_events (scope, seq, type, subjects)
    SELECT ${scope}, head, ${type}, ${subjects}::jsonb FROM next`
  await tx.notify('live', scope) // delivered on commit; says where to look, not what changed
}

/** One listener per process. The last argument also runs after every reconnect. */
export function listen(sql: SQL, waker: Waker) {
  return sql.listen('live', (scope) => waker.wake(scope), () => waker.wakeAll())
}

export class PostgresLiveLog implements LiveLog {
  constructor(private sql: SQL) {}

  async bounds(scope: string) {
    const [row] = await this.sql`SELECT floor, head FROM live_scopes WHERE scope = ${scope}`
    return { floor: Number(row?.floor ?? 0), head: Number(row?.head ?? 0) }
  }

  async read(scope: string, after: number, limit: number) {
    const rows = await this.sql`
      SELECT seq, type, subjects, at FROM live_events
      WHERE scope = ${scope} AND seq > ${after} ORDER BY seq LIMIT ${limit}`
    return rows.map((r: { seq: string; type: string; subjects: Record<string, string>; at: Date }) => ({
      id: String(r.seq),
      type: r.type,
      subjects: r.subjects,
      at: r.at.toISOString(),
    }))
  }

  prune(before: Date) {
    return this.sql.begin(async (tx) => {
      await tx`
        UPDATE live_scopes s SET floor = gone.seq
        FROM (SELECT scope, max(seq) AS seq FROM live_events WHERE at < ${before} GROUP BY scope) gone
        WHERE s.scope = gone.scope`
      await tx`DELETE FROM live_events e USING live_scopes s
               WHERE e.scope = s.scope AND e.seq <= s.floor`
    })
  }
}
```

```typescript
const waker = new Waker()
const feed = new LiveFeed(new PostgresLiveLog(sql), waker)
await listen(sql, waker)

await sql.begin(async (tx) => {
  await tx`UPDATE orders SET status = 'shipped' WHERE id = ${id}`
  await append(tx, 'acme', 'order.updated', { order: id })
})
```

### Do not use a sequence for the cursor

`bigserial` and `IDENTITY` hand out numbers when a row is *inserted*, not when it *commits*:

1. Transaction A takes id 5 and keeps working.
2. Transaction B takes id 6 and commits.
3. A reader sees 6 and moves its cursor to 6.
4. A commits. Nobody asks for "after 5" again, so event 5 is lost.

Taking the number from the scope's row in `live_scopes` fixes this. The row stays locked until
commit, so the next writer in that scope waits, and numbers become visible in order. Two costs
follow:

- Writers in one scope queue behind each other. **Call `append` last** in the transaction, and
  keep slow work out of it.
- A transaction that appends to several scopes must take them in a fixed order, such as sorted
  by name. Otherwise two of them can deadlock.

### Rules for LISTEN/NOTIFY

- **Send the scope name only.** The payload limit is 8000 bytes, any session in the database
  can listen, and a notice that is dropped is gone. The log has none of these problems.
- **Notify inside the transaction.** Postgres delivers it on commit and drops it on rollback.
- **Listen on a direct connection.** PgBouncer's transaction pooling does not support `LISTEN`.
- **Catch up after a reconnect.** Notices sent while the listener was away are lost. The third
  argument to Bun's `sql.listen()` runs after each reconnect, and `wakeAll()` there makes every
  held request look again.

If there is no Postgres, any broadcast signal will do (Redis pub/sub, for example). The rule is
the same: it wakes, and the log informs.

## Testing

`fastify.inject()` waits for the whole response, and this one does not end. Listen on port 0
and read with `fetch()`:

```typescript
const base = await app.listen({ port: 0, host: '127.0.0.1' })
const stop = new AbortController()
const response = await fetch(`${base}/api/live/acme`, {
  headers: { accept: 'text/event-stream', 'last-event-id': '1041' },
  signal: stop.signal,
})
```

Keep a reference to every `response` until the test is over. Bun can close the connection when
an unread one is garbage-collected, which looks just like a server bug.

Tests worth having:

- Drop and resume repeatedly while a writer runs. Expect every event once, in order.
- Each `Accept` value in the table in `SKILL.md` gets the right form.
- Both forms return the same events and cursors.
- A cursor that is pruned, too new, or malformed gets `reset`.
- After clients leave, nothing is still held.
- Access removed mid-stream ends it, and the reconnect is refused. Access removed while a poll is
  held gives 403, not the notice.
- `app.close()` finishes promptly with a stream and a poll open.
- No notice contains record content.

## Sources

- [HTML Standard: server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [RFC 9110 section 12.5.1: Accept](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.1)
- [Fastify: Reply](https://fastify.dev/docs/latest/Reference/Reply/) and [Hooks](https://fastify.dev/docs/latest/Reference/Hooks/)
- [Bun: SQL, including LISTEN/NOTIFY](https://bun.com/docs/runtime/sql)
- [PostgreSQL: NOTIFY](https://www.postgresql.org/docs/current/sql-notify.html), [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html), and [sequence functions](https://www.postgresql.org/docs/current/functions-sequence.html)
- [PgBouncer: feature map for pooling modes](https://www.pgbouncer.org/features.html)
- [`@fastify/sse`](https://github.com/fastify/sse)
