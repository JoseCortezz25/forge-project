---
paths: src/**/*.{ts,tsx}
---

# Naming Conventions

## Files and Directories

### Directories
Use **kebab-case** for all directories without exception.

- **Valid**: `ipc-handlers/`, `main-window/`, `user-settings/`
- **Incorrect**: `IpcHandlers/`, `mainWindow/`, `user_settings/`

### React Component Files
Files that export a React component must use **kebab-case.tsx**.

- **Valid**: `settings-panel.tsx`, `title-bar.tsx`, `file-browser.tsx`
- **Incorrect**: `SettingsPanel.tsx`, `TitleBar.tsx`

### Hook Files
Custom hooks must start with `use-` prefix in **kebab-case**.

- **Valid**: `use-file-dialog.ts`, `use-window-state.ts`, `use-ipc.ts`
- **Incorrect**: `useFileDialog.ts`, `file-dialog-hook.ts`

### Store Files (Zustand)
Zustand stores must include the `.store` suffix.

- **Valid**: `app.store.ts`, `window.store.ts`, `preferences.store.ts`
- **Incorrect**: `appStore.ts`, `store-app.ts`

### IPC Handler Files
IPC handler files must include the `.handlers` suffix.

- **Valid**: `file.handlers.ts`, `dialog.handlers.ts`, `window.handlers.ts`
- **Incorrect**: `fileHandlers.ts`, `handle-file.ts`

### Schema Files (Zod)
Validation schemas must include the `.schema` suffix.

- **Valid**: `preferences.schema.ts`, `file-open.schema.ts`, `ipc-request.schema.ts`
- **Incorrect**: `preferencesSchema.ts`, `validation-preferences.ts`

### Type Files
Files dedicated exclusively to TypeScript definitions must use the `.types` suffix.

- **Valid**: `ipc.types.ts`, `window.types.ts`, `preferences.types.ts`
- **Incorrect**: `types.ts`, `ipcTypes.ts`

### Service/Utility Files
- Services: `.service.ts` — `file-system.service.ts`, `auto-update.service.ts`
- Utilities: `.util.ts` — `path.util.ts`, `format.util.ts`

## Variables and Constants

### Boolean State Variables
All boolean variables must use semantic prefixes: `is`, `has`, `should`, `can`.

- `is`: Current state — `isLoading`, `isMaximized`, `isVisible`
- `has`: Possession — `hasUpdate`, `hasError`, `hasSelection`
- `should`: Intention — `shouldRestart`, `shouldMinimize`
- `can`: Capability — `canEdit`, `canSave`, `canClose`

**Incorrect**: `loading`, `error`, `update` (missing prefix).

### Global Constants
Immutable values must use **SCREAMING_SNAKE_CASE**.

- **Valid**: `APP_NAME`, `IPC_CHANNELS`, `DEFAULT_WINDOW_WIDTH`
- **Incorrect**: `appName`, `ipcChannels`

## Functions and Methods

### Event Handlers
Functions responding to user or system events must use the `handle` prefix.

- **Valid**: `handleFileOpen`, `handleWindowClose`, `handleUpdateInstall`
- **Incorrect**: `onFileOpen`, `fileOpen`, `fileOpenHandler`

**Note**: In component props use `on` prefix (e.g., `onClose`), but the implementation uses `handle`.

### IPC Invoke Functions
Functions that call IPC must use `invoke` or `send` prefix.

- **Valid**: `invokeFileRead`, `invokeOpenDialog`, `sendWindowMinimize`
- **Incorrect**: `fileRead`, `openDialog`

### Transformation Functions
Pure functions transforming data use **Verb + Object** structure.

- **Valid**: `parsePreferences`, `transformPathToUrl`, `formatFileSize`
- **Incorrect**: `preferenceParser`, `pathUrl`

## React Components

### Component Names
All React components must use **PascalCase**.

```typescript
// ✅ Correct
export function TitleBar() { ... }
export function SettingsPanel() { ... }

// ❌ Incorrect
export default function TitleBar() { ... } // no default
export function titleBar() { ... }         // not PascalCase
```

### Component Props
Prop interfaces must match the component name with a `Props` suffix.

```typescript
interface TitleBarProps {
  onMinimize: () => void;
  onMaximize: () => void;
  title: string;
}

export function TitleBar({ onMinimize, onMaximize, title }: TitleBarProps) {
  /* ... */
}
```

## IPC Channels

### Channel Name Format
IPC channels must use the **`domain:action`** format in kebab-case.

```typescript
// ✅ Correct
'file:read'
'file:write'
'dialog:open-file'
'window:minimize'
'app:get-version'
'preferences:save'

// ❌ Incorrect
'readFile'
'FILE_READ'
'getVersion'
```

## Types and Schemas

### Interfaces and Types
TypeScript definitions must use **PascalCase** without `I` prefix or `Interface` suffix.

- **Valid**: `WindowState`, `UserPreferences`, `IpcResponse`
- **Incorrect**: `IWindowState`, `UserPreferencesInterface`

### Zod Schemas
Variables containing Zod schemas must end with the `Schema` suffix in camelCase.

```typescript
export const preferencesSchema = z.object({ ... });
export type Preferences = z.infer<typeof preferencesSchema>;
```
