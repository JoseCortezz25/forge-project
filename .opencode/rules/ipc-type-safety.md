---
paths: src/**/*.{ts,tsx}
---

# IPC Type Safety

IPC channels are the API of the desktop app. Untyped string channels cause runtime bugs that are invisible at compile time. All channels must be fully typed.

## Channel Registry (`src/shared/ipc-channels.ts`)

Define all channels in a single shared file accessible to both main and renderer:

```typescript
// src/shared/ipc-channels.ts
import { z } from 'zod';

// --- Schemas ---

export const fileReadRequestSchema = z.object({
  path: z.string().min(1),
});

export const fileReadResponseSchema = z.object({
  content: z.string(),
});

export const openFileDialogResponseSchema = z.object({
  filePath: z.string().nullable(),
});

// --- Channel Registry ---

export const IPC_CHANNELS = {
  'file:read': {
    request: fileReadRequestSchema,
    response: fileReadResponseSchema,
  },
  'dialog:open-file': {
    request: z.object({}),
    response: openFileDialogResponseSchema,
  },
  'window:minimize': {
    request: z.object({}),
    response: z.void(),
  },
  'app:get-version': {
    request: z.object({}),
    response: z.object({ version: z.string() }),
  },
} as const;

export type IpcChannels = typeof IPC_CHANNELS;
export type IpcChannel = keyof IpcChannels;
```

## Main Process Handlers (`src/ipc/*.handlers.ts`)

Use schemas to validate input AND output:

```typescript
// src/ipc/file.handlers.ts
import { ipcMain } from 'electron';
import { IPC_CHANNELS } from '@/shared/ipc-channels';
import fs from 'fs';

export function registerFileHandlers() {
  ipcMain.handle('file:read', async (_event, input) => {
    const { path } = IPC_CHANNELS['file:read'].request.parse(input);
    const content = fs.readFileSync(path, 'utf-8');
    return IPC_CHANNELS['file:read'].response.parse({ content });
  });
}
```

## Preload Script Bridge (`src/preload.ts`)

The preload exposes typed wrapper functions — never the raw `ipcRenderer`:

```typescript
// src/preload.ts
import { contextBridge, ipcRenderer } from 'electron';
import type { IpcChannels } from '@/shared/ipc-channels';
import { z } from 'zod';

type InvokeResult<K extends keyof IpcChannels> =
  z.infer<IpcChannels[K]['response']>;

type InvokeRequest<K extends keyof IpcChannels> =
  z.infer<IpcChannels[K]['request']>;

const api = {
  invoke: <K extends keyof IpcChannels>(
    channel: K,
    request: InvokeRequest<K>
  ): Promise<InvokeResult<K>> => {
    return ipcRenderer.invoke(channel, request);
  },
};

contextBridge.exposeInMainWorld('api', api);
```

## Window Type Augmentation (`src/types/window.d.ts`)

Add the `api` type to the global `window` object so the renderer has autocomplete:

```typescript
// src/types/window.d.ts
import type { IpcChannels } from '@/shared/ipc-channels';
import type { z } from 'zod';

type InvokeResult<K extends keyof IpcChannels> =
  z.infer<IpcChannels[K]['response']>;

type InvokeRequest<K extends keyof IpcChannels> =
  z.infer<IpcChannels[K]['request']>;

declare global {
  interface Window {
    api: {
      invoke: <K extends keyof IpcChannels>(
        channel: K,
        request: InvokeRequest<K>
      ) => Promise<InvokeResult<K>>;
    };
  }
}
```

## Renderer Usage (`src/actions/*/use-*.ts`)

Renderer never calls `window.api.invoke()` directly in components. Business logic is wrapped in custom hooks inside `src/actions/`:

```typescript
// src/actions/file/use-file-read.ts
export function useFileRead() {
  const [content, setContent] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  const readFile = useCallback(async (path: string) => {
    setIsLoading(true);
    // Fully typed — TypeScript knows the request shape and return type
    const result = await window.api.invoke('file:read', { path });
    setContent(result.content);
    setIsLoading(false);
  }, []);

  return { content, isLoading, readFile };
}
```

## Rules

1. **All channels must be in `src/shared/ipc-channels.ts`** — never define channel strings inline.
2. **Use `IPC_CHANNELS` constant for channel names** — never use bare string literals as channel names.
3. **Validate input in every handler** with `.parse()` — throws if the renderer sends invalid data.
4. **Wrap all IPC calls in custom hooks** inside `src/actions/` — components never call `window.api.invoke()` directly.
5. **Augment `window` type** so the renderer has full type safety without `any` casts.
