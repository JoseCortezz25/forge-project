---
paths: src/**/*.{ts,tsx}
---

# Error Handling — IPC Contract and UI Surface

Errors must be explicit, typed, and surfaced at the right layer. Silent failures are bugs.

## IPC Response Contract

Every IPC handler MUST return a discriminated union — never throw across process boundaries:

```typescript
// src/shared/ipc-types.ts
export type IPCResult<T> =
  | { success: true; data: T }
  | { success: false; code: ErrorCode; message?: string }

export type ErrorCode =
  | 'NOT_FOUND'
  | 'UNAUTHORIZED'
  | 'VALIDATION_ERROR'
  | 'DB_ERROR'
  | 'INVALID_API_KEY'
  | 'RATE_LIMITED'
  | 'TIMEOUT'
  | 'OFFLINE'
  | 'AI_ERROR'
  | 'UNKNOWN'
```

## Main Process — IPC Handlers

```typescript
// ✅ CORRECT — catch everything, return typed result
ipcMain.handle('library:createTopic', async (_, params): Promise<IPCResult<Topic>> => {
  try {
    const validated = createTopicSchema.parse(params)  // throws ZodError if invalid
    const topic = db.insert(topics).values({ ...validated, id: crypto.randomUUID(), createdAt: Date.now() }).returning().get()
    return { success: true, data: topic }
  } catch (error) {
    if (error instanceof ZodError) {
      return { success: false, code: 'VALIDATION_ERROR', message: error.message }
    }
    if (error instanceof SqliteError) {
      return { success: false, code: 'DB_ERROR', message: error.message }
    }
    return { success: false, code: 'UNKNOWN', message: String(error) }
  }
})

// ❌ WRONG — throwing across IPC boundary causes unhandled rejection in renderer
ipcMain.handle('library:createTopic', async (_, params) => {
  const topic = db.insert(topics).values(params).returning().get()  // throws on DB error
  return topic  // no error shape
})
```

## Renderer — Repository Layer

Repositories propagate the `IPCResult` shape — they do not swallow errors:

```typescript
// features/library/repository/topic.repository.ts
export const topicRepository = {
  create: async (data: CreateTopicInput): Promise<IPCResult<Topic>> => {
    return forgeApi.library.createTopic(data)  // passes through IPCResult as-is
  },
}
```

## Renderer — Hook Layer

Hooks unwrap `IPCResult` and set store state accordingly:

```typescript
// features/library/hooks/useCreateTopic.ts
export function useCreateTopic() {
  const { setError } = useLibraryStore()

  const create = async (data: CreateTopicInput) => {
    const result = await topicRepository.create(data)

    if (!result.success) {
      // Map error code to user-visible message
      setError(mapErrorCode(result.code))
      return null
    }

    return result.data
  }

  return { create }
}

// src/shared/error-messages.ts — centralized user-facing messages (localized)
export function mapErrorCode(code: ErrorCode): string {
  const messages: Record<ErrorCode, string> = {
    NOT_FOUND: 'The item was not found.',
    INVALID_API_KEY: 'Your API key is invalid. Go to Settings to update it.',
    RATE_LIMITED: 'AI rate limit reached. Try again in a moment.',
    OFFLINE: 'You\'re offline. This will be processed when connection returns.',
    VALIDATION_ERROR: 'Some fields are invalid. Please review your input.',
    DB_ERROR: 'A database error occurred. Restart the app if this persists.',
    AI_ERROR: 'The AI request failed. Check your API key and connection.',
    TIMEOUT: 'The request timed out. Check your connection.',
    UNAUTHORIZED: 'You do not have permission to do this.',
    UNKNOWN: 'An unexpected error occurred.',
  }
  return messages[code] ?? messages.UNKNOWN
}
```

## UI — Error Display

```typescript
// ✅ Use toast for transient errors (action failed)
// ✅ Use inline form errors for validation failures
// ✅ Use error state in component for blocking errors (can't continue without resolving)
// ❌ Never use console.error as the only error handler in production code
// ❌ Never show raw error.message to the user (may contain paths, stack traces)

// Inline error (form validation)
{result?.code === 'VALIDATION_ERROR' && (
  <p data-testid="form-error" className="text-red-500 text-sm">{mapErrorCode('VALIDATION_ERROR')}</p>
)}

// Toast (async action failure)
if (!result.success) {
  toast.error(mapErrorCode(result.code))
}
```

## Error Boundaries

Every page-level component must be wrapped in an error boundary. Put boundaries at the `pages/` level:

```typescript
// app/router.tsx
<ErrorBoundary fallback={<AppErrorFallback />}>
  <Routes>
    <Route path="/library" element={<LibraryPage />} />
    ...
  </Routes>
</ErrorBoundary>
```

## Rules

- **Never throw across IPC.** Return `IPCResult`, always.
- **Never expose raw errors to UI.** Map via `mapErrorCode` before displaying.
- **No silent catch.** Every `catch` block either returns an error result or re-throws.
- **Never `console.error` as the only handler.** It's a development debugging tool, not error handling.
- **AI errors are expected.** Rate limits, invalid keys, and timeouts happen in normal usage — handle all three explicitly.
- **Offline is not an error.** Treat `OFFLINE` as a state to communicate, not an error to surface aggressively.
