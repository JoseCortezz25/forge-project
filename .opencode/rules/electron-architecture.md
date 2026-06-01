---
paths: src/**/*.{ts,tsx}
---

# Electron Architecture

## Process Model

Electron has two distinct process types. Understanding this boundary is the foundation of everything else.

### Main Process (`src/main.ts`, `src/ipc/`)
- Runs in Node.js. Has full access to the OS, file system, and native APIs.
- Owns: window lifecycle, app lifecycle events, native menus, system tray, file system access, auto-updates.
- There is only ONE main process per application.
- **Cannot render UI**. Cannot import React or renderer code.

### Renderer Process (`src/renderer.ts`, `src/components/`, `src/routes/`)
- Runs in Chromium. Has access to the DOM and browser APIs.
- Owns: React rendering, DOM manipulation, user input handling.
- Has **no direct access** to Node.js APIs (`fs`, `path`, `os`, etc.).
- Must communicate with the main process via IPC to perform system operations.

### Preload Script (`src/preload.ts`)
- Runs in a privileged context before the renderer loads.
- The ONLY place where Node.js and browser APIs coexist.
- Its sole purpose is to expose a typed, minimal API to the renderer via `contextBridge`.
- **Must stay minimal**: only expose what the renderer actually needs.
- Can only import from `src/shared/`.

```typescript
// src/preload.ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('api', {
  // Expose specific functions, not ipcRenderer itself
  readFile: (path: string) => ipcRenderer.invoke('file:read', { path }),
  openFileDialog: () => ipcRenderer.invoke('dialog:open-file'),
});
```

## IPC Communication

IPC is the ONLY way for the renderer to communicate with the main process.

### Renderer → Main (invoke/handle)
Use `ipcRenderer.invoke()` for request-response patterns:

```typescript
// Renderer (via preload API)
const content = await window.api.readFile('/path/to/file');

// Main process (IPC handler)
ipcMain.handle('file:read', async (_event, { path }) => {
  return fs.readFileSync(path, 'utf-8');
});
```

### Main → Renderer (send/on)
Use `webContents.send()` for events the main process pushes to the renderer:

```typescript
// Main process — push an event to the renderer
mainWindow.webContents.send('app:update-available', { version: '2.0.0' });

// Renderer — listen for main process events
ipcRenderer.on('app:update-available', (_event, data) => {
  setUpdateVersion(data.version);
});
```

### Rules
- **Never expose `ipcRenderer` directly** to the renderer via `contextBridge`. Always wrap calls in named functions.
- **Always validate input** in main process IPC handlers. Never trust renderer input.
- **Clean up listeners** in React `useEffect` cleanup functions to prevent memory leaks.
- **One handler per channel**: do not register multiple `ipcMain.handle()` for the same channel.

```typescript
// ✅ Correct: clean up IPC listener in useEffect
useEffect(() => {
  const handler = (_event: IpcRendererEvent, data: UpdateData) => {
    setUpdateData(data);
  };
  ipcRenderer.on('app:update-available', handler);

  return () => {
    ipcRenderer.removeListener('app:update-available', handler);
  };
}, []);
```

## Window Management

- Define window creation logic in the main process.
- Store window references to prevent garbage collection: `let mainWindow: BrowserWindow | null`.
- Restore window bounds from persisted state (use `electron-store`).
- Use `win.on('close')` to save state before the window is destroyed.

```typescript
// Restore window size from last session
const { width, height } = store.get('windowBounds', { width: 1280, height: 800 });
const win = new BrowserWindow({ width, height, ... });

win.on('close', () => {
  store.set('windowBounds', win.getBounds());
});
```

## Native OS Features

### Application Menu
Use `Menu.buildFromTemplate()` to define the app menu. Use the `role` property for standard actions (cut, copy, paste, quit) — they get native behavior automatically.

```typescript
Menu.setApplicationMenu(Menu.buildFromTemplate([
  { label: 'File', submenu: [{ role: 'quit' }] },
  { label: 'Edit', submenu: [{ role: 'undo' }, { role: 'redo' }] },
]));
```

### System Tray
Create tray in main process. Always provide a context menu with at minimum "Show" and "Quit".

### Dialogs
All file/folder dialogs must be opened in the main process via `dialog.showOpenDialog()`. The renderer requests the dialog via IPC.

### Notifications
Use Electron's native `Notification` API in the main process for system-level notifications.

## Single Instance Lock

Always enforce a single application instance using `app.requestSingleInstanceLock()`:

```typescript
const gotLock = app.requestSingleInstanceLock();
if (!gotLock) {
  app.quit();
} else {
  app.on('second-instance', () => {
    if (mainWindow) {
      if (mainWindow.isMinimized()) mainWindow.restore();
      mainWindow.focus();
    }
  });
}
```
