# Architecture Patterns

**Complete definition of architecture, layers, dependencies, and project patterns.**

---

## 1. Architecture Choice

### Architectural Pattern: Feature-Based + Atomic Design

**Feature-Based Architecture** organizes the codebase around product features/domains. Everything a feature needs — components, hooks, services, repository, store, and types — lives together under `features/{feature-name}/`.

**Atomic Design** (Brad Frost) organizes shared UI components in hierarchical levels of complexity, completely decoupled from business logic.

> **Critical context:** Forge is an **Electron desktop app**, not a web app or Next.js project. There are no Server Components, no Server Actions, no App Router, no SSR. The app is a React SPA running in Electron's renderer process, communicating with the main process (Node.js) via IPC.

---

## 2. Process Separation (Electron)

Electron runs two separate processes that communicate via IPC. This boundary is ABSOLUTE.

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN PROCESS (Node.js)                   │
│                                                             │
│  ├── main.ts          # BrowserWindow, app lifecycle        │
│  ├── preload.ts       # contextBridge — exposes IPC API     │
│  ├── ipc-handlers/    # Handlers per domain                 │
│  ├── db/              # SQLite (better-sqlite3 + Drizzle)   │
│  ├── ai/              # Vercel AI SDK + prompt templates    │
│  ├── offline-queue/   # Pending tasks without connection    │
│  └── auto-updater.ts                                        │
└─────────────────────────────────────────────────────────────┘
                              │
                    IPC (contextBridge)
                              │
┌─────────────────────────────────────────────────────────────┐
│                   RENDERER PROCESS (React SPA)              │
│                                                             │
│  ├── features/        # Feature-based business logic        │
│  ├── ui/              # Shared UI — Atomic Design           │
│  ├── store/           # Global Zustand stores               │
│  ├── types/           # Shared TypeScript types             │
│  ├── lib/             # ipc-client, formatters, utils       │
│  └── app/             # Router, layouts, providers          │
└─────────────────────────────────────────────────────────────┘
```

### IPC API exposed via contextBridge

```typescript
// preload.ts — the ONLY bridge between processes
contextBridge.exposeInMainWorld('forge', {
  training: {
    getSession: (params) => ipcRenderer.invoke('training:getSession', params),
    submitAnswer: (params) => ipcRenderer.invoke('training:submitAnswer', params),
  },
  library: {
    createTopic: (params) => ipcRenderer.invoke('library:createTopic', params),
    getTopics: (params) => ipcRenderer.invoke('library:getTopics', params),
  },
  // ...
})

// lib/ipc-client.ts — typed client used by repositories
export const forgeApi = window.forge
```

---

## 3. Feature-Based Architecture (Renderer)

Each feature encapsulates everything it needs: components, hooks, services, repository, store, and types.

```
features/
├── training/
│   ├── components/          # UI components specific to this feature
│   ├── hooks/               # useSession, useExercise, useSRS
│   ├── services/            # Business logic (SRS algorithm, session builder)
│   ├── repository/          # Data access via IPC calls
│   ├── store/               # Zustand store for this feature
│   ├── types/               # Domain types of training
│   └── utils/               # Pure helpers (interval calculator, difficulty scorer)
├── library/
│   ├── components/
│   ├── hooks/               # useTopics, useCollections, useVocab
│   ├── services/            # Topic enrichment, exercise bank builder
│   ├── repository/
│   ├── store/
│   └── types/
├── progress/
│   ├── components/
│   ├── hooks/               # useProgress, useWeakPoints, useMonthlyWrap
│   ├── services/
│   ├── repository/
│   └── types/
└── settings/
    ├── components/
    ├── hooks/
    ├── repository/
    └── types/
```

### Sub-layer responsibilities within a feature

| Sub-layer | Responsibility |
|-----------|----------------|
| `components/` | Feature-specific UI components. Can import from `ui/` but not from other features. |
| `hooks/` | Orchestrate repository + store + side effects. The entry point consumed by components. |
| `services/` | Pure business logic (algorithms, calculations, transformations). No UI, no IPC. |
| `repository/` | Abstracts IPC calls. Single point of contact with `forgeApi`. |
| `store/` | Zustand store slice for this feature's state. |
| `types/` | TypeScript interfaces for domain entities of this feature. |
| `utils/` | Pure helper functions specific to this feature. |

---

## 4. Atomic Design — Shared UI

Components in `ui/` have **zero knowledge of features**. They are purely presentational.

```
ui/
├── atoms/
│   ├── Button/
│   ├── Badge/
│   ├── Input/
│   ├── Textarea/
│   ├── ProgressBar/
│   ├── Timer/
│   ├── DifficultyPill/      # easy / good / hard / blocked
│   └── IntervalTag/         # "in 3 days", "in 30 days"
│
├── molecules/               # Named after the domain entity they represent
│   ├── ConceptCard/         # → Concept
│   ├── TopicRow/            # → Topic
│   ├── FlashCard/           # → SpacedRepetitionCard
│   ├── ExerciseOption/      # → Exercise (multiple choice option)
│   ├── WeakPointItem/       # → WeakPoint
│   ├── SessionSummaryCard/  # → SessionResult
│   ├── VocabEntryRow/       # → VocabEntry
│   └── CollectionChip/      # → Collection
│
├── organisms/
│   ├── ExercisePlayer/      # Orchestrates all exercise types
│   ├── TopicConfirmationPanel/
│   ├── LibraryGrid/
│   ├── ProgressDashboard/
│   ├── WeakPointsPanel/
│   ├── SessionRecap/
│   └── CommandPalette/      # Cmd+K global
│
└── pages/
    ├── HomePage/
    ├── TrainingPage/
    ├── SessionPage/
    ├── LibraryPage/
    ├── ProgressPage/
    ├── SettingsPage/
    └── OnboardingPage/
```

### Molecule naming convention

Molecules are named after the domain entity they represent. This creates direct traceability between domain and UI:

```typescript
// ui/molecules/FlashCard/FlashCard.tsx
interface FlashCardProps {
  card: SpacedRepetitionCard   // ← domain entity from types/shared
  onRate: (rating: CardRating) => void
}
```

---

## 5. Dependency Rules

### Import matrix

```
✅ features/training → ui/molecules/FlashCard     (feature uses shared UI)
✅ features/training → store/global               (feature reads global store)
✅ features/training → types/shared               (shared types)
✅ features/training → lib/ipc-client             (via repository only)
❌ features/training → features/library           (features NEVER import each other)
❌ ui/atoms/Button → features/training            (UI never knows about features)
❌ features/training/repository → db/             (renderer never accesses DB directly)
❌ features/training → ai/                        (renderer never accesses AI directly)
```

### Cross-feature communication

Features communicate exclusively via:
1. **Global Zustand store** (`store/global`) — shared state readable by all features.
2. **Custom events** — for decoupled notifications (e.g., `training:session-ended`).

```typescript
// ✅ CORRECT: communicate via global store
// store/global/session.store.ts
export const useGlobalSessionStore = create<GlobalSessionStore>()(...)

// feature/progress reads from global store, not from training feature
import { useGlobalSessionStore } from '@/store/global/session.store'
```

---

## 6. Patterns

### 6.1 Repository Pattern (IPC abstraction)

Each feature has its own repository that abstracts IPC calls. The renderer **never** calls `forgeApi` directly from hooks or components — only through repositories.

```typescript
// features/library/repository/topic.repository.ts
import { forgeApi } from '@/lib/ipc-client'
import type { Topic, TopicFilters, CreateTopicInput } from '../types'

export const topicRepository = {
  getAll: (filters?: TopicFilters): Promise<Topic[]> =>
    forgeApi.library.getTopics(filters),

  create: (data: CreateTopicInput): Promise<Topic> =>
    forgeApi.library.createTopic(data),

  update: (id: string, data: UpdateTopicInput): Promise<Topic> =>
    forgeApi.library.updateTopic({ id, data }),

  archive: (id: string): Promise<void> =>
    forgeApi.library.archiveTopic(id),

  delete: (id: string): Promise<void> =>
    forgeApi.library.deleteTopic(id),
}
```

### 6.2 Services Pattern (Business Logic)

Services contain pure business logic that doesn't depend on UI, IPC, or stores. They are plain TypeScript modules — not classes unless truly necessary.

```typescript
// features/training/services/srs.service.ts
import type { SRSCard, CardRating } from '../types'

interface SRSUpdate {
  interval: number
  easeFactor: number
  repetitions: number
}

export function calculateNextInterval(
  current: SRSCard,
  rating: CardRating,
  responseTimeMs: number,
  speedPenaltyEnabled: boolean
): SRSUpdate {
  const speedFactor = speedPenaltyEnabled
    ? Math.max(0.7, 1 - (responseTimeMs / 10000) * 0.3)
    : 1

  switch (rating) {
    case 'blocked':
      return { interval: 1, easeFactor: Math.max(1.3, current.easeFactor - 0.2), repetitions: 0 }
    case 'hard':
      return { interval: Math.max(1, current.interval * 0.6 * speedFactor), easeFactor: Math.max(1.3, current.easeFactor - 0.15), repetitions: current.repetitions }
    case 'good': {
      const newInterval = current.repetitions === 0 ? 1
        : current.repetitions === 1 ? 4
        : Math.round(current.interval * current.easeFactor * speedFactor)
      return { interval: newInterval, easeFactor: current.easeFactor, repetitions: current.repetitions + 1 }
    }
    case 'easy':
      return { interval: Math.round(current.interval * current.easeFactor * 1.3 * speedFactor), easeFactor: Math.min(3.0, current.easeFactor + 0.1), repetitions: current.repetitions + 1 }
  }
}
```

### 6.3 Hooks Pattern (Orchestration)

Hooks orchestrate repository + store + side effects. They are the entry point that feature components consume. Never put business logic directly in hooks — delegate to services.

```typescript
// features/training/hooks/useSession.ts
import { useSessionStore } from '../store/session.store'
import { trainingRepository } from '../repository/training.repository'
import { buildSession } from '../services/session-builder.service'

export function useSession() {
  const store = useSessionStore()

  const startSession = async (mode: SessionMode) => {
    const concepts = await trainingRepository.getDueConcepts()
    const session = buildSession(concepts, mode)   // ← business logic in service
    store.setCurrentSession(session)
  }

  const submitAnswer = async (answer: string) => {
    // orchestrate: repository call + store update
    const result = await trainingRepository.submitAnswer({
      exerciseId: store.currentExercise!.id,
      answer
    })
    store.addResult(result)
    store.nextExercise()
  }

  return {
    session: store.currentSession,
    exercise: store.currentExercise,
    startSession,
    submitAnswer,
    endSession: trainingRepository.endSession,
  }
}
```

### 6.4 Zustand Store Pattern

One store per feature (feature state) + one global store (shared state: profile, active session, connection status).

```typescript
// features/training/store/session.store.ts
import { create } from 'zustand'
import type { Session, Exercise, SessionResult } from '../types'

interface SessionStore {
  currentSession: Session | null
  currentExercise: Exercise | null
  exerciseHistory: SessionResult[]
  // Actions
  setCurrentSession: (session: Session | null) => void
  setCurrentExercise: (exercise: Exercise | null) => void
  addResult: (result: SessionResult) => void
  nextExercise: () => void
  reset: () => void
}

export const useSessionStore = create<SessionStore>()((set, get) => ({
  currentSession: null,
  currentExercise: null,
  exerciseHistory: [],

  setCurrentSession: (session) => set({ currentSession: session }),
  setCurrentExercise: (exercise) => set({ currentExercise: exercise }),
  addResult: (result) => set(state => ({
    exerciseHistory: [...state.exerciseHistory, result]
  })),
  nextExercise: () => {
    // logic to advance to next exercise
  },
  reset: () => set({ currentSession: null, currentExercise: null, exerciseHistory: [] }),
}))
```

### 6.5 IPC Handler Pattern (Main Process)

IPC handlers live in the main process and are the ONLY place that accesses SQLite and the AI SDK.

```typescript
// ipc-handlers/training.handlers.ts
import { ipcMain } from 'electron'
import { db } from '../db/client'
import { aiClient } from '../ai/client'

export function registerTrainingHandlers() {
  ipcMain.handle('training:getSession', async (_, params) => {
    // Direct DB access — allowed only in main process
    const concepts = db.select()
      .from(schema.srsCards)
      .where(lte(schema.srsCards.dueDate, Date.now()))
      .all()
    return concepts
  })

  ipcMain.handle('training:submitAnswer', async (_, params) => {
    // Update SRS state in DB + return updated card
    // ...
  })
}
```

---

## 7. State Management Strategy

Since Forge has no external server (everything is local SQLite), there is no React Query. Zustand handles all state.

| State Type | Tool | When to Use | Example |
|---|---|---|---|
| **Persisted data** | Repository → Zustand | Data from SQLite via IPC | Topics list, SRS cards, sessions |
| **Feature UI** | Zustand (feature store) | State scoped to a feature | Active session, current exercise, filters |
| **Global UI** | Zustand (global store) | State shared across features | Profile, connection status, active session flag |
| **Local component** | `useState` | Component-only ephemeral state | Dropdown open, input value |
| **Complex forms** | React Hook Form | Multi-field forms with validation | Onboarding, topic metadata edit |

### ❌ WRONG: Fetching data on every render

```tsx
// DON'T — no cache, no loading state management
function LibraryPage() {
  const [topics, setTopics] = useState([])
  useEffect(() => {
    forgeApi.library.getTopics().then(setTopics)  // ❌ direct API call from component
  }, [])
}
```

### ✅ CORRECT: Repository → Store → Hook → Component

```tsx
// features/library/hooks/useTopics.ts
export function useTopics(filters?: TopicFilters) {
  const { topics, setTopics, isLoading, setLoading } = useLibraryStore()

  useEffect(() => {
    setLoading(true)
    topicRepository.getAll(filters)
      .then(setTopics)
      .finally(() => setLoading(false))
  }, [filters])

  return { topics, isLoading }
}

// In component — clean, no IPC calls visible
function LibraryPage() {
  const { topics, isLoading } = useTopics()
  // ...
}
```

---

## 8. Domain Entities

The core domain entities guide both DB schema and UI component naming:

| Entity | Molecule | Organism | Page |
|---|---|---|---|
| `Concept` | `ConceptCard` | — | — |
| `Topic` | `TopicRow` | `LibraryGrid` | `LibraryPage` |
| `SpacedRepetitionCard` | `FlashCard` | `ExercisePlayer` | `SessionPage` |
| `Exercise` | `ExerciseOption` | `ExercisePlayer` | `SessionPage` |
| `WeakPoint` | `WeakPointItem` | `WeakPointsPanel` | `ProgressPage` |
| `SessionResult` | `SessionSummaryCard` | `SessionRecap` | `TrainingPage` |
| `VocabEntry` | `VocabEntryRow` | — | `LibraryPage` |
| `Collection` | `CollectionChip` | `LibraryGrid` | `LibraryPage` |

---

## 9. Naming Conventions

```typescript
// ✅ Boolean states: is/has/should
const isLoading = true
const hasError = false
const shouldRedirect = true

// ✅ Event handlers: handle
const handleSubmit = () => {}
const handleClick = () => {}
const handleRatingChange = (rating: CardRating) => {}

// ✅ Directories: kebab-case
// session-recap/, exercise-player/, topic-row/

// ✅ Hooks: use prefix
// useSession, useTopics, useWeakPoints

// ✅ Stores: use prefix + Store suffix
// useSessionStore, useLibraryStore, useGlobalStore

// ✅ Repositories: camelCase + Repository suffix
// topicRepository, trainingRepository

// ✅ Services: camelCase + Service suffix, or just camelCase function
// srs.service.ts → calculateNextInterval, buildSession

// ❌ NEVER
const loading = true              // Missing 'is' prefix
const submit = () => {}           // Missing 'handle' prefix
const AuthWizard = '/'            // Directory must be kebab-case
export default function Button()  // No default exports (except React Router pages)
```

---

## 10. Summary of Architectural Principles

1. **Process isolation**: DB and AI live exclusively in main process. Renderer accesses them ONLY via IPC.
2. **Feature encapsulation**: Everything a feature needs lives in `features/{feature}/`. Features never import each other.
3. **UI/logic separation**: `ui/` components are pure presentation — zero knowledge of features, IPC, or business logic.
4. **Repository as IPC abstraction**: The repository layer is the single point of contact with `forgeApi`. No direct `window.forge` calls outside repositories.
5. **Services for algorithms**: Complex business logic (SRS algorithm, session building) lives in services — pure TypeScript, no UI, no IPC.
6. **Hooks as orchestrators**: Hooks wire repository + store + services. Components only call hooks.
7. **Zustand for all state**: No React Query. Feature stores for local state, global store for cross-feature state.
8. **Named exports only**: No `export default` (except React Router page components).
9. **Domain-driven naming**: Molecules are named after the domain entity they represent.
