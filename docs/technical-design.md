# TECHNICAL_DESIGN — Forge

> Decisiones de arquitectura, estructura de carpetas, contratos entre capas y patrones de implementación.

---

## 1. Stack técnico

| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| Runtime | Electron | Desktop local-first, acceso a filesystem y SQLite nativo |
| UI | React 19 + TypeScript | Ecosistema conocido, concurrent features |
| Estilos | Tailwind CSS | Utilidades rápidas, consistencia con design tokens |
| Animaciones | Motion | Animaciones declarativas en React |
| Estado global | Zustand | Ligero, sin boilerplate, store por feature |
| Base de datos | SQLite (better-sqlite3) | Embebida, relacional, lista para migrar a nube |
| ORM/Query | Drizzle ORM | Type-safe, ligero, migrations incluidas |
| IA | Vercel AI SDK | Abstracción multi-proveedor (Claude, OpenAI, Gemini) |
| Routing | React Router v7 | SPA routing en renderer |
| Testing | Vitest + Testing Library | Unit + integration |

---

## 2. Arquitectura Electron

```
main process (Node.js)
├── main.ts                  # Entry point, crea BrowserWindow
├── preload.ts               # contextBridge — expone IPC al renderer
├── ipc-handlers/            # Handlers por dominio
│   ├── training.handlers.ts
│   ├── library.handlers.ts
│   ├── progress.handlers.ts
│   └── settings.handlers.ts
├── db/                      # SQLite — solo accesible desde main
│   ├── client.ts            # Instancia better-sqlite3
│   ├── schema.ts            # Drizzle schema
│   └── migrations/
├── ai/                      # Vercel AI SDK — solo desde main
│   ├── client.ts            # Instancia con API key del usuario
│   └── prompts/             # Templates de prompts por tipo de ejercicio
├── offline-queue/           # Cola de tareas pendientes sin conexión
│   └── queue.ts
└── auto-updater.ts          # electron-updater
```

```
renderer process (React app)
├── features/                # Lógica de dominio
├── ui/                      # Componentes Atomic Design
├── store/                   # Zustand stores globales
├── types/                   # Tipos TypeScript compartidos
├── lib/                     # Utilidades (ipc-client, formatters, etc.)
└── app/                     # Router, layouts, providers
```

### Comunicación main ↔ renderer

Todo acceso a SQLite y a la IA pasa por IPC. El renderer **nunca** accede directamente a la DB ni a la IA.

```typescript
// preload.ts — expone la API al renderer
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
```

```typescript
// lib/ipc-client.ts — cliente tipado en renderer
export const forgeApi = window.forge
```

---

## 3. Arquitectura Feature-Based

Cada feature encapsula todo lo que necesita para funcionar: componentes, hooks, servicios, repositorio, store y tipos propios.

```
features/
├── training/
│   ├── components/          # Componentes específicos del feature
│   ├── hooks/               # useSession, useExercise, useSRS
│   ├── services/            # Lógica de negocio (SRS algorithm, session builder)
│   ├── repository/          # Acceso a datos vía IPC
│   ├── store/               # Zustand slice de training
│   ├── types/               # Tipos del dominio de training
│   └── utils/               # Helpers (interval calculator, difficulty scorer)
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

### Reglas de importación

```
✅ features/training → ui/molecules/FlashCard
✅ features/training → store/global
✅ features/training → types/shared
❌ features/training → features/library  (comunicar via store o events)
❌ ui/atoms/Button → features/training   (UI no conoce features)
```

---

## 4. Atomic Design — UI

```
ui/
├── atoms/
│   ├── Button/
│   ├── Badge/
│   ├── Input/
│   ├── Textarea/
│   ├── ProgressBar/
│   ├── Timer/
│   ├── DifficultyPill/      # Fácil / Bien / Difícil / Bloqueado
│   └── IntervalTag/         # "en 3 días", "en 30 días"
│
├── molecules/               # Nombradas por la entidad que representan
│   ├── ConceptCard/         # → Concept
│   ├── TopicRow/            # → Topic
│   ├── FlashCard/           # → SpacedRepetitionCard
│   ├── ExerciseOption/      # → Exercise (opción de multiple choice)
│   ├── WeakPointItem/       # → WeakPoint
│   ├── SessionSummaryCard/  # → SessionResult
│   ├── VocabEntryRow/       # → VocabEntry
│   └── CollectionChip/      # → Collection
│
├── organisms/
│   ├── ExercisePlayer/      # Orquesta todos los tipos de ejercicio
│   ├── TopicConfirmationPanel/  # Preview IA + edición de metadatos
│   ├── LibraryGrid/         # Grid de temas con filtros
│   ├── ProgressDashboard/   # Dashboard con gráficas
│   ├── WeakPointsPanel/     # Panel de puntos débiles
│   ├── SessionRecap/        # Resumen post-sesión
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

### Convención de molecules

Las moléculas llevan el nombre de la entidad del dominio que representan. Esto crea trazabilidad directa entre dominio y UI.

```typescript
// molecules/FlashCard/FlashCard.tsx
interface FlashCardProps {
  card: SpacedRepetitionCard   // ← entidad del dominio
  onRate: (rating: CardRating) => void
}
```

---

## 5. Esquema de base de datos

```sql
-- Perfil
CREATE TABLE user_profile (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  declared_level TEXT NOT NULL,      -- beginner | intermediate | advanced
  dynamic_level REAL NOT NULL,       -- 0.0 - 1.0, calculado por la app
  objective TEXT,
  created_at INTEGER NOT NULL
);

-- Temas
CREATE TABLE topics (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  content TEXT NOT NULL,
  source_url TEXT,
  category TEXT,                     -- grammar | vocabulary | reading | mixed
  level TEXT,
  collection_id TEXT REFERENCES collections(id),
  status TEXT NOT NULL DEFAULT 'active',  -- active | archived
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

-- Colecciones
CREATE TABLE collections (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

-- Conceptos extraídos de un tema
CREATE TABLE concepts (
  id TEXT PRIMARY KEY,
  topic_id TEXT NOT NULL REFERENCES topics(id),
  content TEXT NOT NULL,             -- la palabra, regla o idea
  type TEXT NOT NULL,                -- word | grammar_rule | phrase | idea
  definition TEXT,
  examples TEXT,                     -- JSON array
  created_at INTEGER NOT NULL
);

-- Estado SRS por concepto
CREATE TABLE srs_cards (
  id TEXT PRIMARY KEY,
  concept_id TEXT NOT NULL REFERENCES concepts(id),
  interval_days REAL NOT NULL DEFAULT 1,
  ease_factor REAL NOT NULL DEFAULT 2.5,
  repetitions INTEGER NOT NULL DEFAULT 0,
  due_date INTEGER NOT NULL,
  last_reviewed INTEGER,
  status TEXT NOT NULL DEFAULT 'new'  -- new | learning | review | mastered
);

-- Ejercicios generados
CREATE TABLE exercises (
  id TEXT PRIMARY KEY,
  concept_id TEXT NOT NULL REFERENCES concepts(id),
  type TEXT NOT NULL,                -- flashcard | multiple_choice | fill_blank | translation | writing | reading | error_correction | rewrite
  content TEXT NOT NULL,             -- JSON con el contenido del ejercicio
  answer TEXT NOT NULL,              -- JSON con la respuesta correcta
  generated_at INTEGER NOT NULL
);

-- Sesiones
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  mode TEXT NOT NULL,                -- routine | free
  started_at INTEGER NOT NULL,
  ended_at INTEGER,
  duration_seconds INTEGER,
  topic_id TEXT REFERENCES topics(id)  -- null si es rutina
);

-- Resultados por ejercicio en una sesión
CREATE TABLE session_results (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES sessions(id),
  exercise_id TEXT NOT NULL REFERENCES exercises(id),
  concept_id TEXT NOT NULL REFERENCES concepts(id),
  user_answer TEXT,
  is_correct INTEGER NOT NULL,
  rating TEXT,                       -- easy | good | hard | blocked (para flashcards)
  response_time_ms INTEGER,
  feedback_requested INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL
);

-- Puntos débiles
CREATE TABLE weak_points (
  id TEXT PRIMARY KEY,
  concept_id TEXT NOT NULL REFERENCES concepts(id),
  fail_count INTEGER NOT NULL DEFAULT 0,
  last_failed INTEGER,
  resolved INTEGER NOT NULL DEFAULT 0
);

-- Vocabulario manual
CREATE TABLE vocab_entries (
  id TEXT PRIMARY KEY,
  word TEXT NOT NULL,
  definition TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

-- Cola offline
CREATE TABLE offline_queue (
  id TEXT PRIMARY KEY,
  action TEXT NOT NULL,              -- create_topic | regenerate_exercises
  payload TEXT NOT NULL,             -- JSON
  created_at INTEGER NOT NULL,
  processed_at INTEGER
);
```

---

## 6. Algoritmo SRS

Forge usa una variante del algoritmo SM-2 adaptada para escala de 4 niveles.

```typescript
type CardRating = 'easy' | 'good' | 'hard' | 'blocked'

interface SRSUpdate {
  interval: number      // días hasta próxima revisión
  easeFactor: number    // multiplicador de intervalo (min 1.3)
  repetitions: number
}

function calculateNextInterval(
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
    case 'good':
      const newInterval = current.repetitions === 0 ? 1
        : current.repetitions === 1 ? 4
        : Math.round(current.interval * current.easeFactor * speedFactor)
      return { interval: newInterval, easeFactor: current.easeFactor, repetitions: current.repetitions + 1 }
    case 'easy':
      return { interval: Math.round(current.interval * current.easeFactor * 1.3 * speedFactor), easeFactor: Math.min(3.0, current.easeFactor + 0.1), repetitions: current.repetitions + 1 }
  }
}
```

**Umbrales:**
- `status: 'mastered'` → interval >= 90 días y repetitions >= 5
- `status: 'weak_point'` → 3 fallos consecutivos (blocked/hard) en menos de 7 días

---

## 7. Sistema de prompts IA

Cada tipo de ejercicio tiene su propio template de prompt. Los prompts reciben contexto del perfil del usuario para adaptar la dificultad.

```typescript
// ai/prompts/exercise-generator.ts
interface ExercisePromptContext {
  concept: Concept
  topic: Topic
  userLevel: number          // 0.0 - 1.0
  userObjective: string
  frequentErrors: string[]   // últimos 10 tipos de error del usuario
  exerciseType: ExerciseType
  previousExerciseTypes: ExerciseType[]  // para garantizar variedad
}

function buildExercisePrompt(ctx: ExercisePromptContext): string {
  // Construye el prompt con contexto completo del usuario
}
```

**Principios de prompt:**
- Siempre incluir nivel dinámico del usuario.
- Siempre incluir los últimos tipos de error frecuentes.
- Para writing: pedir JSON estructurado con `{ errors: [], corrected_version: string, explanation: string }`.
- Para multiple choice: pedir distractores plausibles, no obvios.
- Para fill-in-the-blank: el hueco debe estar en una posición que requiera conocimiento real, no inferencia por contexto.

---

## 8. Cola offline

```typescript
// offline-queue/queue.ts
interface QueuedAction {
  id: string
  action: 'create_topic' | 'regenerate_exercises'
  payload: unknown
  createdAt: number
}

class OfflineQueue {
  enqueue(action: QueuedAction): void
  async processAll(): Promise<void>  // llamado al detectar conexión
  getStatus(): { pending: number; processing: boolean }
}
```

El renderer puede verificar el estado de la cola y mostrar un indicador discreto cuando hay tareas pendientes.

---

## 9. Export / Import

```typescript
interface ForgeExport {
  version: string
  exportedAt: number
  profile: UserProfile
  topics: Topic[]
  collections: Collection[]
  concepts: Concept[]
  srsCards: SRSCard[]
  sessions: Session[]
  sessionResults: SessionResult[]
  weakPoints: WeakPoint[]
  vocabEntries: VocabEntry[]
}
```

El import hace una validación de esquema antes de escribir a la DB. En caso de conflicto de IDs, genera nuevos IDs y mantiene la integridad referencial.

---

## 10. Patrones y convenciones

### Repository pattern

Cada feature tiene su propio repositorio que abstrae las llamadas IPC.

```typescript
// features/library/repository/topic.repository.ts
export const topicRepository = {
  getAll: (filters?: TopicFilters) => forgeApi.library.getTopics(filters),
  create: (data: CreateTopicInput) => forgeApi.library.createTopic(data),
  update: (id: string, data: UpdateTopicInput) => forgeApi.library.updateTopic({ id, data }),
  archive: (id: string) => forgeApi.library.archiveTopic(id),
  delete: (id: string) => forgeApi.library.deleteTopic(id),
}
```

### Zustand stores

Un store por feature para estado local, un store global para estado compartido (perfil, sesión activa, estado de conexión).

```typescript
// features/training/store/session.store.ts
interface SessionStore {
  currentSession: Session | null
  currentExercise: Exercise | null
  exerciseHistory: SessionResult[]
  startSession: (mode: SessionMode) => Promise<void>
  submitAnswer: (answer: string) => Promise<void>
  endSession: () => Promise<SessionRecap>
}
```

### Hooks de feature

Los hooks orquestan repositorio + store + lógica de UI.

```typescript
// features/training/hooks/useSession.ts
export function useSession() {
  const store = useSessionStore()
  // Orquesta repository + store + side effects
  return {
    session: store.currentSession,
    exercise: store.currentExercise,
    submitAnswer: async (answer: string) => { ... },
    endSession: async () => { ... },
  }
}
```