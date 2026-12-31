# Client Pattern

How a page follows the feed. The code here was run in Chrome 157 with React 19.3 and TanStack
Query 5, against the server in [server.md](server.md).

## Contents

- [Which Client](#which-client)
- [What the Browser Does for You, and What It Does Not](#what-the-browser-does-for-you-and-what-it-does-not)
- [The Two Subscribers](#the-two-subscribers)
- [Parsing the Stream](#parsing-the-stream)
- [The React Hook](#the-react-hook)
- [Using the Hook](#using-the-hook)
- [Sources](#sources)

## Which Client

| Situation | Client |
|-----------|--------|
| The session is a same-origin cookie, or the network supplies identity | `EventSource` |
| The request needs a header, such as a bearer token | `fetch()` |
| The request needs a method other than `GET`, or a body | `fetch()` |
| You must notice a connection that died silently | `fetch()` |

`EventSource` takes a URL and `withCredentials`, and nothing else. It cannot set headers. Do
not work around that with `?token=`.

## What the Browser Does for You, and What It Does Not

`EventSource` parses the stream, remembers the last `id:`, and reconnects after the `retry:`
time with a `Last-Event-ID` header. Three limits matter:

1. **It gives up for good on any response that is not a 200 `text/event-stream`.** A dropped
   connection is retried. One 502 or 503 during a deploy is not: `readyState` becomes `CLOSED`
   and the page goes quiet until a reload. You must open a new one.
2. **A new `EventSource` starts with no cursor.** `Last-Event-ID` belongs to the object, so
   pass the cursor as `?after=` when you replace it.
3. **It hides heartbeats and the reason it failed.** A page cannot tell a quiet stream from a dead
   one, or a 401 from a 503, or either from a server that answered with JSON.

The server prefers the header over `?after=`. After a drop, the browser repeats the original
URL, so its `?after=` is out of date and the header is right.

## The Two Subscribers

Both have the same signature, so the hook does not care which it gets. Both also follow the feed
when the server answers with JSON, because [the server always may](../SKILL.md#one-url-two-forms).

```typescript
// src/lib/live.ts
import { parseEventStream } from './parse'

export interface LiveEvent {
  id: string
  type: string
  subjects: Record<string, string>
  at: string
}

interface Batch {
  events: LiveEvent[]
  cursor: string
  reset: boolean
}

export interface LiveHandlers {
  /** Where to resume. Undefined on the first connection. */
  cursor?: string
  onCursor: (cursor: string) => void
  /** First connection, or the cursor was too old: read everything on screen afresh. */
  onRefresh: () => void
  onEvent: (event: LiveEvent) => void
  /** 401 or 403. The feed has stopped. */
  onDenied: (status: number) => void
}

/** Follows the feed until the returned function is called. */
export type Subscribe = (url: string, handlers: LiveHandlers) => () => void

const WAIT_S = 25 // the longest hold the server allows
const SILENCE_MS = 40_000 // give up on a quieter connection; keep above the wait and heartbeat
const MIN_GAP_MS = 5_000 // pace for a server that answers at once with nothing

const sleep = (ms: number, signal: AbortSignal) =>
  new Promise<void>((resolve) => {
    const done = () => {
      clearTimeout(timer)
      signal.removeEventListener('abort', done)
      resolve()
    }
    const timer = setTimeout(done, ms)
    signal.addEventListener('abort', done)
    if (signal.aborted) done()
  })

/** Shared by both subscribers: the cursor, the JSON form, and the retry loop. */
class Follower {
  readonly stop = new AbortController()
  cursor: string | undefined
  private failures = 0

  constructor(
    private url: string,
    readonly handlers: LiveHandlers,
  ) {
    this.cursor = handlers.cursor
  }

  href(query: Record<string, string> = {}) {
    const full = new URL(this.url, location.href)
    if (this.cursor !== undefined) query.after = this.cursor
    for (const [key, value] of Object.entries(query)) full.searchParams.set(key, value)
    return full.href
  }

  moveTo(cursor: string) {
    this.cursor = cursor
    this.failures = 0
    this.handlers.onCursor(cursor)
  }

  /** False means access is gone and the feed has stopped. Other failures throw. */
  check(response: Response) {
    if (response.status === 401 || response.status === 403) {
      this.stop.abort()
      this.handlers.onDenied(response.status)
      return false
    }
    if (response.status !== 200) {
      void response.body?.cancel()
      throw new Error(`live feed answered ${response.status}`)
    }
    this.failures = 0
    return true
  }

  /** Apply a JSON answer. Returns how long to wait before asking again. */
  async applyJson(response: Response, startedAt: number) {
    const batch = (await response.json()) as Batch
    if (this.stop.signal.aborted) return 0
    const refresh = this.cursor === undefined || batch.reset
    this.moveTo(batch.cursor)
    if (refresh) this.handlers.onRefresh()
    for (const event of batch.events) this.handlers.onEvent(event)
    const quiet = !refresh && batch.events.length === 0
    return quiet ? Math.max(0, MIN_GAP_MS - (Date.now() - startedAt)) : 0
  }

  /** Repeat `step`, which resolves to a pause in ms. Back off with jitter when it throws. */
  async run(step: () => Promise<number>) {
    const { signal } = this.stop
    while (!signal.aborted) {
      let pause: number
      try {
        pause = await step()
      } catch {
        pause = Math.min(30_000, 1000 * 2 ** this.failures++) * (0.5 + Math.random() / 2)
      }
      await sleep(pause, signal)
    }
  }
}

/** Default: same-origin cookies, or identity supplied by the network. */
export const subscribeNative: Subscribe = (url, handlers) => {
  const follower = new Follower(url, handlers)
  const { signal } = follower.stop

  /** Resolves when the browser gives up, which it does on anything but a 200 event stream. */
  const stream = () =>
    new Promise<void>((resolve) => {
      const source = new EventSource(follower.href())
      const finish = () => {
        source.close()
        signal.removeEventListener('abort', finish)
        resolve()
      }
      signal.addEventListener('abort', finish)
      const on = (type: string, handle: (e: MessageEvent<string>) => void) =>
        source.addEventListener(type, (e: MessageEvent<string>) => {
          follower.moveTo(e.lastEventId)
          handle(e)
        })
      on('ready', () => handlers.onRefresh())
      on('reset', () => handlers.onRefresh())
      on('message', (e) => handlers.onEvent(JSON.parse(e.data)))
      source.onerror = () => {
        // CONNECTING means the browser is already retrying by itself.
        if (source.readyState === EventSource.CLOSED) finish()
      }
    })

  void follower.run(async () => {
    await stream()
    if (signal.aborted) return 0
    // It cannot say why it gave up. One long poll finds out, and covers us meanwhile.
    const startedAt = Date.now()
    const response = await fetch(follower.href({ wait: String(WAIT_S) }), {
      headers: { accept: 'application/json' },
      cache: 'no-store',
      signal: AbortSignal.any([signal, AbortSignal.timeout(SILENCE_MS)]),
    })
    return follower.check(response) ? follower.applyJson(response, startedAt) : 0
  })
  return () => follower.stop.abort()
}

/** For a bearer token or any other request header. Called per request, so tokens stay fresh. */
export const createFetchSubscribe =
  (headers: () => Promise<Record<string, string>>): Subscribe =>
  (url, handlers) => {
    const follower = new Follower(url, handlers)
    const { signal } = follower.stop

    void follower.run(async () => {
      const startedAt = Date.now()
      const quiet = new AbortController()
      let timer = setTimeout(() => quiet.abort(), SILENCE_MS)
      try {
        // One request that works either way: a stream ignores `wait`, a JSON answer uses it.
        const response = await fetch(follower.href({ wait: String(WAIT_S) }), {
          headers: { ...(await headers()), accept: 'text/event-stream, application/json;q=0.9' },
          cache: 'no-store',
          signal: AbortSignal.any([signal, quiet.signal]),
        })
        if (!follower.check(response)) return 0
        const type = response.headers.get('content-type') ?? ''
        if (!type.startsWith('text/event-stream') || !response.body) {
          return await follower.applyJson(response, startedAt)
        }

        let retryMs = 2000
        const messages = parseEventStream(response.body, {
          onRetry: (ms) => (retryMs = ms),
          onBytes: () => {
            clearTimeout(timer)
            timer = setTimeout(() => quiet.abort(), SILENCE_MS)
          },
        })
        for await (const message of messages) {
          if (signal.aborted) return 0
          follower.moveTo(message.id)
          if (message.event === 'message') handlers.onEvent(JSON.parse(message.data))
          else if (message.event === 'ready' || message.event === 'reset') handlers.onRefresh()
        }
        return retryMs // the server ended the stream on purpose
      } finally {
        clearTimeout(timer)
      }
    })
    return () => follower.stop.abort()
  }
```

How each one falls back:

- **`fetch()`** names both types and always sends `wait`. A stream ignores `wait`. A JSON answer
  has already been held for it, so the client applies the batch and asks again. A server without
  streams costs it nothing extra.
- **`EventSource`** cannot read JSON, and closes without saying why. The subscriber then makes one
  long poll. That poll shows a 401 or 403, picks up any changes, and covers the page while it is
  held. Then it tries the stream again. After a deploy the stream comes back. On a server without
  streams this repeats, at the cost of one small extra request per poll. If that is your normal
  case, use `createFetchSubscribe` even when you need no headers.

A server that cannot hold a request answers at once with nothing. `MIN_GAP_MS` keeps that from
becoming a tight loop: the client then asks every five seconds.

## Parsing the Stream

Do not split chunks on `\n\n`. A chunk can end anywhere: inside a character, a line, or a CRLF
pair. Lines can end in LF, CR, or CRLF. Comments and unknown fields must be skipped, and an
unfinished event at the end must be dropped.

```typescript
// src/lib/parse.ts
export interface StreamMessage {
  event: string
  data: string
  id: string // the last id seen, as in EventSource's lastEventId
}

/** Parse a text/event-stream body as the HTML Standard says to. */
export async function* parseEventStream(
  body: ReadableStream<Uint8Array<ArrayBuffer>>,
  hooks: { onBytes?: () => void; onRetry?: (ms: number) => void; onId?: (id: string) => void } = {},
): AsyncGenerator<StreamMessage> {
  // Decodes UTF-8 across chunk boundaries and strips a leading byte order mark.
  const reader = body.pipeThrough(new TextDecoderStream()).getReader()
  let buffer = ''
  let skipLf = false // the last chunk ended in CR, so a leading LF belongs to it
  let event = ''
  let data = ''
  let id = ''
  try {
    for (;;) {
      const { done, value } = await reader.read()
      if (done) return // an event with no blank line after it is dropped, on purpose
      hooks.onBytes?.()
      buffer += skipLf && value.startsWith('\n') ? value.slice(1) : value
      if (value !== '') skipLf = value.endsWith('\r')

      const lines = buffer.split(/\r\n|\r|\n/)
      buffer = lines.pop()!
      for (const line of lines) {
        if (line === '') {
          hooks.onId?.(id) // the id counts even when there is no data
          if (data !== '') yield { event: event || 'message', data: data.slice(0, -1), id }
          event = data = ''
          continue
        }
        const colon = line.indexOf(':')
        if (colon === 0) continue // a comment, such as a heartbeat
        const field = colon < 0 ? line : line.slice(0, colon)
        const value = colon < 0 ? '' : line.slice(colon + 1).replace(/^ /, '')
        if (field === 'event') event = value
        else if (field === 'data') data += value + '\n'
        else if (field === 'id' && !value.includes('\0')) id = value
        else if (field === 'retry' && /^\d+$/.test(value)) hooks.onRetry?.(Number(value))
      }
    }
  } finally {
    await reader.cancel().catch(() => {})
  }
}
```

This follows the HTML Standard and passes its examples with the bytes split at every position.
If you would rather take a dependency, `eventsource-parser` on npm does the same job.

## The React Hook

```typescript
// src/hooks/useLiveUpdates.ts
import { useEffect, useEffectEvent } from 'react'
import { subscribeNative, type LiveEvent, type Subscribe } from '@/lib/live'

export type LiveChange = { all: true } | { all: false; events: LiveEvent[] }

export function useLiveUpdates(
  url: string,
  onChange: (change: LiveChange) => void,
  {
    subscribe = subscribeNative,
    onDenied = () => {},
    windowMs = 150,
    pauseWhenHidden = true,
  }: {
    subscribe?: Subscribe
    onDenied?: (status: number) => void
    windowMs?: number
    pauseWhenHidden?: boolean
  } = {},
) {
  const notify = useEffectEvent(onChange)
  const denied = useEffectEvent(onDenied)

  useEffect(() => {
    let cursor: string | undefined
    let stop: (() => void) | undefined
    let timer: ReturnType<typeof setTimeout> | undefined
    let all = false
    let events: LiveEvent[] = []

    const flush = () => {
      timer = undefined
      const change: LiveChange = all ? { all } : { all: false, events }
      all = false
      events = []
      notify(change)
    }
    // A fixed window from the first event. A debounce would starve under a steady flow.
    const queue = () => (timer ??= setTimeout(flush, windowMs))

    const sync = () => {
      const wanted = !pauseWhenHidden || document.visibilityState === 'visible'
      if (wanted && !stop) {
        stop = subscribe(url, {
          cursor,
          onCursor: (next) => (cursor = next),
          onRefresh: () => ((all = true), queue()),
          onEvent: (event) => (events.push(event), queue()),
          onDenied: (status) => denied(status),
        })
      } else if (!wanted && stop) {
        stop()
        stop = undefined
      }
    }

    sync()
    document.addEventListener('visibilitychange', sync)
    return () => {
      document.removeEventListener('visibilitychange', sync)
      clearTimeout(timer)
      stop?.()
    }
  }, [url, subscribe, windowMs, pauseWhenHidden])
}
```

- **It merges bursts.** Everything within 150 ms arrives as one change. The window is fixed.
  A debounce would never fire under a steady flow.
- **It closes the stream when the page is hidden** and resumes from the cursor when it is shown.
  Hidden tabs then cost the server nothing, and a laptop or phone that wakes from sleep gets a
  fresh connection in place of a dead one. Turn this off only if a hidden tab must react, for
  example to update a count in its title.
- **The cursor lives in memory.** A reload fetches fresh data anyway. Saving the cursor without
  also saving the data it describes would skip changes.
- **`useEffectEvent` keeps the callback current** without reopening the stream on each render.
  It needs React 19.2 or later.

## Using the Hook

Call it once, near the top of the page or layout, and let the query cache fan out:

```tsx
const queryClient = useQueryClient()

useLiveUpdates(`/api/live/${workspace}`, (change) => {
  if (change.all) return void queryClient.invalidateQueries()
  const orders = new Set(change.events.map((e) => e.subjects.order).filter(Boolean))
  for (const id of orders) void queryClient.invalidateQueries({ queryKey: ['orders', id] })
  if (orders.size > 0) void queryClient.invalidateQueries({ queryKey: ['orders', 'list'] })
})
```

With a bearer token, create the subscriber **outside** the component. A new function on each
render would reopen the stream each time:

```tsx
const subscribe = createFetchSubscribe(async () => ({
  authorization: `Bearer ${await getAccessToken()}`,
}))

useLiveUpdates(url, onChange, { subscribe, onDenied: () => signIn() })
```

`onDenied` works with either subscriber. The feed stops after a 401 or 403 and does not retry
until the component mounts again or the page is hidden and shown.

Notes:

- **The first `ready` causes one extra refetch.** It covers changes made between loading the
  data and opening the stream. To avoid it, have the read route return the cursor it read
  *before* querying the data, and add that
  first cursor to the URL as `?after=`. Keep the URL fixed afterwards, or the feed reopens.
- **You will hear your own changes.** The echo costs one refetch and does no harm.
- **Keep showing the current data while it refetches.** A live page that flashes a spinner on
  each change is worse than a stale one.
- **Do not steal focus or move the page.** Announce a change only when it matters, through a
  polite live region.

## Sources

- [HTML Standard: server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) (processing model, parsing, and interpretation)
- [MDN: EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
- [MDN: Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [Fetch Standard](https://fetch.spec.whatwg.org/) and [Streams Standard](https://streams.spec.whatwg.org/)
- [React: useEffectEvent](https://react.dev/reference/react/useEffectEvent)
