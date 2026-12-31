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
| You must see the status code, for example to send the user to sign in | `fetch()` |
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
3. **It hides heartbeats and status codes.** A page cannot tell a quiet stream from a dead one,
   or a 401 from a 503.

The server prefers the header over `?after=`. After a drop, the browser repeats the original
URL, so its `?after=` is out of date and the header is right.

## The Two Subscribers

Both have the same signature, so the hook does not care which it gets.

```typescript
// src/lib/live.ts
import { parseEventStream } from './parse'

export interface LiveEvent {
  id: string
  type: string
  subjects: Record<string, string>
  at: string
}

export interface LiveHandlers {
  /** Where to resume. Undefined on the first connection. */
  cursor?: string
  /** `ready` and `reset` both mean: read everything on screen afresh. */
  onRefresh: () => void
  onEvent: (event: LiveEvent) => void
  onCursor: (cursor: string) => void
}

/** Opens the feed and keeps it open until the returned function is called. */
export type Subscribe = (url: string, handlers: LiveHandlers) => () => void

const backoff = (attempt: number) =>
  Math.min(30_000, 1000 * 2 ** attempt) * (0.5 + Math.random() / 2)

function resumeUrl(url: string, cursor: string | undefined) {
  const full = new URL(url, location.href)
  if (cursor !== undefined) full.searchParams.set('after', cursor)
  return full.href
}

/** Default: same-origin cookies, or identity supplied by the network. */
export const subscribeNative: Subscribe = (url, h) => {
  let cursor = h.cursor
  let source: EventSource
  let timer: ReturnType<typeof setTimeout>
  let attempt = 0

  const open = () => {
    source = new EventSource(resumeUrl(url, cursor))
    const on = (type: string, handle: (e: MessageEvent<string>) => void) =>
      source.addEventListener(type, (e: MessageEvent<string>) => {
        cursor = e.lastEventId
        h.onCursor(cursor)
        handle(e)
      })
    on('ready', () => h.onRefresh())
    on('reset', () => h.onRefresh())
    on('message', (e) => h.onEvent(JSON.parse(e.data)))
    source.onopen = () => (attempt = 0)
    source.onerror = () => {
      // CONNECTING: the browser is already retrying. CLOSED: it met a non-200 and gave up.
      if (source.readyState === EventSource.CLOSED) timer = setTimeout(open, backoff(attempt++))
    }
  }

  open()
  return () => {
    clearTimeout(timer)
    source.close()
  }
}

/** For a bearer token or any other request header. */
export function createFetchSubscribe(opts: {
  headers: () => Promise<Record<string, string>> // called per attempt, so tokens stay fresh
  onDenied: (status: 401 | 403) => void
  silenceMs?: number // give up on a connection quieter than this; keep it above the heartbeat
}): Subscribe {
  const { headers, onDenied, silenceMs = 40_000 } = opts
  return (url, h) => {
    const stop = new AbortController()
    let cursor = h.cursor
    let retryMs: number | undefined
    let attempt = 0

    const connect = async () => {
      const quiet = new AbortController()
      let timer = setTimeout(() => quiet.abort(), silenceMs)
      try {
        const response = await fetch(url, {
          headers: {
            ...(await headers()),
            accept: 'text/event-stream',
            ...(cursor === undefined ? {} : { 'last-event-id': cursor }),
          },
          cache: 'no-store',
          signal: AbortSignal.any([stop.signal, quiet.signal]),
        })
        if (response.status === 401 || response.status === 403) {
          stop.abort()
          onDenied(response.status)
          return
        }
        const type = response.headers.get('content-type') ?? ''
        if (response.status !== 200 || !type.startsWith('text/event-stream') || !response.body) {
          await response.body?.cancel()
          throw new Error(`live feed answered ${response.status} ${type}`)
        }
        const messages = parseEventStream(response.body, {
          onRetry: (ms) => (retryMs = ms),
          onBytes: () => {
            attempt = 0
            clearTimeout(timer)
            timer = setTimeout(() => quiet.abort(), silenceMs)
          },
        })
        for await (const message of messages) {
          if (stop.signal.aborted) return
          cursor = message.id
          h.onCursor(cursor)
          if (message.event === 'message') h.onEvent(JSON.parse(message.data))
          else if (message.event === 'ready' || message.event === 'reset') h.onRefresh()
        }
      } finally {
        clearTimeout(timer)
      }
    }

    void (async () => {
      while (!stop.signal.aborted) {
        const failed = await connect().then(
          () => false,
          () => true,
        )
        if (stop.signal.aborted) return
        // A clean end is the server closing on purpose: come back after its retry: time.
        const wait = failed ? backoff(attempt++) : (retryMs ?? 2000)
        await new Promise<void>((resolve) => {
          const timer = setTimeout(resolve, wait)
          stop.signal.addEventListener('abort', () => (clearTimeout(timer), resolve()), {
            once: true,
          })
        })
      }
    })()

    return () => stop.abort()
  }
}
```

The native subscriber cannot see a 401. That is fine when the page also makes ordinary API
calls: the next refetch gets the 401 and your normal sign-in handling takes over. Until then it
retries with backoff, at most every 30 seconds.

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
    windowMs = 150,
    pauseWhenHidden = true,
  }: { subscribe?: Subscribe; windowMs?: number; pauseWhenHidden?: boolean } = {},
) {
  const notify = useEffectEvent(onChange)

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

useLiveUpdates(`/api/live/${workspace}/stream`, (change) => {
  if (change.all) return void queryClient.invalidateQueries()
  const orders = new Set(change.events.map((e) => e.subjects.order).filter(Boolean))
  for (const id of orders) void queryClient.invalidateQueries({ queryKey: ['orders', id] })
  if (orders.size > 0) void queryClient.invalidateQueries({ queryKey: ['orders', 'list'] })
})
```

With a bearer token, create the subscriber **outside** the component. A new function on each
render would reopen the stream each time:

```tsx
const subscribe = createFetchSubscribe({
  headers: async () => ({ authorization: `Bearer ${await getAccessToken()}` }),
  onDenied: () => signIn(),
})

useLiveUpdates(url, onChange, { subscribe })
```

Notes:

- **The first `ready` causes one extra refetch.** It covers changes made between loading the
  data and opening the stream. To avoid it, have the read route return the cursor it read
  *before* querying the data, and start the stream with `?after=`.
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
