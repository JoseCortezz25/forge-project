---
paths: src/**/*.{ts,tsx}
---

# Folder Structure

The project implements Screaming Architecture within the constraints of Electron's multi-process model. The `src/` folder is organized by process boundaries first, then by domain.

```
src/
├── main.ts                       # Main process entry point
├── preload.ts                    # Preload script (context bridge)
├── renderer.ts                   # Renderer process entry point
│
├── ipc/                          # Main process: IPC handlers
│   ├── file.handlers.ts
│   ├── dialog.handlers.ts
│   ├── window.handlers.ts
│   └── index.ts                  # ONLY barrel allowed: registers all handlers
│
├── shared/                       # Shared between main and renderer
│   ├── ipc-channels.ts           # Channel names and type definitions
│   ├── ipc.types.ts              # Request/response types for all channels
│   └── constants.ts              # Global constants (APP_NAME, etc.)
│
├── components/                   # Global UI components (renderer only)
│   ├── ui/                       # shadcn/ui components (do NOT modify)
│   ├── atoms/                    # Simple, reusable visual components
│   ├── molecules/                # Composition of atoms
│   ├── organisms/                # Composition of molecules
│   └── layout/                   # Structural components (TitleBar, Sidebar)
│
├── routes/                       # TanStack Router routes (renderer only)
│   ├── __root.tsx
│   ├── index.tsx
│   └── settings/
│       └── index.tsx
│
├── actions/                      # Domain-grouped business logic
│   ├── file/
│   │   ├── use-file-open.ts      # Hook wrapping IPC invoke
│   │   └── file.store.ts         # Zustand store for file state
│   ├── preferences/
│   │   ├── use-preferences.ts
│   │   ├── preferences.store.ts
│   │   └── preferences.schema.ts
│   └── window/
│       ├── use-window-controls.ts
│       └── window.store.ts
│
├── layouts/                      # Layout components (TitleBar, AppShell)
│
├── localization/                 # i18n and text management
│   └── messages.ts               # All UI text strings
│
├── styles/                       # Global styles
│   ├── globals.css               # Tailwind base + CSS variables
│   └── components/               # Reusable component styles via @apply
│
├── types/                        # Global TypeScript definitions
│   └── window.d.ts               # Type augmentation for window.api
│
├── utils/                        # Pure utility functions
│   ├── path.util.ts
│   ├── format.util.ts
│   └── logger.util.ts
│
└── tests/                        # Test files mirror src/ structure
    ├── unit/
    ├── integration/
    └── e2e/
```

## Layer Rules and Allowed Dependencies

```
main.ts         → can import: ipc/, shared/
preload.ts      → can import: shared/ only (NO renderer or main code)
renderer.ts     → can import: components/, routes/, actions/, shared/
ipc/            → can import: shared/ (NO renderer code)
shared/         → can import: nothing (pure types and constants)
components/     → can import: utils/, shared/
actions/        → can import: components/, utils/, shared/
routes/         → can import: actions/, components/, layouts/, shared/
layouts/        → can import: components/, utils/, shared/
utils/          → can import: nothing (pure functions)
```

**Critical rule**: The main process (`main.ts`, `ipc/`) must NEVER import renderer code. The renderer must NEVER import main process code directly — use IPC.

## Key Principles

1. **`src/shared/`** is the only folder accessible from both main and renderer. Keep it lean: only types and constants.
2. **`src/ipc/`** belongs to the main process. It handles all system operations (file system, dialogs, OS APIs).
3. **`src/actions/`** replaces `domains/` from the Next.js template. Each action folder groups the hook (IPC caller), store, and schema for a business domain.
4. **`components/ui/`** contains shadcn/ui components copied via CLI — never modify them manually.
5. The single allowed barrel file is `src/ipc/index.ts` which registers all IPC handlers in `main.ts`.
