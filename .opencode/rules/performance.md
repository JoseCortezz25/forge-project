---
paths: src/**/*.{ts,tsx}
---

# Performance

Electron apps bundle a full Chromium instance. Performance mistakes are amplified compared to web apps.

## Startup Time

### Lazy Load Routes
Use `React.lazy()` for all non-critical routes. Only the main/landing view should load eagerly.

```typescript
// src/routes/settings/index.tsx — lazy loaded
const SettingsPage = React.lazy(() => import('./settings-page'));

// Wrap with Suspense
<Suspense fallback={<div className="flex h-full items-center justify-center"><Spinner /></div>}>
  <SettingsPage />
</Suspense>
```

### Defer Heavy Imports
Do not import large libraries at the top of entry files. Import them inside the functions that need them.

```typescript
// ❌ Top-level import slows startup for all users
import { parseExcel } from 'heavy-excel-lib';

// ✅ Dynamic import on demand
async function handleImportExcel(path: string) {
  const { parseExcel } = await import('heavy-excel-lib');
  return parseExcel(path);
}
```

### Main Process Startup
- Defer anything not needed for the initial window to the `app.whenReady()` callback.
- Register IPC handlers before showing the window.
- Load window URL last (after all handlers are ready).

## Memory Management

### Destroy Unused Windows
When a secondary window (e.g., settings, about) is closed, destroy it — do not just hide it.

```typescript
// ❌ Hiding keeps the renderer alive in memory
win.on('close', (e) => { e.preventDefault(); win.hide(); });

// ✅ Destroy and recreate when needed
win.on('close', () => { settingsWindow = null; });
```

### Clean Up IPC Listeners
Every IPC listener registered in a React `useEffect` MUST be removed in the cleanup function.

```typescript
useEffect(() => {
  const handler = (_event: IpcRendererEvent, data: UpdateData) => {
    setUpdateAvailable(true);
    setUpdateVersion(data.version);
  };
  ipcRenderer.on('app:update-available', handler);

  // REQUIRED cleanup — missing this is a memory leak
  return () => {
    ipcRenderer.removeListener('app:update-available', handler);
  };
}, []);
```

### Monitor Memory
Use Electron DevTools (Memory tab) periodically during development to detect leaks. Enable with:

```typescript
win.webContents.openDevTools(); // Development only
```

## Rendering Optimization

### React.memo
Memoize components that receive stable props and are expensive to render:

```typescript
const FileListItem = React.memo(({ file, isSelected, onSelect }: FileListItemProps) => {
  return <div onClick={() => onSelect(file.path)}>{file.name}</div>;
});
```

Only memoize when you have measured a performance problem. Premature memoization adds complexity.

### useMemo and useCallback
Use `useMemo` for expensive computations. Use `useCallback` for functions passed as props to memoized components.

```typescript
// Only when the list is large (500+ items)
const sortedFiles = useMemo(
  () => [...files].sort((a, b) => a.name.localeCompare(b.name)),
  [files]
);
```

### Virtual Scrolling
For lists with 100+ items, use virtual scrolling (`@tanstack/react-virtual` or `react-window`):

```typescript
import { useVirtualizer } from '@tanstack/react-virtual';

function FileList({ files }: { files: FileItem[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: files.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40, // row height in px
  });

  return (
    <div ref={parentRef} className="h-full overflow-auto">
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map((item) => (
          <div key={item.key} style={{ transform: `translateY(${item.start}px)` }}>
            <FileListItem file={files[item.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

## IPC Performance

### Batch Requests
Never call IPC inside a loop. Batch all data into a single IPC call.

```typescript
// ❌ One IPC call per file — extremely slow
for (const file of files) {
  await window.api.invoke('file:get-metadata', { path: file });
}

// ✅ One batched call
await window.api.invoke('file:get-metadata-batch', { paths: files });
```

### Debounce Rapid Calls
When user actions trigger IPC (e.g., search input, drag events), debounce before calling:

```typescript
const debouncedSearch = useMemo(
  () => debounce((query: string) => {
    window.api.invoke('file:search', { query });
  }, 300),
  []
);
```

### Cache in Renderer
If the same data is fetched multiple times, cache the result in Zustand. Do not re-request data that hasn't changed.

## Bundle Size

- Analyze the renderer bundle with Vite's `rollup-plugin-visualizer` when bundle size grows unexpectedly.
- Code-split by route — each route loads only what it needs.
- Prefer libraries with good tree-shaking (e.g., `lucide-react` over icon libraries with poor tree-shaking).
- Set `asar: true` in Electron Forge config to compress the app bundle.
