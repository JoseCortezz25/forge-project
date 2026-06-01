---
paths: src/**/*.{ts,tsx}
---

# Commands — Exact Commands with Flags

Run these commands in the order listed. Don't discover alternatives.

## Verification Pipeline (run in this order)

```bash
pnpm typecheck          # tsc --noEmit — fix type errors before anything else
pnpm lint               # biome check src/ — formatting + lint
pnpm test               # vitest run — unit + integration (no watch)
pnpm test:e2e           # playwright test — only on CI or explicit QA runs
```

## Development

```bash
pnpm dev                                         # Vite + Electron in dev mode
pnpm dev -- --remote-debugging-port=9222         # dev with CDP open for QA agent
pnpm dev:main                                    # main process only (if split scripts)
pnpm dev:renderer                                # renderer only (if split scripts)
```

## Build

```bash
pnpm build              # compile renderer (Vite) + main (tsc/esbuild)
pnpm build:dist         # electron-builder — packaged app (NOT for development)
pnpm preview            # preview compiled renderer without Electron
```

## Database (Drizzle)

```bash
pnpm db:generate        # drizzle-kit generate — create migration files from schema changes
pnpm db:migrate         # drizzle-kit migrate — apply pending migrations to local SQLite
pnpm db:studio          # drizzle-kit studio — visual DB inspector (dev only)
pnpm db:push            # drizzle-kit push — push schema directly (prototyping only, no migration files)
```

## Testing

```bash
pnpm test               # vitest run (all unit + integration)
pnpm test --reporter=verbose          # verbose output
pnpm test src/features/training       # run tests in specific directory
pnpm test:watch                       # vitest watch mode (local dev only)
pnpm test:coverage      # vitest run --coverage
pnpm test:e2e           # playwright test
pnpm test:e2e --headed  # playwright with visible browser
```

## Dependency management

```bash
pnpm add {package}           # add runtime dependency
pnpm add -D {package}        # add dev dependency
pnpm why {package}           # check why a package is installed before removing
```

## Rules

- Always run `pnpm typecheck` before considering a task done.
- Never use `npm` or `yarn` in this project — it uses `pnpm`.
- Never run `pnpm build:dist` during development iteration — it is for release packaging only.
- Never run `pnpm db:push` in production — always use `pnpm db:migrate` with migration files.
- `pnpm test:e2e` is slow — only run when specifically testing E2E flows or doing QA.
