---
paths: src/**/*.{ts,tsx}
---

# State Management

State in an Electron app lives in two places: the main process and the renderer. Understanding what belongs where prevents over-engineering and data sync bugs.

## Where State Lives

| State Type | Location | Tool |
|---|---|---|
| App settings / user preferences | Main process | `electron-store` |
| Window bounds, position | Main process | `electron-store` |
| Recent files, app-wide persistent data | Main process | `electron-store` |
| UI state (modals, sidebar, theme) | Renderer | Zustand |
| Domain state (selected item, loaded data) | Renderer | Zustand |
| URL-based state (current route params) | Renderer | TanStack Router |
| Local input state (text field value) | Renderer | `useState` |
| Server/API data (if applicable) | Renderer | TanStack Query |
| Form state | Renderer | React Hook Form + Zod |

## Main Process State (`electron-store`)

Use `electron-store` for persistent app state. Access it ONLY in the main process via IPC handlers.

```typescript
// src/ipc/preferences.handlers.ts
import Store from 'electron-store';
import { ipcMain } from 'electron';

const store = new Store({
  defaults: {
    windowBounds: { width: 1280, height: 800 },
    theme: 'system',
    recentFiles: [] as string[],
  },
});

ipcMain.handle('preferences:get', () => store.store);
ipcMain.handle('preferences:set', (_event, { key, value }) => {
  store.set(key, value);
});
```

The renderer never accesses `electron-store` directly. It fetches preferences via IPC on initialization and updates them via IPC on change.

## Renderer State (Zustand)

Zustand is the preferred state management solution in the renderer. Create one store per domain in `src/actions/{domain}/{domain}.store.ts`.

```typescript
// src/actions/preferences/preferences.store.ts
import { create } from 'zustand';

interface PreferencesState {
  theme: 'light' | 'dark' | 'system';
  recentFiles: string[];
  setTheme: (theme: PreferencesState['theme']) => void;
}

export const usePreferencesStore = create<PreferencesState>((set) => ({
  theme: 'system',
  recentFiles: [],
  setTheme: (theme) => set({ theme }),
}));
```

### Zustand Rules
- One store per domain — do NOT create a single global store.
- Stores must only contain UI/client state. Persistent state lives in the main process.
- Never call `window.api.invoke()` inside a store. Use hooks to bridge IPC and store.

## Cross-Process Synchronization

The pattern for syncing state between main and renderer:

1. **Renderer fetches initial state** via IPC on mount.
2. **Renderer updates state** via IPC calls (fire-and-forget or await).
3. **Main pushes changes** to renderer via `webContents.send()` when necessary.

```typescript
// src/actions/preferences/use-preferences.ts
import { useEffect } from 'react';
import { usePreferencesStore } from './preferences.store';

export function usePreferences() {
  const { theme, setTheme } = usePreferencesStore();

  // Fetch once on mount
  useEffect(() => {
    window.api.invoke('preferences:get', {}).then((prefs) => {
      setTheme(prefs.theme);
    });

    // Listen for main-process-initiated updates (e.g., from menu actions)
    const handler = (_event: Event, prefs: typeof prefs) => {
      setTheme(prefs.theme);
    };
    ipcRenderer.on('preferences:updated', handler);
    return () => ipcRenderer.removeListener('preferences:updated', handler);
  }, [setTheme]);

  const updateTheme = async (newTheme: typeof theme) => {
    setTheme(newTheme); // Optimistic update
    await window.api.invoke('preferences:set', { key: 'theme', value: newTheme });
  };

  return { theme, updateTheme };
}
```

### Optimization Rules
- **Fetch once, cache in Zustand**: Do not call IPC on every render.
- **Optimistic updates**: Update Zustand immediately, then persist via IPC.
- **Debounce rapid IPC calls**: For settings that change on every keystroke, debounce before persisting.
- **Batch IPC calls**: Fetch all preferences in one `preferences:get` call, not one call per key.

## Anti-Patterns

```typescript
// ❌ Calling IPC inside a Zustand store action
const store = create((set) => ({
  loadPreferences: async () => {
    const prefs = await window.api.invoke('preferences:get', {}); // WRONG
    set(prefs);
  },
}));

// ✅ Call IPC in a hook, update the store from there
export function usePreferences() {
  const setPrefs = usePreferencesStore((s) => s.setPreferences);
  useEffect(() => {
    window.api.invoke('preferences:get', {}).then(setPrefs);
  }, [setPrefs]);
}
```

```typescript
// ❌ Calling IPC on every render or in render body
function MyComponent() {
  const [data, setData] = useState(null);
  window.api.invoke('data:get', {}).then(setData); // WRONG — runs on every render

  // ✅ Use useEffect with proper dependencies
  useEffect(() => {
    window.api.invoke('data:get', {}).then(setData);
  }, []);
}
```
