---
paths: src/renderer/**/*.{ts,tsx}
---

# Accessibility — Keyboard-First Desktop App

Forge is explicitly keyboard-first (PRD §5.9). Every interaction must be completable without a mouse.

## Keyboard Contracts (from PRD — non-negotiable)

| Screen / Component | Key | Action |
|---|---|---|
| Session — Flashcard | `Space` | Flip card |
| Session — Flashcard | `1` | Rate Easy |
| Session — Flashcard | `2` | Rate Good |
| Session — Flashcard | `3` | Rate Hard |
| Session — Flashcard | `4` | Rate Blocked |
| Session — Multiple Choice | `1` `2` `3` `4` | Select option |
| Session — Any exercise | `Enter` | Confirm / submit answer |
| Session — Any exercise | `Escape` | Pause session (show overlay) |
| Global | `Cmd+K` / `Ctrl+K` | Open command palette |
| Modal / Overlay | `Escape` | Close |
| Command Palette | `↑` `↓` | Navigate items |
| Command Palette | `Enter` | Execute selected action |

These shortcuts must be implemented with `useEffect` + `keydown` listeners or a dedicated shortcut library. They are features, not nice-to-haves.

## ARIA Roles for Custom Components

```typescript
// ✅ Flashcard — interactive card with flip state
<div
  role="button"
  tabIndex={0}
  aria-label={isFlipped ? `Answer: ${card.back}` : `Question: ${card.front}`}
  aria-pressed={isFlipped}
  onKeyDown={e => e.key === ' ' && handleFlip()}
  onClick={handleFlip}
>

// ✅ Exercise option (multiple choice)
<button
  role="radio"
  aria-checked={selectedIndex === index}
  aria-label={`Option ${index + 1}: ${option}`}
  data-testid={`session-multiple-choice-option-${index + 1}`}
>

// ✅ Progress bar
<div
  role="progressbar"
  aria-valuenow={completedCount}
  aria-valuemin={0}
  aria-valuemax={totalCount}
  aria-label="Session progress"
/>

// ✅ Rating buttons group
<div role="group" aria-label="Rate this card">
  <button aria-label="Easy (1)" data-testid="session-flashcard-easy-button">Easy</button>
  <button aria-label="Good (2)" data-testid="session-flashcard-good-button">Good</button>
  <button aria-label="Hard (3)" data-testid="session-flashcard-hard-button">Hard</button>
  <button aria-label="Blocked (4)" data-testid="session-flashcard-blocked-button">Blocked</button>
</div>

// ✅ Command palette combobox
<input
  role="combobox"
  aria-expanded={isOpen}
  aria-controls="command-palette-listbox"
  aria-autocomplete="list"
  data-testid="command-palette-input"
/>
<ul id="command-palette-listbox" role="listbox" aria-label="Commands">
  <li role="option" aria-selected={index === activeIndex}>...</li>
</ul>
```

## Focus Management

```typescript
// ✅ Modals must trap focus and return it on close
import { FocusTrap } from '@radix-ui/react-focus-trap'  // or equivalent

function DeleteConfirmModal({ onClose }) {
  const closeButtonRef = useRef<HTMLButtonElement>(null)

  // Return focus to trigger on close
  useEffect(() => {
    return () => { triggerRef.current?.focus() }
  }, [])

  return (
    <FocusTrap>
      <dialog role="alertdialog" aria-modal="true" aria-labelledby="modal-title">
        <h2 id="modal-title">Delete Topic</h2>
        {/* First focusable element gets focus on open */}
        <button ref={closeButtonRef} onClick={onClose}>Cancel</button>
        <button>Delete</button>
      </dialog>
    </FocusTrap>
  )
}

// ✅ After completing an exercise, move focus to the next action
useEffect(() => {
  if (exerciseComplete) {
    nextButtonRef.current?.focus()
  }
}, [exerciseComplete])
```

## prefers-reduced-motion

```typescript
// ✅ Respect reduced motion for ALL animations
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

// With Motion (Framer Motion API)
<motion.div
  animate={{ rotateY: isFlipped ? 180 : 0 }}
  transition={prefersReducedMotion ? { duration: 0 } : { duration: 0.4, ease: 'easeInOut' }}
>

// With CSS (Tailwind)
<div className="transition-transform duration-400 motion-reduce:transition-none">
```

## Visual Focus Indicators

```css
/* Never remove focus outlines — customize instead */
/* styles/main.css */
:focus-visible {
  @apply outline outline-2 outline-offset-2 outline-blue-500;
}

/* Remove only for mouse users, keep for keyboard */
:focus:not(:focus-visible) {
  outline: none;
}
```

## Interactive Element Requirements

Every element the user can interact with must be:
- Reachable by `Tab` / `Shift+Tab`
- Activatable by `Enter` or `Space` (for non-native buttons)
- Labeled with visible text, `aria-label`, or `aria-labelledby`
- Have a visible focus indicator (`:focus-visible`)

```typescript
// ❌ WRONG — div click is not keyboard accessible
<div onClick={handleAction}>Click me</div>

// ✅ CORRECT — native button is focusable, keyboard-activatable
<button onClick={handleAction}>Action</button>

// ✅ CORRECT — if a div must be interactive (e.g., card flip)
<div
  role="button"
  tabIndex={0}
  onClick={handleFlip}
  onKeyDown={e => (e.key === 'Enter' || e.key === ' ') && handleFlip()}
>
```

## Rules

- Every shortcut listed in the keyboard contract above is a required feature, not an enhancement.
- No `onClick` on `div` or `span` without `role`, `tabIndex`, and `onKeyDown`.
- Every modal must trap focus and return it on close.
- `prefers-reduced-motion` must be respected in all Motion and CSS transitions.
- Never use `outline: none` without providing an alternative focus indicator.
- All images must have `alt` text. Decorative images: `alt=""`.
