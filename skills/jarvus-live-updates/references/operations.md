# Operations and Gotchas

What breaks once a real network is in the path. Limits and versions were checked on
2026-12-31. Check the linked page before you rely on one.

## Contents

- [Buffering](#buffering)
- [Timeouts](#timeouts)
- [Connection Limits](#connection-limits)
- [Compression](#compression)
- [Authentication and Revoked Access](#authentication-and-revoked-access)
- [Security](#security)
- [Limits and Fan-Out](#limits-and-fan-out)
- [Ordering, Bursts, and Retention](#ordering-bursts-and-retention)
- [Deploys](#deploys)
- [Service Workers](#service-workers)
- [Mobile and Background Tabs](#mobile-and-background-tabs)
- [Web Push](#web-push)
- [Symptom Table](#symptom-table)
- [Sources](#sources)

## Buffering

A proxy that collects the response before passing it on turns a stream into silence.

| Proxy | What to know |
|-------|--------------|
| nginx | Buffers by default. `X-Accel-Buffering: no` on the response turns it off for that response. The config form is `proxy_buffering off;`. Before 1.29.7, also set `proxy_http_version 1.1;` |
| Caddy | Flushes `text/event-stream` at once. Also honors `Incremental: ?1`. Nothing to set |
| Traefik | Flushes responses it sees as streaming at once. Nothing to set |
| Apache `mod_proxy` | Set `flushpackets=on` on the worker |

If you cannot fix a proxy, set `streams: false` on the server. Clients then follow by long poll,
which buffering does not hurt. They cannot detect this case themselves: a buffered stream looks
like a quiet one.

Send `Incremental: ?1` as well. RFC 10036 defines it for exactly this purpose, but a proxy that
does not know it will ignore it. It does not replace the settings above yet.

## Timeouts

There are two kinds. **Idle** timeouts count silence, and a heartbeat resets them. **Total**
timeouts cut the response however busy it is, and only a reconnect helps.

| Layer | Default | Kind |
|-------|---------|------|
| nginx `proxy_read_timeout` | 60 s | Idle |
| AWS Application Load Balancer | 60 s | Idle. HTTP/2 PING frames do not count, bytes do |
| Heroku router | 30 s to the first byte, then 55 s | Idle after the first byte |
| Cloudflare proxy read timeout | 125 s | No timely response from the origin |
| Google Cloud Application Load Balancer | 30 s | **Total**, even while data flows. Raise the backend service timeout. Serverless backends get 60 min |
| Cloud Run request timeout | 5 min, up to 60 min | **Total** |
| `Bun.serve` | 10 s | Idle. Set `server.timeout(req, 0)` on the stream |

- The HTML Standard suggests a comment line every 15 seconds or so. That fits under every idle
  limit above except `Bun.serve`'s.
- Fastify on Bun uses `node:http`, not `Bun.serve`. We held a silent stream there for four
  minutes and it was not cut.
- A total timeout is harmless with cursors. The client resumes and the user sees nothing. Raise
  it anyway, so clients do not reconnect every 30 seconds.
- On Cloud Run, each open stream takes one of the instance's concurrency slots, and an instance
  with an open stream counts as active and is billed.

## Connection Limits

- **HTTP/1.1:** no standard sets a number. RFC 9112 only asks clients to be conservative. Chrome
  and Firefox each allow **6 connections per host**, shared by all tabs. The seventh stream
  waits, and so does every other request to that host. The app looks frozen.
- **HTTP/2:** streams share one connection. The server sets the limit. RFC 9113 starts with no
  limit and recommends at least 100. nginx allows 128.
- **HTTP/3:** the same idea. RFC 9114 says to allow at least 100 requests at a time.

Browsers use HTTP/2 only over TLS, so plain `http://localhost` still has the limit of six. If
local development freezes with several tabs open, this is why. Closing the stream in hidden
tabs, as the hook does, mostly hides it.

Open one stream per page, not one per component. If you cannot get HTTP/2, share one stream
between tabs with a `SharedWorker`.

## Compression

Do not compress the stream. Notices are tiny, and a compressor that waits for more input holds
them back.

- `@fastify/compress` skips `text/event-stream` by default. A custom `customTypes` can turn it
  back on by mistake.
- nginx compresses only `text/html` by default. Do not add `text/event-stream` to `gzip_types`.
- `Cache-Control: no-transform` tells everything in between to leave the body alone. Caddy's
  `encode` obeys it.

## Authentication and Revoked Access

- **Use the same check as the read routes.** The stream goes through the same gateway and the
  same scope check. An undeclared stream route must fail closed like any other.
- **Check again on every reconnect.** Each one is a new request, so this happens by itself. Do
  not skip it because a client has a valid cursor. A cursor is a position, not a permission.
- **Check again while the stream is open.** The server pattern does so before each read. When
  access is gone, end the stream. The client reconnects and gets the real 401 or 403. A held poll
  is checked again the same way, and answers 403.
- **Do not send a "you lost access" event.** It is a second path for authorization, and clients
  will forget to handle it.
- **An expired token ends the stream too.** The `fetch()` client asks for new headers on each
  attempt, so a refreshed token is picked up.

A scope is an audience. Everyone who can read it learns that a record exists and when it
changed. If some members may not know even that, give the record its own scope, or send the
type without the id.

## Security

- **No record content in notices.** No names, no titles, no "from" and "to" values. The test
  suite should check this.
- **No credentials in the URL.** URLs reach access logs, proxies, and error reports. Use a
  cookie, or `fetch()` with a header.
- **Cap held requests per user**, and rate-limit new connections at the proxy. Each open stream
  costs a socket and a log read per heartbeat.
- **Cross-origin streams need CORS.** Prefer the same origin. Otherwise:
  - For `EventSource` with cookies, set `withCredentials: true`. The server must answer with the
    exact origin and `Access-Control-Allow-Credentials: true`. A `*` is refused.
  - For `fetch()`, sending `Authorization` causes a preflight. List it in
    `Access-Control-Allow-Headers`. The client here sends its cursor as `?after=`, so it does not
    need `Last-Event-ID` listed.
  - Cookie-authenticated streams should allow only origins you name. Never reflect any origin.

## Limits and Fan-Out

- The pattern allows 20 held requests per user and answers 429 beyond that. Leave room for many
  tabs and devices. A cap that people hit in normal use looks like an outage.
- One change wakes every request held on its scope, and each one reads the log. That is one
  indexed query per connection. For large audiences, cache the latest batch per scope in the
  process, or split the scope.
- Then each client refetches. This is usually the larger cost. A scope with a thousand viewers
  turns one write into a thousand reads, so widen the client's window and add jitter to it.

## Ordering, Bursts, and Retention

- **Order holds within a scope, not between scopes.** Do not compare cursors from two scopes.
- **Delivery is at least once.** Notices may repeat after a drop. Refetching twice is harmless.
- **Notices are not history.** A client that needs every step, such as an audit view, should read
  a real history table.
- **Merge bursts in the client.** The hook does. A bulk job that touches 10,000 records should
  write one `orders.changed` notice, not 10,000.
- **Keep the log for days, not forever.** Seven days covers a laptop closed over a long weekend.
  Anyone away longer gets `reset`, which costs one full read.
- **Move `floor` in the same transaction as the delete.**

## Deploys

- End streams in `preClose`, or shutdown waits for clients that never leave.
- All clients come back at once. The server sends each one a random `retry:` between 1 and 4
  seconds, and the client backs off with jitter on errors.
- During the switch, a proxy may answer 502 or 503. Native `EventSource` treats that as final.
  Use the subscriber in [client.md](client.md), which polls once and then opens a new one.

## Service Workers

A service worker sees the stream request like any other fetch. Let it pass:

```javascript
self.addEventListener('fetch', (event) => {
  if (event.request.headers.get('accept')?.includes('text/event-stream')) return
  // ...
})
```

Return without calling `respondWith()`. Never put a stream in the cache: `cache.put()` waits for
the end of a body that has no end.

## Mobile and Background Tabs

Browsers slow down timers in hidden tabs, and may freeze the page. Phones go further and drop
its connections, often with no event to tell you. Do not try to stay connected. Close when
hidden, reopen when visible, and let the cursor fill the gap. The hook does this.

## Web Push

Web Push is a different feature. It reaches a person whose page is closed, through the browser
vendor's push service and a service worker, and it needs their permission. It does not replace
the feed. See the [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) and
[VAPID, RFC 8292](https://www.rfc-editor.org/rfc/rfc8292).

## Symptom Table

| Symptom | Likely cause |
|---------|--------------|
| Nothing arrives, then a lump | A proxy is buffering, or something is compressing |
| Works direct, not through the proxy | The same. Compare `curl -N` against both |
| `curl` gets JSON and exits | It did not ask for a stream. Add `-H 'Accept: text/event-stream'` |
| `EventSource` closes at once, page still updates | The server or a proxy answers with JSON. The fallback is working |
| Drops at a steady 30, 55, or 60 s | An idle timeout shorter than the heartbeat, or a total timeout |
| Whole app stalls with several tabs | HTTP/1.1 and the limit of six connections |
| Page goes quiet after a deploy | `EventSource` met a 502 or 503 and gave up |
| A few events lost under load | Cursors come from a sequence, or the log is read before arming |
| Changes made just before a drop are lost | No `ready` event, so the client had no cursor |
| Same events again after each reconnect | The server prefers `?after=` over `Last-Event-ID` |
| Held requests climb and never fall | No `close` handler, or a `HEAD` request started a stream |
| `fastify.close()` hangs | Streams are not ended in `preClose` |

## Sources

- [HTML Standard: server-sent events, authoring notes](https://html.spec.whatwg.org/multipage/server-sent-events.html#authoring-notes)
- [RFC 10036: the Incremental header](https://www.rfc-editor.org/rfc/rfc10036), [RFC 9112 section 9.4](https://www.rfc-editor.org/rfc/rfc9112#section-9.4), [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113), [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)
- Connection limits in [Chromium](https://chromium.googlesource.com/chromium/src/+/main/net/socket/client_socket_pool_manager.cc) and [Firefox](https://github.com/mozilla-firefox/firefox/blob/main/modules/libpref/init/all.js)
- nginx [proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html), [HTTP/2](https://nginx.org/en/docs/http/ngx_http_v2_module.html), and [gzip](https://nginx.org/en/docs/http/ngx_http_gzip_module.html); Caddy [reverse_proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) and [encode](https://caddyserver.com/docs/caddyfile/directives/encode); [Traefik services](https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/); [Apache mod_proxy](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html)
- [AWS ALB attributes](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html), [Google Cloud load balancer timeouts](https://cloud.google.com/load-balancing/docs/https/request-distribution), [Cloud Run request timeout](https://cloud.google.com/run/docs/configuring/request-timeout) and [streaming services](https://cloud.google.com/run/docs/triggering/websockets), [Heroku](https://devcenter.heroku.com/articles/request-timeout), [Cloudflare 524](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-524/), [Bun.serve](https://bun.com/docs/runtime/http/server)
- [`@fastify/compress`](https://github.com/fastify/fastify-compress)
- WebTransport: [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API), [Baseline data](https://github.com/web-platform-dx/web-features/blob/main/features/webtransport.yml.dist), [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/). WebSocket: [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Chrome: page lifecycle](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
