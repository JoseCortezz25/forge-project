---
paths: src/main/**/*.{ts,tsx}
---

# Vercel AI SDK — Forge-Specific Patterns

All AI calls happen in `src/main/ai/` only. The renderer never imports from `ai` or any `@ai-sdk/*` package.

## Client Setup

```typescript
// src/main/ai/client.ts
import { createAnthropic } from '@ai-sdk/anthropic'
import { createOpenAI } from '@ai-sdk/openai'
import { createGoogleGenerativeAI } from '@ai-sdk/google'
import Store from 'electron-store'

const store = new Store({ encryptionKey: process.env.STORE_KEY })

export function getAIClient() {
  const provider = store.get('ai.provider') as 'anthropic' | 'openai' | 'google'
  const apiKey = store.get('ai.apiKey') as string

  switch (provider) {
    case 'anthropic': return createAnthropic({ apiKey })
    case 'openai':    return createOpenAI({ apiKey })
    case 'google':    return createGoogleGenerativeAI({ apiKey })
  }
}

export function getModel() {
  const client = getAIClient()
  const model = store.get('ai.model') as string | undefined

  // Provider-specific defaults
  const provider = store.get('ai.provider') as string
  const defaults: Record<string, string> = {
    anthropic: 'claude-sonnet-4-5',
    openai:    'gpt-4o',
    google:    'gemini-2.0-flash',
  }
  return client(model ?? defaults[provider])
}
```

## Mandatory Context Object

Every prompt MUST include user context. Never call the AI without this object:

```typescript
// src/main/ai/prompts/context.ts
interface PromptContext {
  userLevel: number          // 0.0 - 1.0 dynamicLevel from user_profile
  userObjective: string      // "mejorar escritura para trabajo"
  frequentErrors: string[]   // last 10 most failed concept types
  conceptContent: string     // the concept text
  conceptType: ConceptType   // 'word' | 'grammar_rule' | 'phrase' | 'idea'
  topicContent: string       // the parent topic's full content (for context)
  exerciseType: ExerciseType
  previousExerciseTypes: ExerciseType[]  // avoid repetition
}

export function buildContext(ctx: PromptContext): string {
  return `
User level: ${Math.round(ctx.userLevel * 100)}% proficiency
User objective: ${ctx.userObjective}
Recent error patterns: ${ctx.frequentErrors.slice(0, 5).join(', ') || 'none'}
Concept: "${ctx.conceptContent}" (${ctx.conceptType})
Previous exercises in this session: ${ctx.previousExerciseTypes.join(', ') || 'none'}
`.trim()
}
```

## generateObject for Exercise Generation (non-streaming)

Exercise banks are generated ahead of time and stored in SQLite. Use `generateObject` with a Zod schema:

```typescript
import { generateObject } from 'ai'
import { z } from 'zod'
import { getModel } from '../client'

// Each exercise type has its own schema
const multipleChoiceSchema = z.object({
  question: z.string(),
  options: z.array(z.string()).length(4),
  correctIndex: z.number().int().min(0).max(3),
  explanation: z.string(),  // brief explanation for the correct answer
})

export async function generateMultipleChoice(ctx: PromptContext) {
  const { object } = await generateObject({
    model: getModel(),
    schema: multipleChoiceSchema,
    prompt: `
${buildContext(ctx)}

Generate a multiple choice question testing knowledge of the concept above.
Requirements:
- 4 options, exactly one correct
- Distractors must be plausible, not obviously wrong
- The correct option position should vary (not always index 0)
- Difficulty appropriate for a ${Math.round(ctx.userLevel * 100)}% proficiency user
    `.trim(),
  })
  return object
}
```

## streamText for Writing Correction (streaming)

Writing feedback must stream back to the renderer because it can take 3-5 seconds:

```typescript
import { streamText } from 'ai'
import { getModel } from '../client'

// In the IPC handler — stream chunks via webContents.send
ipcMain.handle('training:correctWriting', async (event, { answer, exercise, ctx }) => {
  const stream = streamText({
    model: getModel(),
    prompt: `
${buildContext(ctx)}

The user was asked: "${exercise.content.prompt}"
The user wrote: "${answer}"

Evaluate the writing. Respond with valid JSON:
{
  "errors": [{ "original": string, "correction": string, "explanation": string }],
  "corrected_version": string,
  "overall_explanation": string,
  "score": number  // 0-100
}
    `.trim(),
  })

  // Stream chunks to renderer
  for await (const chunk of stream.textStream) {
    event.sender.send('training:writingFeedbackChunk', chunk)
  }

  return await stream.text  // final complete text
})
```

## Response Schemas per Exercise Type

All AI responses must match these shapes before being stored in `exercises.content`:

```typescript
// src/main/ai/schemas.ts
export const exerciseSchemas = {
  flashcard: z.object({
    front: z.string(),
    back: z.string(),
    hint: z.string().optional(),
  }),
  multiple_choice: z.object({
    question: z.string(),
    options: z.array(z.string()).length(4),
    correctIndex: z.number().int().min(0).max(3),
    explanation: z.string(),
  }),
  fill_in_the_blank: z.object({
    sentence: z.string(),       // use ___ for the blank
    answer: z.string(),
    hint: z.string().optional(),
  }),
  translation_en_es: z.object({
    text: z.string(),
    translation: z.string(),
  }),
  translation_es_en: z.object({
    text: z.string(),
    translation: z.string(),
  }),
  writing_open: z.object({
    prompt: z.string(),
    rubric: z.string(),         // what the AI will evaluate
  }),
  error_correction: z.object({
    sentence: z.string(),       // sentence WITH the intentional error
    corrected: z.string(),      // correct version
    explanation: z.string(),
  }),
  rewrite: z.object({
    original: z.string(),
    instruction: z.string(),    // "rewrite using past perfect" / "rewrite with synonyms"
    example_answer: z.string(),
  }),
}
```

## Error Handling for AI Calls

```typescript
// ✅ Always wrap AI calls — they can fail with network, rate limit, or invalid key
import { APIError } from 'ai'

try {
  const result = await generateObject({ ... })
  return { success: true, data: result.object }
} catch (error) {
  if (error instanceof APIError) {
    if (error.status === 401) return { success: false, code: 'INVALID_API_KEY' }
    if (error.status === 429) return { success: false, code: 'RATE_LIMITED' }
    if (error.status === 408) return { success: false, code: 'TIMEOUT' }
  }
  return { success: false, code: 'AI_ERROR', message: String(error) }
}
```

## Rules

- **AI only in main process.** No AI SDK imports in `src/renderer/` or `src/preload/`.
- **Always pass PromptContext.** Never call AI without user level and frequent errors.
- **Always use schemas.** `generateObject` with Zod schema, never `generateText` for structured output.
- **Stream writing corrections.** `streamText` + `event.sender.send` for feedback that exceeds 2 seconds.
- **Store generated exercises.** Exercise bank lives in SQLite — AI generates offline, session reads from DB.
- **Enqueue when offline.** If `!isOnline()`, push to `offline_queue` — never block the UI waiting for AI.
- **Validate response before storing.** Parse with `exerciseSchemas[type].parse(object)` before `db.insert`.
