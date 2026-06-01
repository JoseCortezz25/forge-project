---
paths: src/**/*.{ts,tsx}
---

# Localization and Text Management

Static text displayed in the UI must never be hardcoded inline. All UI strings are centralized in `src/localization/messages.ts`. This enforces consistency and prepares the app for future i18n.

## Single Source of Truth

All UI text lives in one file: `src/localization/messages.ts`.

```typescript
// src/localization/messages.ts
export const messages = {
  common: {
    actions: {
      save: 'Save',
      cancel: 'Cancel',
      delete: 'Delete',
      open: 'Open',
      close: 'Close',
    },
    states: {
      loading: 'Loading...',
      error: 'Something went wrong',
      empty: 'No items found',
    },
  },
  titleBar: {
    minimize: 'Minimize',
    maximize: 'Maximize',
    restore: 'Restore',
    close: 'Close',
  },
  settings: {
    title: 'Settings',
    sections: {
      appearance: 'Appearance',
      general: 'General',
    },
    theme: {
      label: 'Theme',
      light: 'Light',
      dark: 'Dark',
      system: 'System',
    },
  },
  fileExplorer: {
    title: 'Files',
    noFiles: 'No files open',
    openFile: 'Open file',
    recentFiles: 'Recent Files',
  },
} as const;
```

## Usage in Components

Import `messages` and use the appropriate key. Never concatenate strings manually in JSX.

```typescript
// ✅ Correct
import { messages } from '@/localization/messages';

export function SettingsPanel() {
  return (
    <div>
      <h1>{messages.settings.title}</h1>
      <button>{messages.common.actions.save}</button>
    </div>
  );
}

// ❌ Incorrect — hardcoded strings
export function SettingsPanel() {
  return (
    <div>
      <h1>Settings</h1>
      <button>Save</button>
    </div>
  );
}
```

## Dynamic Text

For text that requires dynamic values, export functions from `messages.ts`:

```typescript
export const messages = {
  // ...
  fileExplorer: {
    fileCount: (count: number) => `${count} ${count === 1 ? 'file' : 'files'}`,
    openedFile: (name: string) => `Opened: ${name}`,
  },
} as const;

// Usage
<span>{messages.fileExplorer.fileCount(files.length)}</span>
```

## Accessibility Labels

ARIA labels must also come from `messages.ts`:

```typescript
export const messages = {
  // ...
  a11y: {
    closeButton: 'Close dialog',
    fileTree: 'File tree',
    searchInput: 'Search files',
  },
} as const;

// Usage
<button aria-label={messages.a11y.closeButton}>
  <XIcon />
</button>
```

## Rules

1. **No inline strings** in JSX — zero exceptions for user-visible text.
2. **No string duplication** — if two places show the same text, use the same `messages` key.
3. **Use `as const`** — ensures TypeScript infers literal types, not just `string`.
4. **Functions for dynamic text** — never use template literals directly in JSX.
5. **Accessibility labels included** — `aria-label`, `title`, `alt` attributes must come from `messages`.
6. **Error messages included** — don't hardcode error text in catch blocks; use `messages.common.states.error` or define a specific key.
