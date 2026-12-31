# jarvus-live-updates

The Jarvus house style for **live updates in web apps**: how a page, CLI, or agent finds out that
something changed on the server. The server keeps a cursor-ordered log of small change notices,
clients follow it at one URL over **Server-Sent Events** (or a JSON long poll, for scripts and for
hosts that cannot stream), and everyone refetches through the normal read API.

## When you'd want it

Any web app where a page should notice changes made elsewhere. It helps when you are adding live
updates, replacing a polling timer, choosing between SSE and WebSocket, or debugging a stream that
buffers, drops, or misses events. It includes tested code for Bun + Fastify 5 (one process on SQLite,
or several on Postgres) and a React hook.

## Install

**Recommended scope: per-project.** Install it in the repo so every developer and agent builds the
feed the same way, and so updates to the practice arrive as a diff.

```bash
npx skills add JarvusInnovations/agent-skills --skill jarvus-live-updates
```

It builds on [`jarvus-fastify`](../jarvus-fastify/README.md) and
[`jarvus-react`](../jarvus-react/README.md). See `SKILL.md` for the model and rules, and
`references/` for the server, client, long-poll, and operations guides.
