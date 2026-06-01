# OPENCODE.md: Project Context for AI Agents

This file provides guidance to Opencode when working with code in this repository.

## Project Overview

This is a Next.js 15 application using React 19, TypeScript, and Tailwind CSS v4. It follows a Screaming Architecture approach with domain-driven organization at the top level, where each domain implements Atomic Design principles for component structure. The project includes Storybook for component development and uses shadcn/ui for the component library foundation and Jest with Testing Library for testing.

**Tech Stack**: Next 15, React 19, TailwindCSS v4, shadcn/ui, TypeScript, zod, React Hook Form

## General Rules

- **Styling**: Use Tailwind CSS with `@apply` for component styles — no inline styles, no arbitrary values unless strictly necessary.
- **Naming**: BEM methodology for class names. Keep names short and descriptive — avoid deeply nested chains like `block__element--modifier--state`.
- **Component structure**: Atomic Design — atoms, molecules, organisms, templates. Components are dumb and presentational; logic lives in hooks.
- **Architecture**: Domain Driven Design — each domain is self-contained with its own components, hooks, stores, schemas, and messages. No cross-domain imports.
- **Forms**: Always use React Hook Form + Zod. Schemas in `.schema.ts` files; one schema per file.
- **Conditional classes**: Always use the `cn()` utility for conditional or merged class names — never string interpolation (`\`class-${var}\``).

> Full non-negotiable constraints → `.opencode/knowledge/critical-constraints.md`
> Full rules of project → `.opencode/rules/*.md`

## 🔴 CRITICAL - READ FIRST

**BEFORE doing anything else**, you MUST read:

`.opencode/knowledge/critical-constraints.md`

This document contains non-negotiable architectural rules. Violating these rules is unacceptable.

## Available Specialized Agents

**When working on features, you can delegate to these specialized agents:**

**Agents in this project:**

- **Project Knowledge & Context** → `.opencode/agents/project-consultant.md`
- **Business Analysis & Ideation** → `.opencode/agents/business-analyst.md`
- **Next.js 15 & App Router Architecture** → `.opencode/agents/nextjs-builder.md`
- **Domain Business Logic & Entities** → `.opencode/agents/domain-architect.md`
- **UX/UI Design & Architecture** → `.opencode/agents/ux-ui-designer.md`
- **Wireframe Design** → `.opencode/agents/wireframe-designer.md`
- **Code Quality Review** → `.opencode/agents/code-reviewer.md`
- **Code Audit** → `.opencode/agents/code-audit.md`
- **Doc Gardener** → `.opencode/agents/doc-gardener.md`
- **Electron QA** → `.opencode/agents/electron-qa.md`
- **Testid Inserter** → `.opencode/agents/testid-inserter.md`

**How to use agents:**

- Read the agent file to understand its role and capabilities
- Use the Task tool to invoke: `Launch {agent-name} with session_id="{id}" to {task}`
- Agent creates plan in `.opencode/plans/`, then you execute it

### QA Workflow — run in parallel

When running a QA cycle, launch **both agents simultaneously** so the `testid-inserter` populates `data-testid` attributes while `electron-qa` prepares its session plan. The QA agent must wait for `testid-inserter` to finish before starting browser interactions.

```
┌─────────────────────────────┐   ┌─────────────────────────────┐
│      testid-inserter        │   │         electron-qa          │
│                             │   │                              │
│  1. Scan renderer TSX files │   │  1. Load agent-browser       │
│  2. Insert missing          │   │     skills (core + electron) │
│     data-testid attributes  │   │  2. Discover launch command  │
│  3. Verify no gaps remain   │   │  3. Wait for testid-inserter │
│  4. Report files changed    │   │     to complete              │
│                             │   │  4. Launch Forge with CDP    │
└─────────────────────────────┘   │  5. Run full feature QA      │
                                  │  6. Produce qa/report.md     │
                                  └─────────────────────────────┘
```

**How to invoke:**

```
Task 1: Launch testid-inserter to scan src/ and insert all missing data-testid attributes following .opencode/rules/testability.md
Task 2: Launch electron-qa to prepare session plan and load agent-browser skills — begin browser interactions only after testid-inserter completes
```

## Documentation Map

**Load strategically - don't read everything upfront!**

### Always Read First

- `.opencode/knowledge/critical-constraints.md`- Non-negotiable rules

### Load As Needed (Use Grep for sections)

- `.opencode/knowledge/architecture-patterns.md` - Architecture rules
- `.opencode/knowledge/business-rules.md` - Domain rules
- `.opencode/knowledge/context-strategy.md` - Context loading strategy
- `.opencode/knowledge/file-structure.md` - Naming conventions
- `.opencode/knowledge/tech-stack.md` - Technologies, commands

**Strategy**: Use Grep to search specific sections instead of reading full files.

**Example**:

```
❌ Read: architecture-patterns.md
✅ Grep: pattern="## Repository Pattern", path="architecture-patterns.md", -A=30
```

## Key Constraints (Summary)

**Full details in `.opencode/knowledge/critical-constraints.md`**

- Use repository pattern for data access (no direct DB imports)
- Externalize all text to text maps (no hardcoded strings)
- Follow architecture dependency rules strictly
- Agents create plans, parent executes
- Session context is append-only (never overwrite)

## MCP Configuration

**Available MCP Servers**: Defined in `opencode.json`

- **shadcn** (~4.7k tokens) — componentes, registros, ejemplos shadcn/ui
- **playwright** (~14k tokens) — automatización de navegador, pruebas E2E
- **chrome-devtools** — inspección, snapshots, performance, DevTools
- **Figma Desktop** — diseño, contexto de Figma, screenshots, variables

**Strategy**: Enable only what the current task needs in `opencode.json`

## Coding Rules

**Auto-applied rules** (based on file paths) in `.opencode/rules/`:

| Rule                      | Applies to            | Description                                                  |
| ------------------------- | --------------------- | ------------------------------------------------------------ |
| `code-quality.md`         | `src/**/*.{ts,tsx}`   | TypeScript strictness, no `any`, no default exports, no barrels |
| `naming-conventions.md`   | `src/**/*.{ts,tsx}`   | kebab-case files, IPC `domain:action` channels, suffixes     |
| `folder-structure.md`     | `src/**/*.{ts,tsx}`   | main/renderer/preload separation, layer dependency rules     |
| `styling.md`              | `src/**/*.{ts,tsx,css}` | Tailwind v4 + shadcn/ui, drag regions, dark mode, scrollbars |
| `localization.md`         | `src/**/*.{ts,tsx}`   | Single `messages.ts`, no hardcoded strings, dynamic text     |
| `electron-architecture.md`| `src/**/*.{ts,tsx}`   | Process model, IPC patterns, window management, native OS    |
| `electron-security.md`    | `src/**/*.{ts,tsx}`   | contextIsolation, preload rules, CSP, input validation       |
| `ipc-type-safety.md`      | `src/**/*.{ts,tsx}`   | Channel registry with Zod, typed invoke, window.d.ts         |
| `state-management.md`     | `src/**/*.{ts,tsx}`   | electron-store in main, Zustand in renderer, cross-process sync |
| `performance.md`          | `src/**/*.{ts,tsx}`   | Lazy routes, IPC batching, virtual scrolling, memory cleanup |
| `testing.md`              | `src/**/*.{ts,tsx}`   | Vitest + RTL + Playwright pyramid, mocking window.api        |
| `testability.md`          | `src/**/*.{ts,tsx}`   | `data-testid` on all interactive and key container elements  |
| `commands.md`             | `src/**/*.{ts,tsx}`   | Exact pnpm commands with flags — no discovery needed         |
| `permissions.md`          | `src/**/*.{ts,tsx}`   | Always / Ask / Never — what the agent can do autonomously    |
| `quality-gates.md`        | `src/**/*.{ts,tsx}`   | Measurable thresholds: complexity, coverage, nesting caps    |
| `architecture-decisions.md` | `src/**/*.{ts,tsx}` | WHY non-obvious decisions were made — do not "fix" these     |
| `drizzle-sqlite.md`       | `src/main/**/*.{ts,tsx}` | Drizzle ORM + better-sqlite3 patterns, schema, migrations |
| `ai-sdk.md`               | `src/main/**/*.{ts,tsx}` | Vercel AI SDK: context, generateObject, streaming, schemas |
| `error-handling.md`       | `src/**/*.{ts,tsx}`   | IPCResult contract, error codes, renderer surfacing pattern  |
| `accessibility.md`        | `src/renderer/**/*.{ts,tsx}` | Keyboard contracts, ARIA, focus management, reduced-motion |
| `react-router.md`         | `src/renderer/**/*.{ts,tsx}` | React Router v7 SPA routing — NOT TanStack, NOT Next.js  |
| `motion.md`               | `src/renderer/**/*.{ts,tsx}` | Animation tokens, flashcard flip, page transitions, rules |

## Available Skills

### Project Skills (→ `.opencode/skills/`)

| Skill                              | Description                                                            | Source                                                                                                    | Trigger                                                              |
| ---------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `atomic-design`                    | Component creation and refactoring following Atomic Design             | [.opencode/skills/atomic-design](.opencode/skills/atomic-design/SKILL.md)                                 | Building, splitting, or refactoring a UI component                   |
| `commit-conventions`               | Conventional commit messages compatible with commitlint                | [.opencode/skills/commit-conventions](.opencode/skills/commit-conventions/SKILL.md)                       | Any request to write or review a git commit message                  |
| `frontend-design`                  | Distinctive desktop UI designs, typography, color palettes, motion     | [.opencode/skills/frontend-design](.opencode/skills/frontend-design/SKILL.md)                             | Designing or reviewing UI screens and visual hierarchy               |
| `react-19`                         | React 19 patterns, React Compiler, no manual memoization               | [.opencode/skills/react-19](.opencode/skills/react-19/SKILL.md)                                           | Writing React components, hooks, or effects                          |
| `tailwind-4`                       | Tailwind CSS v4, `cn()`, theme variables, desktop-first                | [.opencode/skills/tailwind-4](.opencode/skills/tailwind-4/SKILL.md)                                       | Writing or reviewing Tailwind class usage                            |
| `typescript`                       | TypeScript strict patterns, types, interfaces, generics                | [.opencode/skills/typescript](.opencode/skills/typescript/SKILL.md)                                       | Writing types, interfaces, generics, or Zod schemas                  |
| `zod-4`                            | Zod v4 schema validation, IPC channel schemas, breaking changes from v3 | [.opencode/skills/zod-4](.opencode/skills/zod-4/SKILL.md)                                                 | Creating or updating Zod schemas (especially IPC channel schemas)    |
| `grill-me`                         | Adversarial questioning to stress-test plans and decisions             | [.opencode/skills/grill-me](.opencode/skills/grill-me/SKILL.md)                                           | Reviewing an architecture decision or implementation plan            |
| `thermo-nuclear-code-quality-review` | Extremely strict maintainability and abstraction quality audit       | [.opencode/skills/thermo-nuclear-code-quality-review](.opencode/skills/thermo-nuclear-code-quality-review/SKILL.md) | Deep code quality review or refactoring audit |
| `electron-agent-browser`           | Electron desktop app automation via CDP — connect, snapshot, interact | [.opencode/skills/electron-agent-browser](.opencode/skills/electron-agent-browser/SKILL.md) | Automating or testing Forge as a running Electron app |

### External Skills (→ `.agents/skills/`)

| Skill | Description | Source | Trigger |
| ----- | ----------- | ------- | ------- |
| `vercel-react-best-practices` | 70 React performance rules from Vercel Engineering (waterfalls, bundle size, re-renders) | [.agents/skills/vercel-react-best-practices](.agents/skills/vercel-react-best-practices/SKILL.md) | Writing or reviewing React components, hooks, data fetching, or bundle optimization |
| `electron`                    | Electron patterns: IPC, process separation, auto-updater, native menus, security checklist | [.agents/skills/electron](.agents/skills/electron/SKILL.md) | Building Electron main process features, IPC handlers, window management, or native OS integration |
| `agent-browser`               | Browser automation CLI via CDP — sessions, snapshots, element refs, screenshots | [.agents/skills/agent-browser](.agents/skills/agent-browser/SKILL.md) | Any browser or Electron automation task (used by the `electron-qa` agent) |
| `ai-sdk`                      | Vercel AI SDK: generateText, streamText, generateObject, tool calling, agents, providers | [.agents/skills/ai-sdk](.agents/skills/ai-sdk/SKILL.md) | Building AI features, writing prompts, structured output, streaming, or multi-provider setup |

## How Skills Work

1. **Trigger matching**: Load a skill when the task matches its trigger column above
2. **Read the SKILL.md**: Understand the skill's patterns before writing code
3. **Pattern application**: Follow the exact conventions from the skill file
4. **First-time-correct**: Skills exist to avoid trial and error — read first, code second
