# DDD_ENTITIES — Forge

> Entidades del dominio, sus propiedades, responsabilidades y relaciones. Estas entidades guían tanto la estructura de la base de datos como el naming de los componentes UI (Atomic Design).

---

## Mapa de entidades

```
UserProfile
    │
    └── (nivel dinámico influye en) ──→ Exercise generation

Collection
    └── tiene muchos ──→ Topic
                          └── tiene muchos ──→ Concept
                                               ├── tiene un ──→ SpacedRepetitionCard
                                               ├── tiene muchos ──→ Exercise
                                               └── puede ser ──→ WeakPoint

Session
    └── tiene muchos ──→ SessionResult
                          ├── referencia ──→ Exercise
                          └── referencia ──→ Concept

VocabEntry (independiente, sin Topic)
```

---

## Entidades

---

### `UserProfile`

Perfil del usuario. Único en la app (v1).

```typescript
interface UserProfile {
  id: string
  name: string
  declaredLevel: ProficiencyLevel    // nivel que el usuario declaró en onboarding
  dynamicLevel: number               // 0.0 - 1.0, calculado por la app según desempeño
  objective: string                  // "mejorar escritura para trabajo", "preparar IELTS", etc.
  createdAt: Date
}

type ProficiencyLevel = 'beginner' | 'intermediate' | 'advanced'
```

**Responsabilidades:**
- Proveer contexto a la IA para la generación de ejercicios.
- `dynamicLevel` se recalcula después de cada sesión según el promedio ponderado de desempeño reciente.
- `dynamicLevel` sube gradualmente. Baja solo con evidencia sostenida de bajo desempeño (>3 sesiones consecutivas con <50% de acierto).

**Usado en UI por:** `SettingsPage`, `OnboardingPage`, `ProgressDashboard`

---

### `Topic`

Un tema ingresado por el usuario. Es la unidad de contenido de la biblioteca.

```typescript
interface Topic {
  id: string
  name: string
  content: string                    // texto original ingresado o extraído de URL
  sourceUrl?: string                 // URL original si fue ingresada
  category: TopicCategory
  level: ProficiencyLevel
  collectionId?: string
  status: TopicStatus
  imageAttachment?: string           // path local a imagen de referencia
  createdAt: Date
  updatedAt: Date
}

type TopicCategory = 'grammar' | 'vocabulary' | 'reading' | 'mixed'
type TopicStatus = 'active' | 'archived'
```

**Responsabilidades:**
- Ser la fuente de contenido para la extracción de `Concept`s.
- Al editar `content`, se regeneran todos los `Exercise`s asociados a sus `Concept`s.
- Al archivar, se preserva todo el historial de `SessionResult`s relacionados.

**Ciclo de vida:**
```
Ingresado → IA enriquece metadatos → Usuario confirma → active
active → usuario archiva → archived
active → usuario elimina → (eliminado con confirmación, irreversible)
```

**Usado en UI por:** `TopicRow` (molecule), `LibraryGrid` (organism), `LibraryPage`

---

### `Collection`

Agrupación manual de `Topic`s creada por el usuario.

```typescript
interface Collection {
  id: string
  name: string
  createdAt: Date
}
```

**Responsabilidades:**
- Organizar temas en grupos semánticos ("Business English", "Phrasal verbs").
- Un `Topic` puede pertenecer a cero o una `Collection`.

**Usado en UI por:** `CollectionChip` (molecule), `LibraryGrid` (organism)

---

### `Concept`

Unidad granular de conocimiento extraída de un `Topic` por la IA. Es la unidad mínima del sistema SRS.

```typescript
interface Concept {
  id: string
  topicId: string
  content: string                    // la palabra, regla o frase
  type: ConceptType
  definition?: string
  examples: string[]                 // oraciones de ejemplo en contexto
  createdAt: Date
}

type ConceptType = 'word' | 'grammar_rule' | 'phrase' | 'idea'
```

**Responsabilidades:**
- Ser la unidad mínima sobre la que se genera un `SpacedRepetitionCard`.
- Cada `Concept` tiene su propio banco de `Exercise`s.
- La IA extrae los conceptos relevantes al tema del `Topic`, no todos los posibles.

**Usado en UI por:** `ConceptCard` (molecule)

---

### `SpacedRepetitionCard`

Estado del sistema SRS para un `Concept` específico. Controla cuándo y con qué frecuencia aparece ese concepto en las sesiones.

```typescript
interface SpacedRepetitionCard {
  id: string
  conceptId: string
  intervalDays: number               // días hasta la próxima revisión
  easeFactor: number                 // multiplicador de intervalo (min 1.3, max 3.0)
  repetitions: number                // número de revisiones exitosas consecutivas
  dueDate: Date                      // fecha en que toca revisar
  lastReviewed?: Date
  status: SRSStatus
}

type SRSStatus = 'new' | 'learning' | 'review' | 'mastered'
// new: nunca revisado
// learning: en progreso, intervalos cortos
// review: intervalos largos, buen dominio
// mastered: interval >= 90d y repetitions >= 5, pasa a modo mantenimiento
```

**Responsabilidades:**
- Determinar si un concepto aparece en la sesión del día (`dueDate <= hoy`).
- Actualizar `intervalDays` y `easeFactor` después de cada respuesta usando el algoritmo SM-2 modificado.
- Transicionar a `mastered` cuando se cumplen los umbrales.

**Reglas clave:**
- `easeFactor` nunca baja de 1.3.
- Una respuesta `blocked` reinicia `repetitions` a 0 e intervalo a 1 día.
- Una respuesta `easy` aumenta `easeFactor` en 0.1 (techo 3.0).

**Usado en UI por:** `FlashCard` (molecule), `IntervalTag` (atom)

---

### `Exercise`

Ejercicio generado por la IA sobre un `Concept` específico.

```typescript
interface Exercise {
  id: string
  conceptId: string
  type: ExerciseType
  content: ExerciseContent           // JSON estructurado según el tipo
  answer: ExerciseAnswer             // JSON con la respuesta correcta
  generatedAt: Date
}

type ExerciseType =
  | 'flashcard'
  | 'multiple_choice'
  | 'fill_in_the_blank'
  | 'translation_en_es'
  | 'translation_es_en'
  | 'writing_open'
  | 'reading_comprehension'
  | 'error_correction'
  | 'rewrite'

// Ejemplos de content según tipo:
// multiple_choice: { question: string, options: string[], correctIndex: number }
// fill_in_the_blank: { sentence: string, blanks: BlankPosition[] }
// writing_open: { prompt: string, rubric: string }
// translation_en_es: { text: string, direction: 'en_es' | 'es_en' }
```

**Responsabilidades:**
- Existir en un banco local guardado para uso offline.
- Ser regenerado periódicamente con conexión para evitar memorización de respuestas.
- Nunca repetirse dos veces seguidas del mismo tipo sobre el mismo concepto en la misma sesión.

**Usado en UI por:** `ExerciseOption` (molecule), `ExercisePlayer` (organism)

---

### `Session`

Una sesión de entrenamiento completa.

```typescript
interface Session {
  id: string
  mode: SessionMode
  startedAt: Date
  endedAt?: Date
  durationSeconds?: number
  topicId?: string                   // solo si mode === 'free'
}

type SessionMode = 'routine' | 'free'
```

**Responsabilidades:**
- Ser el contenedor de todos los `SessionResult`s de una sesión.
- Registrar la duración real (no solo la estimada).
- En modo `routine`: la app decide qué conceptos incluir basándose en `dueDate <= hoy`.
- En modo `free`: todos los conceptos del `topicId` seleccionado.

**Usado en UI por:** `SessionSummaryCard` (molecule), `SessionRecap` (organism)

---

### `SessionResult`

Resultado de un ejercicio específico dentro de una sesión.

```typescript
interface SessionResult {
  id: string
  sessionId: string
  exerciseId: string
  conceptId: string
  userAnswer?: string
  isCorrect: boolean
  rating?: CardRating                // solo para flashcards
  responseTimeMs?: number
  feedbackRequested: boolean         // si el usuario clickeó "Explícame más"
  createdAt: Date
}

type CardRating = 'easy' | 'good' | 'hard' | 'blocked'
```

**Responsabilidades:**
- Alimentar el algoritmo SRS para actualizar `SpacedRepetitionCard`.
- Alimentar el panel de `WeakPoint`s.
- Alimentar las gráficas de progreso en `ProgressDashboard`.

**Usado en UI por:** `SessionSummaryCard` (molecule), `SessionRecap` (organism), `ProgressDashboard` (organism)

---

### `WeakPoint`

Un `Concept` que el usuario falla consistentemente.

```typescript
interface WeakPoint {
  id: string
  conceptId: string
  failCount: number                  // número de fallos recientes
  lastFailed?: Date
  resolved: boolean                  // true cuando el usuario lo domina por 3 sesiones seguidas
}
```

**Responsabilidades:**
- Activarse cuando un `Concept` acumula 3 respuestas `blocked` o `hard` consecutivas en menos de 7 días.
- Aparecer en el panel de puntos débiles del dashboard.
- Marcarse como `resolved` automáticamente cuando el SRS registra 3 respuestas `easy` o `good` consecutivas.
- Cuando es `WeakPoint` activo: la app cambia el tipo de ejercicio en la próxima revisión para atacar desde otro ángulo.

**Usado en UI por:** `WeakPointItem` (molecule), `WeakPointsPanel` (organism)

---

### `VocabEntry`

Palabra de vocabulario agregada manualmente por el usuario, independiente de cualquier `Topic`.

```typescript
interface VocabEntry {
  id: string
  word: string
  definition: string                 // escrita manualmente por el usuario
  createdAt: Date
}
```

**Responsabilidades:**
- Existir como entrada en el banco de vocabulario personal del usuario.
- No genera ejercicios automáticamente (v1). Es referencia manual.
- Puede buscarse y consultarse desde la biblioteca.

**Usado en UI por:** `VocabEntryRow` (molecule)

---

### `AIConfig`

Configuración de la integración con IA. No es una entidad de dominio pura, pero se trata como tal para mantener consistencia.

```typescript
interface AIConfig {
  provider: AIProvider
  apiKey: string                     // almacenada solo localmente, nunca en red
  model?: string                     // modelo específico del proveedor
}

type AIProvider = 'anthropic' | 'openai' | 'google'
```

**Responsabilidades:**
- Proveer las credenciales para el cliente de Vercel AI SDK en el proceso main.
- La `apiKey` se guarda en el keychain del sistema operativo (electron-store con encryption), nunca en SQLite plano.

**Usado en UI por:** `SettingsPage`

---

## Relaciones resumidas

| Entidad | Relación | Entidad |
|---------|----------|---------|
| Collection | 1 → N | Topic |
| Topic | 1 → N | Concept |
| Concept | 1 → 1 | SpacedRepetitionCard |
| Concept | 1 → N | Exercise |
| Concept | 0 → 1 | WeakPoint |
| Session | 1 → N | SessionResult |
| SessionResult | N → 1 | Exercise |
| SessionResult | N → 1 | Concept |

---

## Mapping dominio → UI (Atomic Design)

| Entidad | Molecule | Organism | Page |
|---------|----------|----------|------|
| Concept | ConceptCard | — | — |
| Topic | TopicRow | LibraryGrid | LibraryPage |
| SpacedRepetitionCard | FlashCard | ExercisePlayer | SessionPage |
| Exercise | ExerciseOption | ExercisePlayer | SessionPage |
| WeakPoint | WeakPointItem | WeakPointsPanel | ProgressPage |
| SessionResult | SessionSummaryCard | SessionRecap | TrainingPage |
| VocabEntry | VocabEntryRow | — | LibraryPage |
| Collection | CollectionChip | LibraryGrid | LibraryPage |