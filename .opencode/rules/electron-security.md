---
paths: src/**/*.{ts,tsx}
---

# Electron Security

Security in Electron is non-negotiable. A compromised renderer can become a full system compromise if security defaults are not enforced.

## BrowserWindow Security Defaults

These settings are MANDATORY on every `BrowserWindow` created in this application:

```typescript
const win = new BrowserWindow({
  webPreferences: {
    nodeIntegration: false,              // NEVER true — disables Node.js in renderer
    contextIsolation: true,              // MUST be true — isolates preload from renderer
    sandbox: true,                       // OS-level sandboxing
    webSecurity: true,                   // Keep browser security checks
    allowRunningInsecureContent: false,  // No mixed content
    preload: path.join(__dirname, 'preload.js'),
  }
});
```

- `nodeIntegration: false` — disabling this is the most important security rule. Without it, any XSS in the renderer gives full Node.js access.
- `contextIsolation: true` — prevents the renderer from accessing preload script variables. Required for `contextBridge` to work correctly.
- Never set `nodeIntegrationInWorker: true` or `nodeIntegrationInSubFrames: true`.

## Preload Script Rules

The preload script is the single attack surface between processes. Keep it minimal and audited.

```typescript
// ✅ Correct — expose specific named functions
contextBridge.exposeInMainWorld('api', {
  readFile: (path: string) => ipcRenderer.invoke('file:read', { path }),
});

// ❌ WRONG — never expose raw ipcRenderer, require, or eval
contextBridge.exposeInMainWorld('api', {
  ipcRenderer,   // Exposes the entire IPC API
  require,       // Gives renderer Node.js access
});
```

### Rules for preload.ts
- Only expose functions, never objects with broad access.
- Validate all arguments before passing them to `ipcRenderer.invoke()`.
- Never expose `eval`, `Function`, `require`, or `ipcRenderer` directly.
- Keep the exposed API surface as small as possible.

## IPC Input Validation

The main process must NEVER trust input from the renderer. Validate all IPC handler inputs:

```typescript
import { z } from 'zod';

const fileReadSchema = z.object({
  path: z.string().min(1),
});

ipcMain.handle('file:read', async (_event, input) => {
  const { path } = fileReadSchema.parse(input); // throws if invalid
  return fs.readFileSync(path, 'utf-8');
});
```

- Path traversal: Validate that file paths do not escape allowed directories.
- Shell injection: Never pass user-provided input to `shell.exec()` or `child_process`.
- Sanitize all user input before using it in file system or OS operations.

## Content Security Policy (CSP)

Define a strict CSP via the `session` API in the main process. Never use `unsafe-inline` or `unsafe-eval` in production.

```typescript
// In main process — set CSP on session
session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
  callback({
    responseHeaders: {
      ...details.responseHeaders,
      'Content-Security-Policy': [
        "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;"
      ]
    }
  });
});
```

**Note**: `style-src 'unsafe-inline'` is required for Tailwind CSS injected styles. All other sources must be `'self'`.

## External Content

- **Never load remote content** in a BrowserWindow unless absolutely required.
- If loading remote content is necessary, use a separate BrowserWindow with the most restrictive settings possible.
- Use `will-navigate` and `will-redirect` events to validate URLs before navigation.
- Block all external navigation by default:

```typescript
win.webContents.on('will-navigate', (event, url) => {
  const appUrl = MAIN_WINDOW_VITE_DEV_SERVER_URL ?? `file:///${__dirname}`;
  if (!url.startsWith(appUrl)) {
    event.preventDefault();
    shell.openExternal(url); // Open in default browser instead
  }
});
```

## Sensitive Data

- Never store sensitive data (API keys, tokens, passwords) in `localStorage` or `electron-store` without encryption.
- Use Electron's `safeStorage` API to encrypt sensitive values before storing.
- Never include secrets in the application bundle or source code.
- Use environment variables at build time only for non-sensitive configuration.

## Protocol Security

- Disable the `remote` module — it is deprecated and a security risk.
- If registering custom protocols, validate all URLs against an allowlist.
- Use `protocol.registerFileProtocol()` only for well-defined, static file serving.
