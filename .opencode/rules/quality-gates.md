---
paths: src/**/*.{ts,tsx}
---

# Quality Gates — Measurable Thresholds

Hard limits enforced by tooling and verified before marking any task done.

## Type Safety

- `pnpm typecheck` must pass with zero errors before any task is complete.
- No `any` — use `unknown` when type is genuinely unknown, then narrow.
- No type assertions (`as T`) without a comment explaining why it is safe.
- No `// @ts-ignore` or `// @ts-expect-error` without a ticket/issue reference.

## Complexity Caps

| Metric | Limit | Why |
|---|---|---|
| Cyclomatic complexity per function | ≤ 10 | Measurable with Biome/ESLint |
| Nesting depth | ≤ 4 levels | Beyond 4 = extract function |
| Function length | ≤ 50 lines | Beyond 50 = extract or decompose |
| File length | ≤ 300 lines | Beyond 300 = split module |
| IPC handler body | ≤ 30 lines | Beyond 30 = extract to service in main |
| React component | ≤ 150 lines | Beyond 150 = split into sub-components |

## Test Coverage Floors

| Layer | Minimum coverage | Tool |
|---|---|---|
| `features/*/services/` | 90% | Vitest |
| `features/*/repository/` | 80% | Vitest (mocking IPC) |
| `features/*/hooks/` | 70% | Vitest + RTL |
| `ui/molecules/` | 60% | Vitest + RTL |
| `ui/organisms/` | 50% | Vitest + RTL |
| `ipc-handlers/` | 80% | Vitest (mocking DB) |

Coverage is checked with `pnpm test:coverage`. A PR that drops coverage below floor is blocked.

## Naming

- All directories: kebab-case, no exceptions.
- Boolean variables: `is`, `has`, `should` prefix.
- Event handlers: `handle` prefix.
- Zustand stores: `use*Store` (e.g., `useSessionStore`).
- Repositories: `*Repository` (e.g., `topicRepository`).
- IPC channels: `domain:action` format (e.g., `training:submitAnswer`).

## Import Rules

- `src/renderer/**` MUST NOT import from `src/main/**`.
- `src/main/**` MUST NOT import from `src/renderer/**`.
- `src/preload/**` MUST ONLY import from `src/shared/**`.
- `features/*` MUST NOT import from sibling `features/*` (use global store or events).
- `ui/**` MUST NOT import from `features/**`.

These are enforced via Dependency Cruiser (`.dependency-cruiser.cjs`). If the file doesn't exist yet, surface the violation in code review.

## Before Marking a Task Done

```
[ ] pnpm typecheck — zero errors
[ ] pnpm lint — zero warnings in changed files
[ ] pnpm test — all tests pass
[ ] No function exceeds 50 lines
[ ] No new any types introduced
[ ] New code has at least one test
[ ] data-testid present on all new interactive elements
```
