---
name: jarvus-live-updates
description: House style for live updates in web apps, where a page, CLI, or agent should notice that something changed on the server without a reload. Covers a cursor-ordered change feed, Server-Sent Events as the default transport, a long-poll door for scripts, and refetching through the normal read API. Use when building or reviewing anything that pushes changes to a client, replacing setInterval polling, choosing between SSE, WebSocket, long polling and WebTransport, or debugging a stream that buffers, drops, or misses events. Triggers on "live updates", "real-time", "realtime", "push changes to the page", "auto-refresh", "Server-Sent Events", "SSE", "EventSource", "text/event-stream", "Last-Event-ID", "long poll", "change feed", "WebSocket", "WebTransport", "LISTEN/NOTIFY", "stream disconnects", "events stuck behind the proxy".
---

# Live Updates

One way to tell clients that something changed, for every web app we build. The server
keeps an ordered log of small change notices. Clients follow the log over **Server-Sent
Events** and refetch what they need through the normal read API.

## When to Use This

Use it when a page should notice a change made elsewhere: another user, a job, a webhook,
an agent. Also use it to replace a `setInterval` refetch.

Skip it when the data can wait for the next page load, or when one request streams its own
answer (a model's tokens, an export). That second case can use the same wire format, but it
is a response body, not a change feed.

## The Model

Each **scope** (a workspace, a user, a thread) has an append-only log. Each entry is a
notice, not a payload:

```json
{ "id": "1042", "type": "order.updated", "subjects": { "order": "42" }, "at": "2026-12-31T18:41:44.084Z" }
```

The `id` is the **cursor**. A client that knows its cursor can ask for everything after it,
from any process, at any time. A client that gets a notice refetches that record.

This shape is deliberate:

- **Authorization stays in one place.** The read routes decide who sees what.
- **Nothing sensitive sits in a stream, a log, or a proxy buffer.**
- **Notices are safe to merge.** Ten changes to one record need one refetch.
- **Every client works the same way.** Pages, CLIs, and agents share one log and one cursor.

## Choosing a Transport

| Need | Use |
|------|-----|
| A page should notice changes | **Server-Sent Events** (the default) |
| A CLI, agent, or script should notice changes | **Long poll** on the same log |
| Frequent two-way messages or binary frames: shared cursors, audio, games, a terminal | WebSocket |
| The same, plus unreliable datagrams or many independent streams | WebTransport, after checking your servers and proxies support it |
| Reach someone whose page is closed | Web Push, which is a different feature |

SSE is plain HTTP. It uses the same routes, cookies, auth gateway, logs, and proxies as the
rest of the API, and the browser resumes from the last cursor by itself. Clients still
*send* with ordinary `POST` requests, so "the user can also act" is not a reason to pick
WebSocket.

A WebSocket gives you none of that. You write the reconnection, the resume, the heartbeat,
and a second path for authorization. The browser API also has no backpressure.

WebTransport reached Baseline in March 2026 (Chrome and Edge 97, Firefox 114, Safari 26.4).
Browser support is no longer the obstacle. The protocol was still an Internet-Draft on
2026-12-31, it needs an HTTP/3 server and a network path that carries it, and it offers a
change feed nothing that SSE lacks.

## Rules

1. **Send notices, never content.** Type, ids, and time only.
2. **Write the notice in the same transaction as the change.** Otherwise a crash between the
   two loses it.
3. **Commit order must equal cursor order.** A bare Postgres sequence does not give you this.
   See [server.md](references/server.md#more-than-one-process).
4. **Always send a cursor on connect.** A client with no cursor gets `ready` with the current
   one. Without it, a drop before the first change loses whatever happened in the gap.
5. **Answer an unusable cursor with `reset`.** The client reads everything afresh and carries
   on from the new cursor. This is a normal answer, not an error.
6. **Refetch on `ready` and on `reset`.** The page may have loaded its data before the stream
   opened.
7. **Send a heartbeat every 15 seconds.** Re-read the log and re-check access on each one.
8. **Serve it over HTTP/2 or HTTP/3.** Over HTTP/1.1 a browser allows about six connections
   per host, shared by every tab.
9. **Deny by default.** The stream makes the same access check as the read routes.
10. **Never put a credential in the URL.** URLs land in logs. If you need a header, read the
    stream with `fetch()`.
11. **Treat a missed wake as normal.** Signals only say "look at the log". The log is the truth.

## Quick Reference

### Routes

| Route | Answer |
|-------|--------|
| `GET /api/live/:scope/stream` | `text/event-stream`, held open |
| `GET /api/live/:scope?after=<cursor>&wait=<seconds>` | `{ events, cursor, reset }` |

### On the wire

```text
retry: 1636

id: 1041
event: ready
data: {}

id: 1042
data: {"id":"1042","type":"order.updated","subjects":{"order":"42"},"at":"..."}

: keep-alive
```

`ready` and `reset` are named events. Every change is an unnamed one, so `onmessage` gets
them all and a new change type needs no new listener. Never name an event `error` or `open`:
those names collide with the events `EventSource` fires itself.

### Response headers

```text
Content-Type: text/event-stream
Cache-Control: no-store, no-transform
Incremental: ?1
X-Accel-Buffering: no
```

`Incremental` is the standard way to ask proxies not to buffer (RFC 10036, August 2026).
Support is still new, so keep the nginx header beside it. Do not send
`Connection: keep-alive`, which many examples include: HTTP/2 forbids it.

### In a component

```tsx
useLiveUpdates('/api/live/acme/stream', (change) => {
  if (change.all) return void queryClient.invalidateQueries()
  for (const { subjects } of change.events) {
    void queryClient.invalidateQueries({ queryKey: ['orders', subjects.order] })
  }
})
```

## Reference Files

| File | When to Use |
|------|-------------|
| [server.md](references/server.md) | Building the log, the routes, and the wake signal on Bun + Fastify 5, for one process or several |
| [client.md](references/client.md) | Following the feed from a page: `EventSource`, `fetch()`, and the React hook |
| [long-poll.md](references/long-poll.md) | Following the feed from a CLI, agent, or script |
| [operations.md](references/operations.md) | Proxies, timeouts, auth, limits, retention, mobile, and debugging a stream that misbehaves |

The server code builds on the **`jarvus-fastify`** skill and the hook on **`jarvus-react`**.

## Checks Before You Call It Done

Run these against the real deployment path, proxy included:

1. `curl -N <stream>` shows `ready` at once and a heartbeat every 15 seconds. If output
   arrives in lumps, something is buffering.
2. Make a change. The notice arrives at once and contains no record content.
3. Reconnect with `-H 'Last-Event-ID: <older cursor>'`. You get exactly what came after it.
4. Reconnect with a cursor older than the log keeps. You get `reset`.
5. Restart the server while a page is open. The page catches up without a reload.
6. Close the client. The server's count of held requests goes back down.
7. Request the stream with no credentials, and as a user without access. You get 401 and 403.
