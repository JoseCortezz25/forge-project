---
paths: src/**/*.{ts,tsx}
---

# Code Quality and TypeScript Conventions

## TypeScript Rules

### No Unused Variables
- All variables, functions, imports, and parameters must be used. Remove unused code.
- **Exception**: Variables prefixed with `_` are allowed intentionally unused (e.g., `_unusedParam`).

### No Explicit `any` Type
Never use `any`. Use proper types, interfaces, or `unknown` when the type is truly unknown.

```typescript
// ❌ Incorrect
function processData(data: any) { ... }

// ✅ Correct
function processData(data: unknown) { ... }
function processData(data: UserData) { ... }
```

### No Default Exports
Always use named exports. Default exports make refactoring harder and reduce IDE support.

```typescript
// ✅ Correct
export function useAuth() {}
export const ipcChannels = {};
export type User = {};

// ❌ Incorrect
export default function useAuth() {}
export default ipcChannels;
```

**Exception**: Electron entry files (`main.ts`, `preload.ts`) and route files.

### No Barrel Files
Do not create `index.ts` files that only re-export from other modules.

```typescript
// ❌ Incorrect — DO NOT create barrel re-exports
// src/ipc/index.ts
export * from './handlers';
export * from './channels';

// ✅ Correct — Direct imports
import { fileHandlers } from '@/ipc/file.handlers';
import { IPC_CHANNELS } from '@/shared/ipc-channels';
```

### No Hardcoded Strings in UI
Text displayed in the UI must never be hardcoded inline. Use the localization system.

```typescript
// ❌ Incorrect
<button>Save</button>

// ✅ Correct
import { messages } from '@/localization/messages';
<button>{messages.common.actions.save}</button>
```

## Console Usage
- Avoid `console.log` in production code.
- Use the app's logger utility (`src/utils/logger.util.ts`) instead.
- Console statements are acceptable during development but must be removed before committing.

## Best Practices Summary
1. **Always use proper TypeScript types** — never use `any`
2. **Remove unused code** — keep the codebase clean
3. **Named exports only** — except Electron entry points and route files
4. **No barrel files** — use direct imports
5. **Type safety first** — leverage TypeScript's type system fully
6. **No hardcoded UI strings** — use the localization system
