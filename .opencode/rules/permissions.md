---
paths: src/**/*.{ts,tsx}
---

# Agent Permissions — Always / Ask / Never

Defines what the agent can do freely, what requires explicit user confirmation, and what is permanently blocked.

## ALWAYS — Do freely without asking

```
Read any file in the project
Run: pnpm typecheck
Run: pnpm lint
Run: pnpm test (unit + integration)
Run: pnpm dev (start dev server)
Edit: src/renderer/**  (components, hooks, stores, features)
Edit: src/shared/**    (types, constants)
Add data-testid attributes to TSX files
Add/update .opencode/rules/*, .opencode/agents/*, .opencode/skills/*
Add packages with pnpm add (after confirming with user what to add)
Create new files following established patterns
Write to qa/ directory (screenshots, reports)
```

## ASK FIRST — Pause and confirm before proceeding

```
Run: pnpm db:generate       (generates migration — irreversible schema change)
Run: pnpm db:migrate        (applies migration to local DB)
Run: pnpm build:dist        (production packaging — slow, not for dev iteration)
Run: pnpm test:e2e          (slow, launches full Electron app)
Edit: src/main/**           (main process — breaks IPC contracts)
Edit: src/preload/**        (preload — breaks contextBridge contract, security critical)
Edit: src/shared/ipc-channels.ts  (changes typed IPC contract between main and renderer)
Edit: drizzle.config.ts     (changes migration tool behavior)
Edit: electron-builder config
Delete any file
Rename a file that is imported by other files
Modify package.json dependencies directly (use pnpm add instead)
Call Vercel AI SDK in any way that incurs real API costs
Modify opencode.json or .opencode/knowledge/critical-constraints.md
```

## NEVER — Hard blocked, no exceptions

```
Read or write: .env, .env.local, .env.* files
Read: any file containing API keys or credentials
Run: git push --force
Run: git reset --hard (without explicit user instruction)
Run: DROP TABLE, DELETE without WHERE, TRUNCATE in any SQL or Drizzle query
Set nodeIntegration: true in any BrowserWindow
Set contextIsolation: false in any BrowserWindow
Set webSecurity: false in any BrowserWindow
Expose ipcRenderer directly via contextBridge
Add --no-verify to git commits (skips hooks)
Modify files outside the project directory
Access the internet from main process code (outside ai/ and auto-updater)
Store API keys in SQLite, localStorage, or any unencrypted location
Run pnpm db:push in any context described as "production" or "staging"
```

## Why these rules exist

- **db:generate / db:migrate ask**: migrations modify the schema contract and are hard to reverse once applied to real user data.
- **main/ and preload/ ask**: changes there break the IPC contract; renderer and main go out of sync.
- **ipc-channels.ts ask**: it's the shared API surface — changing it without checking both sides causes runtime crashes.
- **API key never in SQLite**: SQLite in this project is stored as a plain file; credentials must stay in the OS keychain via electron-store encryption.
- **nodeIntegration/contextIsolation never**: the single most important Electron security rule — violating it gives renderer code full Node.js access, enabling arbitrary code execution from the UI.
