# Critical Constraints

**Non-negotiable rules that MUST be followed in all code.**

> **Context:** Forge is an **Electron desktop app** — not a Next.js/web app. Rules specific to RSC, Server Actions, or App Router do NOT apply here.

---

## 1. Electron process boundary — ABSOLUTE

❌ **NEVER**: Access SQLite or the AI SDK from the renderer process  
✅ **ALWAYS**: All DB and AI access happens exclusively in the main process, exposed via IPC

**The boundary is absolute. No exceptions.**

```typescript
// ✅ CORRECT — main process accesses DB
// ipc-handlers/library.handlers.ts
ipcMain.handle('library:createTopic', async (_, params) => {
  const topic = db.insert(schema.topics).values(params).returning().get()
  return topic
})

// ✅ CORRECT — renderer accesses DB via repository → IPC
// features/library/repository/topic.repository.ts
export const topicRepository = {
  create: (data: CreateTopicInput) => forgeApi.library.createTopic(data),
}

// ❌ WRONG — renderer accessing DB directly
import { db } from '../../../db/client'  // ❌ NEVER in renderer
import { aiClient } from '../../../ai/client'  // ❌ NEVER in renderer
```

---

## 2. Repository as the only IPC entry point

❌ **NEVER**: Call `window.forge` / `forgeApi` directly from hooks, components, or services  
✅ **ALWAYS**: All IPC calls go through the feature's repository

```typescript
// ❌ WRONG — IPC call from a hook
export function useTopics() {
  useEffect(() => {
    window.forge.library.getTopics().then(setTopics)  // ❌
  }, [])
}

// ✅ CORRECT — IPC call through repository
// features/library/repository/topic.repository.ts
export const topicRepository = {
  getAll: (filters?: TopicFilters) => forgeApi.library.getTopics(filters),
}

// features/library/hooks/useTopics.ts
export function useTopics() {
  useEffect(() => {
    topicRepository.getAll().then(setTopics)  // ✅
  }, [])
}
```

---

## 3. Features NEVER import from other features

❌ **NEVER**: Import code from a sibling feature  
✅ **ALWAYS**: Communicate cross-feature via global Zustand store or custom events

```typescript
// ❌ WRONG
// features/progress/hooks/useProgress.ts
import { useSessionStore } from '@/features/training/store/session.store'  // ❌

// ✅ CORRECT — via global store
// store/global/session.store.ts (shared)
export const useGlobalSessionStore = create<GlobalSessionStore>()(...)

// features/progress/hooks/useProgress.ts
import { useGlobalSessionStore } from '@/store/global/session.store'  // ✅
```

---

## 4. UI components NEVER import from features

❌ **NEVER**: `ui/atoms`, `ui/molecules`, or `ui/organisms` import from `features/`  
✅ **ALWAYS**: UI receives everything as props. Features import from UI, not the other way.

```typescript
// ❌ WRONG
// ui/organisms/ExercisePlayer/ExercisePlayer.tsx
import { useSession } from '@/features/training/hooks/useSession'  // ❌

// ✅ CORRECT — pure props, zero feature knowledge
interface ExercisePlayerProps {
  exercise: Exercise
  onAnswer: (answer: string) => void
  onRating: (rating: CardRating) => void
}
export function ExercisePlayer({ exercise, onAnswer, onRating }: ExercisePlayerProps) {
  // Pure UI only
}

// features/training/components/SessionView.tsx — wires hook to UI
export function SessionView() {
  const { exercise, submitAnswer } = useSession()  // ✅ feature hook
  return <ExercisePlayer exercise={exercise} onAnswer={submitAnswer} />  // ✅ passes data as props
}
```

---

## 5. API key stored in OS keychain only

❌ **NEVER**: Store the API key in SQLite, localStorage, or any unencrypted storage  
✅ **ALWAYS**: Use `electron-store` with encryption or the OS keychain

```typescript
// ✅ CORRECT — encrypted via electron-store or OS keychain
// main process only
import Store from 'electron-store'
const store = new Store({ encryptionKey: 'forge-secure-key' })

store.set('ai.apiKey', apiKey)         // ✅ encrypted
const apiKey = store.get('ai.apiKey')  // ✅ only in main process
```

---

## 6. Named exports only (no default exports)

❌ **NEVER**: Use `export default` for non-page components  
✅ **ALWAYS**: Named exports for all modules

```typescript
// ❌ WRONG
export default function FlashCard() {}

// ✅ CORRECT
export function FlashCard() {}

// ✅ Exception: React Router page components (required by the framework)
// app/pages/TrainingPage.tsx
export default function TrainingPage() {}
```

---

## 7. Naming conventions — mandatory

```typescript
// ✅ Boolean states: is/has/should prefix
const isLoading = true
const hasError = false
const isMastered = card.status === 'mastered'

// ✅ Event handlers: handle prefix
const handleSubmit = () => {}
const handleRatingChange = (rating: CardRating) => {}

// ✅ Directories: kebab-case
// exercise-player/, session-recap/, topic-row/

// ✅ Hooks: use prefix
// useSession, useTopics, useSRS

// ✅ Stores: use prefix + Store suffix
// useSessionStore, useLibraryStore

// ✅ Repositories: camelCase + Repository suffix
// topicRepository, trainingRepository, progressRepository

// ❌ NEVER
const loading = true    // Missing 'is' prefix
const submit = () => {} // Missing 'handle' prefix
```

---

## 8. State management — right tool for the right job

| State Type | Tool | When to Use |
|---|---|---|
| **Persisted data** | Repository → Zustand | Data fetched from SQLite via IPC |
| **Feature state** | Zustand (feature store) | State scoped to one feature |
| **Global state** | Zustand (global store) | Shared across features (profile, connection) |
| **Local component** | `useState` | Ephemeral, single-component state |
| **Complex forms** | React Hook Form | Multi-field forms with Zod validation |

### ❌ WRONG: Direct IPC call from component

```tsx
function LibraryPage() {
  const [topics, setTopics] = useState([])
  useEffect(() => {
    window.forge.library.getTopics().then(setTopics)  // ❌ no repository
  }, [])
}
```

### ✅ CORRECT: Repository → Store → Hook → Component

```tsx
// hook orchestrates repository + store
export function useTopics() {
  const { topics, setTopics } = useLibraryStore()
  useEffect(() => {
    topicRepository.getAll().then(setTopics)  // ✅ via repository
  }, [])
  return { topics }
}

// component is clean
function LibraryPage() {
  const { topics } = useTopics()  // ✅
}
```

---

## 9. Business logic in services, not hooks or components

❌ **NEVER**: Place algorithms or complex calculations directly in hooks or components  
✅ **ALWAYS**: Extract business logic to `features/{feature}/services/`

```typescript
// ❌ WRONG — SRS algorithm in a hook
export function useSession() {
  const submitAnswer = async (rating: CardRating) => {
    // ❌ business logic directly in hook
    const newInterval = rating === 'easy'
      ? card.interval * card.easeFactor * 1.3
      : rating === 'hard'
        ? card.interval * 0.6
        : card.interval  // oversimplified, wrong
    await trainingRepository.updateCard(card.id, { interval: newInterval })
  }
}

// ✅ CORRECT — algorithm in service, hook just orchestrates
// features/training/services/srs.service.ts
export function calculateNextInterval(card: SRSCard, rating: CardRating): SRSUpdate { ... }

// features/training/hooks/useSession.ts
export function useSession() {
  const submitAnswer = async (rating: CardRating) => {
    const update = calculateNextInterval(store.currentCard!, rating, responseTime, settings.speedPenalty)  // ✅
    await trainingRepository.updateCard(card.id, update)
  }
}
```

---

## 10. Forms: React Hook Form for complex, useState for simple

❌ **NEVER**: Manage complex form state manually with `useState`  
✅ **ALWAYS**: React Hook Form + Zod for forms with validation

```typescript
// ✅ Complex form — React Hook Form
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { onboardingSchema } from '../schema'

export function OnboardingForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm({
    resolver: zodResolver(onboardingSchema)
  })
  // ...
}

// ✅ Simple local state — useState
function SearchBar() {
  const [query, setQuery] = useState('')
  return <input value={query} onChange={e => setQuery(e.target.value)} />
}
```

---

## 11. Styles: Tailwind + @apply for repeated patterns

❌ **NEVER**: Long repeated inline class strings or arbitrary inline styles  
✅ **ALWAYS**: Extract repeated patterns with `@apply` in CSS files, using BEM for class names

```css
/* ui/atoms/Button/button.css */
.btn-primary {
  @apply rounded-md bg-blue-600 px-4 py-2 text-white font-medium hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:opacity-50;
}

.btn-ghost {
  @apply rounded-md px-4 py-2 text-gray-600 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-gray-300;
}
```

---

## 12. SRS Domain Business Rules — non-negotiable

These rules are defined in the PRD and MUST be enforced at the service/handler level:

```
❌ NEVER violate these rules in any implementation:

1. Same exercise type NEVER appears twice in a row for the same concept in the same session.
2. Session hard cap is 45 minutes. Excess concepts are redistributed, never discarded.
3. A 'mastered' concept (interval >= 90d, repetitions >= 5) NEVER disappears — it enters
   maintenance mode (review every 90 days) and appears as warm-up at session start.
4. easeFactor NEVER drops below 1.3.
5. A 'blocked' rating always resets repetitions to 0 and interval to 1 day.
6. The user's dynamicLevel NEVER drops abruptly — it only decreases with sustained evidence
   (>3 consecutive sessions with <50% accuracy).
7. The offline queue processes tasks in FIFO order when connection is restored.
8. Deleting a topic is irreversible — must always require explicit user confirmation.
9. Archiving a topic preserves 100% of its SessionResult history.
10. Exercise difficulty increases progressively across sessions for the same topic.
```

---

## 13. Offline Queue — AI operations

❌ **NEVER**: Block the UI waiting for AI when there's no connection  
✅ **ALWAYS**: Enqueue AI-dependent operations and process them when connection is restored

```typescript
// ✅ CORRECT — enqueue when offline, process when online
// In the main process IPC handler
ipcMain.handle('library:createTopic', async (_, params) => {
  if (!isOnline()) {
    offlineQueue.enqueue({ action: 'create_topic', payload: params })
    return { queued: true }  // renderer shows "queued" state
  }
  // process immediately
  return await processCreateTopic(params)
})
```

---

## Verification Checklist for Agents

Before proceeding with any task, verify:

- [ ] I have read this entire document
- [ ] I understand all critical rules
- [ ] I will follow these rules in all code I plan or review
- [ ] I will flag violations of these rules if I find them

**Per-change questions:**

- [ ] DB/AI access? → Must be in main process, exposed via IPC handler
- [ ] Data access in renderer? → Must go through feature repository → `forgeApi`
- [ ] Cross-feature communication? → Only via global store or custom events
- [ ] UI component importing feature logic? → FORBIDDEN — pass as props
- [ ] API key handling? → Only in main process, encrypted storage
- [ ] Exports? → Named exports only (no `export default` except router pages)
- [ ] Boolean names? → `is/has/should` prefix
- [ ] Event handlers? → `handle` prefix
- [ ] Directories? → kebab-case
- [ ] Business logic in hook/component? → Extract to `services/`
- [ ] Complex form? → React Hook Form + zodResolver
- [ ] Repeated CSS? → `@apply` in CSS file, BEM naming
- [ ] SRS rule affected? → Verify against the 10 business rules in constraint #12
- [ ] AI operation? → Must support offline queue
- [ ] Deleting data? → Requires explicit confirmation; topic deletion is irreversible
