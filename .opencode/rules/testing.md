---
paths: src/**/*.{ts,tsx}
---

# Testing

## Testing Pyramid

| Level | Target % | Tool | Speed |
|---|---|---|---|
| Unit | 70% | Vitest + React Testing Library | Fast |
| Integration | 20% | Vitest + RTL | Medium |
| E2E | 10% | Playwright | Slow |

Run faster tests first. Unit tests run on every change. E2E tests run on CI only for critical paths.

## Unit Testing (Vitest + React Testing Library)

### Test Behavior, Not Implementation
Test what components DO (render, respond to user), not HOW they do it (internal state, private functions).

```typescript
// ✅ Correct — tests behavior
test('saves preferences when user clicks save', async () => {
  render(<SettingsPanel />);
  await userEvent.click(screen.getByRole('button', { name: /save/i }));
  expect(screen.getByText(/saved/i)).toBeInTheDocument();
});

// ❌ Incorrect — tests implementation
test('calls setState with correct value', () => {
  const { result } = renderHook(() => useSettings());
  expect(result.current.isLoading).toBe(false); // testing internals
});
```

### Querying by Role and Label
Use `screen.getByRole()` and `screen.getByLabelText()` — never `querySelector` or test IDs (except as last resort).

```typescript
// ✅ Correct
screen.getByRole('button', { name: /open file/i });
screen.getByLabelText(/theme/i);

// ❌ Incorrect
document.querySelector('.save-btn');
screen.getByTestId('save-button');
```

### Mocking IPC
Mock `window.api` in unit tests. Never call real Electron APIs in tests.

```typescript
// src/tests/setup.ts (vitest setup file)
const mockApi = {
  invoke: vi.fn(),
};
Object.defineProperty(window, 'api', { value: mockApi });

// In tests — configure mock per test
test('loads file content', async () => {
  vi.mocked(window.api.invoke).mockResolvedValueOnce({ content: 'file content' });
  render(<FileViewer path="/test/file.txt" />);
  expect(await screen.findByText('file content')).toBeInTheDocument();
});
```

### File Location
Unit tests live next to the code they test OR in `src/tests/unit/` mirroring the source structure.

```
src/
├── actions/
│   └── file/
│       ├── use-file-read.ts
│       └── use-file-read.test.ts   ← next to the file
└── tests/
    └── unit/
        └── utils/
            └── path.util.test.ts    ← or in tests/ mirror
```

## Integration Testing

Integration tests verify that multiple pieces work together. Test feature flows, not individual functions.

```typescript
// src/tests/integration/settings.test.tsx
describe('Settings Feature', () => {
  test('persists theme preference after selecting dark mode', async () => {
    const mockInvoke = vi.fn().mockResolvedValue({});
    window.api.invoke = mockInvoke;

    render(<SettingsPanel />);
    await userEvent.click(screen.getByRole('radio', { name: /dark/i }));
    await userEvent.click(screen.getByRole('button', { name: /save/i }));

    expect(mockInvoke).toHaveBeenCalledWith('preferences:set', {
      key: 'theme',
      value: 'dark',
    });
  });
});
```

## E2E Testing (Playwright + Electron)

E2E tests launch the actual Electron app. Reserve for critical user journeys only (opening a file, saving preferences, app startup).

```typescript
// src/tests/e2e/app.spec.ts
import { test, expect, _electron as electron } from '@playwright/test';

test('app starts and shows main window', async () => {
  const app = await electron.launch({
    args: ['.'],  // launch from project root
  });

  const window = await app.firstWindow();
  await expect(window).toHaveTitle(/Forge/);

  await app.close();
});
```

### Playwright Config for Electron
```typescript
// playwright.config.ts
export default defineConfig({
  testDir: './src/tests/e2e',
  timeout: 30_000,
  use: {
    // Electron-specific — no browser context needed
  },
});
```

### E2E Rules
- Maximum 10 E2E tests for the most critical workflows.
- E2E tests run only on CI, not in `npm test` (too slow for local dev).
- Never rely on timing with `page.waitForTimeout()` — use `waitForSelector` or `waitFor`.
- Each E2E test must close the app in a `afterEach` hook.

## IPC Handler Testing (Main Process)

Test IPC handlers in isolation without spinning up Electron:

```typescript
// src/tests/unit/ipc/file.handlers.test.ts
import { registerFileHandlers } from '@/ipc/file.handlers';
import { ipcMain } from 'electron';

vi.mock('electron', () => ({
  ipcMain: {
    handle: vi.fn(),
  },
}));

test('registers file:read handler', () => {
  registerFileHandlers();
  expect(ipcMain.handle).toHaveBeenCalledWith('file:read', expect.any(Function));
});
```

## Test Configuration

### Vitest Setup
```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/tests/setup.ts'],
    globals: true,
  },
});
```

```typescript
// src/tests/setup.ts
import '@testing-library/jest-dom';
import { vi } from 'vitest';

// Mock Electron's window.api for all unit/integration tests
Object.defineProperty(window, 'api', {
  value: { invoke: vi.fn() },
  writable: true,
});
```
