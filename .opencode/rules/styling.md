---
paths: src/**/*.{ts,tsx,css}
---

# Styling — Tailwind CSS + shadcn/ui

## Core Approach

Styling is based on **Tailwind CSS v4** with **shadcn/ui** components. The goal is visual consistency, minimal custom CSS, and efficient class management.

## Tailwind Setup

Global styles live in `src/styles/globals.css`. This is the single entry point for Tailwind and all CSS variables.

```css
/* src/styles/globals.css */
@import "tailwindcss";

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 47.4% 11.2%;
    --radius: 0.5rem;
    /* shadcn/ui CSS variables */
  }

  .dark {
    --background: 224 71% 4%;
    --foreground: 213 31% 91%;
  }
}
```

`tailwind.config.ts` must scope `content` to the renderer path only:

```typescript
export default {
  content: ['./src/**/*.{tsx,ts}', './index.html'],
  darkMode: 'class',
}
```

## shadcn/ui Components

- Components are located in `src/components/ui/` — **never modify them manually**.
- Add components via the shadcn CLI: `npx shadcn@latest add <component>`.
- Import them directly from their file: `import { Button } from '@/components/ui/button'`.
- Do not re-export shadcn components from other files.

## Class Management

### Utility Function for Variants
For components with style variations based on props, use a class builder utility (CVA or `cn`):

```typescript
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/utils/cn.util';

const alertVariants = cva(
  'relative rounded-lg border px-4 py-3 text-sm',
  {
    variants: {
      variant: {
        default: 'bg-background text-foreground',
        destructive: 'border-destructive/50 text-destructive',
      },
    },
    defaultVariants: {
      variant: 'default',
    },
  }
);
```

### Avoid Long Class Strings
When a component accumulates more than 6-8 Tailwind classes, extract the style to a `@apply` rule in a dedicated CSS file under `src/styles/components/`.

```css
/* src/styles/components/title-bar.css */
.title-bar {
  @apply flex h-8 items-center justify-between bg-background/80 backdrop-blur-sm select-none;
}
```

## Desktop-Specific Styling

### Drag Regions (Custom Title Bar)
When building a frameless window with a custom title bar, use the `-webkit-app-region` CSS property:

```css
.title-bar {
  -webkit-app-region: drag;    /* Makes the area draggable */
}

.title-bar-controls {
  -webkit-app-region: no-drag; /* Buttons must NOT be draggable */
}
```

These cannot be expressed with Tailwind utilities — use inline styles or a CSS file.

### Dark Mode
Use Electron's `nativeTheme` to sync with the OS theme. Apply dark mode via the `.dark` class on `<html>`:

```typescript
// In preload.ts — expose theme API
contextBridge.exposeInMainWorld('theme', {
  isDark: () => nativeTheme.shouldUseDarkColors,
  onChange: (callback: (isDark: boolean) => void) => {
    nativeTheme.on('updated', () => callback(nativeTheme.shouldUseDarkColors));
  },
});
```

```typescript
// In renderer — apply class to document
window.theme.onChange((isDark) => {
  document.documentElement.classList.toggle('dark', isDark);
});
```

### Scrollbars
Style custom scrollbars for a native feel on all platforms:

```css
/* src/styles/globals.css */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { @apply rounded-full bg-muted-foreground/30; }
::-webkit-scrollbar-thumb:hover { @apply bg-muted-foreground/60; }
```

### User Select
Prevent text selection on UI chrome (title bar, sidebars, toolbars):

```typescript
// Apply to non-interactive UI chrome
<div className="select-none">...</div>
```

## Responsive Design
Desktop apps do NOT use mobile breakpoints. Avoid `sm:`, `md:` breakpoints. Use `lg:` and `xl:` if needed for panel layouts. Design for a minimum window size of 800×600px.

## Best Practices
1. Use shadcn/ui components as the base — customize via CSS variables, not by modifying component files.
2. Use `cn()` utility for conditional class merging — never string concatenation.
3. Keep `globals.css` lean — only Tailwind base and CSS variables.
4. Use `@apply` in separate CSS files only for repeated patterns (3+ instances).
5. All color values must use the CSS variable system (`text-foreground`, `bg-background`) — never hardcode colors.
