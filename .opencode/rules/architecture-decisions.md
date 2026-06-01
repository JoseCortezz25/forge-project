---
paths: src/**/*.{ts,tsx}
---

# Architecture Decisions — The WHY Behind Non-Obvious Choices

These decisions look wrong or unconventional at first glance. They are intentional. Do not "fix" them.

---

## 1. better-sqlite3 (synchronous) over libsql or better-sqlite3-multiple-ciphers

**Decision:** Use `better-sqlite3` (sync API) in the main process.

**Why:** Forge is local-first and single-user. Synchronous SQLite is simpler, faster for this workload, and eliminates async complexity in IPC handlers. The async overhead of `libsql` is unnecessary for a desktop app. If multi-user cloud sync is added in v2, the migration path is Drizzle ORM → Turso (which uses libsql) — the ORM layer absorbs the change.

**Implication:** All DB calls in `ipc-handlers/` are synchronous. Do NOT wrap them in `Promise` or `async/await` unless specifically integrating a truly async operation alongside the DB call.

---

## 2. No React Query — Zustand for all state including fetched data

**Decision:** The renderer uses Zustand stores for server data, not React Query or TanStack Query.

**Why:** There is no "server" — data comes from local SQLite via IPC. React Query's network-centric model (stale-while-revalidate, background refetch, HTTP caching) adds complexity with no benefit when latency is sub-millisecond and data lives on the same machine. Zustand is sufficient and already in the stack.

**Implication:** Do NOT add `@tanstack/react-query` or `swr` as a dependency. The state-management rule mentions TanStack Router — that is a documentation error from a previous template, not an active dependency.

---

## 3. Repository pattern in the renderer

**Decision:** Feature repositories abstract `window.forge` IPC calls. Components and hooks never call `window.forge` directly.

**Why:** This is the only way to make renderer code testable without a real Electron process. In tests, `topicRepository` is mocked — not `window.forge`. It also centralizes the IPC surface: if a channel name changes, only the repository changes.

**Implication:** Never call `window.forge.*` outside of `features/*/repository/*.repository.ts`.

---

## 4. SM-2 SRS algorithm over FSRS

**Decision:** Forge uses a SM-2 variant (modified for 4-level rating), not the more modern FSRS algorithm.

**Why:** SM-2 is simpler to implement correctly, well-understood, and sufficient for the v1 feature set. FSRS requires per-user parameter optimization via machine learning which adds significant complexity. The algorithm lives in `features/training/services/srs.service.ts` and is isolated — FSRS can be swapped in v2 without changing the rest of the system.

**Implication:** Do NOT refactor `srs.service.ts` to FSRS unless explicitly requested. The 4-level mapping (`blocked/hard/good/easy`) is intentional and maps directly to the UI flashcard buttons.

---

## 5. AI in main process only, not in renderer via fetch

**Decision:** All Vercel AI SDK calls happen in `main/ai/`. The renderer never calls AI providers directly, not even via `fetch`.

**Why:** The user's API key must never be accessible from the renderer process (which is exposed to any XSS). The key is stored encrypted via electron-store in the main process. Keeping AI in main also allows for queuing, rate limiting, and offline handling at the infrastructure level.

**Implication:** Do not add AI SDK imports in `src/renderer/`. If an AI feature is needed in the renderer (e.g., streaming feedback), it goes through an IPC channel that streams chunks back to the renderer.

---

## 6. Exercises stored locally in SQLite, not generated on-the-fly per session

**Decision:** AI generates exercise banks ahead of time and stores them in the `exercises` table. Sessions pull from this bank, not from live AI calls.

**Why:** Sessions must work offline. Generating exercises during a session would make training impossible without internet. The tradeoff is staleness — exercises can be memorized. This is mitigated by periodic regeneration when online.

**Implication:** Session logic in `training.handlers.ts` should query `exercises` from DB, not call the AI client. The AI client is called in `library.handlers.ts` when a topic is created or content is edited.

---

## 7. Offline queue in main process SQLite, not in memory or renderer

**Decision:** The `offline_queue` table lives in SQLite and is processed by the main process.

**Why:** In-memory queues are lost on app restart. Renderer-side queues are inaccessible after the window closes. SQLite in main guarantees durability across restarts and window lifecycle events.

**Implication:** The renderer only reads queue status via IPC. It never writes to the queue directly.

---

## 8. No Storybook — component development in-app

**Decision:** Forge does not use Storybook for component development.

**Why:** Storybook adds build complexity for a single-developer desktop app. Component iteration happens faster by running the app in dev mode with `pnpm dev`. If isolated component testing is needed, Vitest + RTL is sufficient.

**Implication:** Do not add Storybook or `@storybook/*` packages.
