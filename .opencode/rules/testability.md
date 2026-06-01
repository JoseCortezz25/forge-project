---
paths: src/**/*.{ts,tsx}
---

# Testability — data-testid

All interactive elements and key UI containers MUST have a `data-testid` attribute. This is required for the `electron-qa` agent to automate interactions via `agent-browser` without relying on fragile CSS classes, visual position, or text content.

## When to add data-testid

**Always required:**
- Every `<button>`, `<input>`, `<textarea>`, `<select>`, and `<a>` element
- Every form submit/cancel control
- Every modal, dialog, or overlay container
- Every major page section or feature container
- Every item in a list that has per-item actions (topic rows, concept cards, session results)
- Every navigation item (sidebar links, tab triggers, command palette items)

**Not required:**
- Pure decorative elements (`<span>`, `<div>` with no interaction)
- Icons inside buttons (the button itself has the testid, not the icon)
- Layout wrappers with no semantic meaning

## Naming convention

Format: `{feature}-{element}-{variant?}`

```
{feature}   = the feature/domain this element belongs to (library, session, progress, settings, onboarding, home, training)
{element}   = what the element is (button, input, row, card, panel, form, list, item, modal)
{variant}   = optional qualifier when multiple of the same type exist (add, submit, cancel, confirm, close)
```

All parts are kebab-case. No camelCase, no PascalCase.

## Examples

```tsx
// ✅ Buttons
<button data-testid="library-add-topic-button">Add Topic</button>
<button data-testid="library-topic-archive-button">Archive</button>
<button data-testid="library-topic-delete-button">Delete</button>
<button data-testid="library-delete-confirm-button">Confirm Delete</button>
<button data-testid="session-flashcard-easy-button">Easy</button>
<button data-testid="session-flashcard-hard-button">Hard</button>
<button data-testid="session-submit-button">Submit</button>
<button data-testid="session-explain-more-button">Explain More</button>
<button data-testid="settings-export-button">Export JSON</button>
<button data-testid="settings-ai-verify-button">Verify Connection</button>

// ✅ Inputs
<input data-testid="library-search-input" />
<input data-testid="onboarding-name-input" />
<input data-testid="onboarding-ai-key-input" type="password" />
<textarea data-testid="library-new-topic-textarea" />
<input data-testid="vocab-word-input" />

// ✅ Containers / sections
<section data-testid="home-daily-routine-section">...</section>
<section data-testid="home-weak-points-section">...</section>
<div data-testid="library-grid">...</div>
<div data-testid="session-exercise-player">...</div>
<div data-testid="session-recap-panel">...</div>
<div data-testid="progress-weak-points-panel">...</div>
<dialog data-testid="library-delete-confirm-modal">...</dialog>
<div data-testid="command-palette-overlay">...</div>

// ✅ List items — include the item ID for uniqueness
<div data-testid={`library-topic-row-${topic.id}`}>...</div>
<div data-testid={`progress-session-row-${session.id}`}>...</div>
<div data-testid={`progress-weak-point-item-${concept.id}`}>...</div>

// ✅ Navigation
<a data-testid="nav-home-link">Home</a>
<a data-testid="nav-library-link">Library</a>
<a data-testid="nav-training-link">Train</a>
<a data-testid="nav-progress-link">Progress</a>
<a data-testid="nav-settings-link">Settings</a>

// ✅ Selectors / radios
<select data-testid="onboarding-level-select">...</select>
<select data-testid="settings-ai-provider-select">...</select>
<select data-testid="library-category-filter">...</select>
```

## What NOT to do

```tsx
// ❌ Generic names that don't identify feature or purpose
<button data-testid="button">Submit</button>
<div data-testid="container">...</div>

// ❌ camelCase or PascalCase
<button data-testid="libraryAddTopic">...</button>
<button data-testid="LibraryAddTopic">...</button>

// ❌ Missing testid on interactive elements
<button onClick={handleDelete}>Delete</button>  // ❌ no testid
<input value={query} onChange={...} />          // ❌ no testid

// ❌ Icon inside button getting the testid instead of the button
<button>
  <TrashIcon data-testid="delete-icon" />  {/* ❌ put it on the button */}
</button>
```

## For dynamic lists — always include the entity ID

When a list renders multiple items of the same type, append the entity's `id` to guarantee uniqueness:

```tsx
// ✅ Correct — unique per item
{topics.map(topic => (
  <div key={topic.id} data-testid={`library-topic-row-${topic.id}`}>
    <span>{topic.name}</span>
    <button data-testid={`library-topic-train-button-${topic.id}`}>Train</button>
    <button data-testid={`library-topic-delete-button-${topic.id}`}>Delete</button>
  </div>
))}
```

## Exercise player — testid per exercise type

The `ExercisePlayer` renders different exercise types. Each type needs its own testids:

```tsx
// Flashcard
<div data-testid="session-flashcard-card">
  <button data-testid="session-flashcard-flip-button">Flip</button>
  <button data-testid="session-flashcard-easy-button">Easy</button>
  <button data-testid="session-flashcard-good-button">Good</button>
  <button data-testid="session-flashcard-hard-button">Hard</button>
  <button data-testid="session-flashcard-blocked-button">Blocked</button>
</div>

// Multiple choice
<div data-testid="session-multiple-choice-container">
  {options.map((opt, i) => (
    <button key={i} data-testid={`session-multiple-choice-option-${i + 1}`}>{opt}</button>
  ))}
</div>

// Fill in the blank
<div data-testid="session-fill-blank-container">
  <input data-testid="session-fill-blank-input" />
  <button data-testid="session-fill-blank-submit-button">Submit</button>
</div>

// Writing open
<div data-testid="session-writing-container">
  <textarea data-testid="session-writing-answer-textarea" />
  <button data-testid="session-writing-submit-button">Submit</button>
</div>
```
