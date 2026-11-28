# M.O.T.

M.O.T. is a self-hosted operations desk that turns messages, agent activity, and loose obligations into durable tickets. It gives one operator a searchable history of what arrived, what changed, and what still needs attention.

M.O.T. was retired at [Novadiem Studio](https://novadiem.com) on 2026-11-21. [rheoStream Current](https://github.com/rheos/rheostream/tree/main/modules/current) is now the work tracker. This repository preserves the application, architectural decisions and tests for inspection. It contains no production data, personal routing rules, credentials or deployment details.

## What it does

- Accepts tickets through an API with deduplication, status transitions, comments, snoozing, and private-ticket controls
- Provides a single-user triage interface built with the Next.js App Router
- Stores data locally in SQLite with Drizzle migrations, WAL mode, FTS5 search, and backup hooks
- Exposes JSON-RPC tools so agents and automations can read and update tickets
- Maintains a memory layer for conversation logs, session digests, an entity/procedural graph, and hybrid keyword/vector retrieval; see [docs/memory-architecture.md](docs/memory-architecture.md) for how it's put together
- Raises a ticket when a scheduled job fails or the running build falls behind its branch
- Tests integration and end-to-end behavior against real SQLite databases

## Architecture

M.O.T. runs as a single Next.js process with a local SQLite database. The same application serves the operator interface, ticket API, agent tools, scheduled maintenance, and memory features.

The main stack is Next.js 15, React 19, TypeScript, Drizzle ORM, `better-sqlite3`, FTS5, `sqlite-vec`, Vitest, and Playwright.

## Local development

```bash
npm install
cp .env.local.example .env.local
npm run dev -- -p 3399
```

Open [http://localhost:3399](http://localhost:3399).

Before exposing the application beyond a local development machine, set strong values for `MOT_UI_PASSWORD` and `MOT_SESSION_SECRET`. Set `MOT_API_KEY` when agents or automations need API access. The default database path is `./mot.db`.

The optional memory-only shutdown setting is shown in [config/memory-control.example](config/memory-control.example). Add it to your private runtime environment only when needed; leaving it absent or at `0` preserves normal operation. Follow [the activation checklist](docs/memory-disable.md) before enabling it.

## Checks

```bash
npm run typecheck
npm test
npm run test:e2e
npm run build
```

## Operating boundary

M.O.T. is designed for a single trusted operator, not as a multi-tenant service. Runtime data, environment files, model caches, private operator notes, and backups are ignored by git. Production deployments should add their own TLS, access controls, backup policy, and secret management at the hosting boundary.

For a memory cutover, `MOT_MEMORY_DISABLE=1` runs M.O.T. in ticket-only mode without deleting existing memory. It is off by default and requires a stop/drain/restart boundary; see [the operator checklist](docs/memory-disable.md).

## License

This repository does not currently include an open-source license. Public visibility does not grant permission to copy, redistribute, or reuse its code or documentation.

Built at [Novadiem Studio](https://novadiem.com).
