# Usul Web Template

A single-package TypeScript starter for full-stack web apps. Next.js serves the UI, Convex runs the backend and database, and Bun manages dependencies, runs scripts, formats code, lints and checks types.

The starter includes one working path through the stack. A Convex query reads the project name from `shared/app.ts`, and the Next.js home page subscribes to that query. Change the name while the app is running to see the browser update. You choose the product schema, authentication and deployment setup.

## Start a project

1. Copy this repository into a new project. Use the Bun version pinned in `package.json`.
2. Set the package name in `package.json` and the display name in `shared/app.ts`. Update the project names in `AGENTS.md` and `docs/verticals.md`.
3. Run `bun install` from the repository root. This also enables the pre-commit hook.
4. Run `bun run dev`. Convex starts a local database without requiring an account, writes connection settings to `.env.local` and starts Next.js.
5. Open [localhost:3000](http://127.0.0.1:3000). Press Ctrl+C in the terminal to stop both processes.

## Build by feature

Each feature has one owner across the stack. Start with the [vertical registry](docs/verticals.md). Extend an existing feature when it owns the behavior. Otherwise, register a new feature with its dependencies, then implement and verify it end to end.

| Directory | What belongs here                                                                                     |
| --------- | ----------------------------------------------------------------------------------------------------- |
| `shared/` | Pure TypeScript contracts used by the browser and backend                                             |
| `convex/` | Database schema, queries, mutations and generated API bindings                                        |
| `web/`    | Next.js App Router pages, React components and Tailwind styles, with shadcn and Kokonut UI configured |
| `verify/` | Integration and browser tests. Playwright is configured for E2E suites.                               |
| `lint/`   | Project rules for runtime imports, React effects, timers, test placement and UI conventions           |

For example, `web/` can call a Convex query through its generated API reference, but lint rejects a direct import of the server implementation. See [architecture](docs/architecture.md) for the runtime boundaries and [AGENTS.md](AGENTS.md) for the engineering rules.

## Check a change

Run the same checks as CI from the repository root:

```sh
bun fmt --check && bun run typegen && bun lint && bun run typecheck && bun run build
```

For a production build, set `NEXT_PUBLIC_CONVEX_URL` to your deployment URL before running `bun run build`.
