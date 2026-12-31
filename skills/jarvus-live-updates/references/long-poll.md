# The Long-Poll Door

A second way into the same log, for CLIs, agents, and scripts. One request, one JSON answer,
no stream to parse. It suits a program that checks, acts, and checks again.

## The Contract

```text
GET /api/live/:scope?after=<cursor>&wait=<seconds>
```

```json
{ "events": [], "cursor": "1042", "reset": false }
```

| Request | Answer |
|---------|--------|
| No `after` | At once: no events, and the cursor for now |
| `after`, with news | At once: up to 500 events, and the cursor to carry on from |
| `after`, no news | Held until something changes or `wait` runs out. Then no events and the same cursor |
| `after` is too old or not usable | At once: `reset: true` and a new cursor. Read everything afresh |
| No `wait` | Never held. A plain check |

- **Always answer 200**, including when the wait runs out. "Nothing yet" is not an error.
- **Always use the returned `cursor`** for the next request. Never compute one.
- **`wait` stops at 25 seconds.** No bytes flow while the request is held, so heartbeats cannot
  help. The wait must be shorter than the shortest timeout on the path, and 30 seconds is a
  common one.
- **A cursor works at both doors.** You can take one from a stream and use it here.

The route is in [server.md](server.md#the-routes). It calls `feed.poll()`, which arms the wake
before it reads, just as the stream does.

## Following From a Shell

```bash
#!/usr/bin/env bash
set -euo pipefail
feed=$1 state=$2
cursor=$(cat "$state" 2>/dev/null || curl -fsS "$feed" | jq -r .cursor)
while true; do
  batch=$(curl -fsS --max-time 35 "$feed?after=$cursor&wait=25") || { sleep 5; continue; }
  if [ "$(jq -r .reset <<<"$batch")" = true ]; then
    echo "reset: read everything afresh"
  else
    jq -c '.events[]' <<<"$batch"
  fi
  cursor=$(jq -r .cursor <<<"$batch")
  printf '%s' "$cursor" > "$state" # saved after the work, so a crash repeats rather than skips
done
```

Save the cursor **after** the work is done. A crash then repeats the last batch, where saving
first would skip it. So make the work safe to run twice. With notices this is easy, because
"refetch order 42" gives the same result each time.

## Following From an Agent

Hold one request per check instead of sleeping between checks:

1. Read the saved cursor. If there is none, call without `after` and read the current state.
2. Call with `after` and `wait=25`.
3. For each notice that matters, fetch the record through the read API.
4. Save the returned cursor.

An agent that runs on a schedule can skip `wait` and ask once per run. The cursor means it
misses nothing between runs, unless it stays away longer than the log is kept, and then
`reset` says so.

For a `*-axi` tool, offer this as one command that takes `--after` and `--wait` and prints the
cursor.

## Why Not a Stream Here

You can use one: `curl -N` reads it well. But a script must then keep a process alive, parse
frames, and spot a dead connection. A held request has a clear end and an exit code.

Do not use the long poll in a page. Each held request takes a connection like a stream does,
and you would write the reconnection that `EventSource` already has.
