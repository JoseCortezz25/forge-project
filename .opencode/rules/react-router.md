---
paths: src/renderer/**/*.{ts,tsx}
---

# React Router v7 — SPA Routing in Renderer

Forge uses React Router v7 for client-side navigation inside the Electron renderer. There is NO Next.js, NO App Router, NO TanStack Router in this project.

## Route Structure

```typescript
// src/renderer/app/router.tsx
import { createBrowserRouter, RouterProvider } from 'react-router'
import { lazy, Suspense } from 'react'

// ✅ Lazy-load all page-level components to reduce initial bundle
const HomePage = lazy(() => import('../features/home/pages/home-page'))
const TrainingPage = lazy(() => import('../features/training/pages/training-page'))
const SessionPage = lazy(() => import('../features/training/pages/session-page'))
const RecapPage = lazy(() => import('../features/training/pages/recap-page'))
const LibraryPage = lazy(() => import('../features/library/pages/library-page'))
const NewTopicPage = lazy(() => import('../features/library/pages/new-topic-page'))
const TopicDetailPage = lazy(() => import('../features/library/pages/topic-detail-page'))
const VocabPage = lazy(() => import('../features/library/pages/vocab-page'))
const ProgressPage = lazy(() => import('../features/progress/pages/progress-page'))
const SettingsPage = lazy(() => import('../features/settings/pages/settings-page'))
const OnboardingProfilePage = lazy(() => import('../features/onboarding/pages/onboarding-profile-page'))
const OnboardingAIPage = lazy(() => import('../features/onboarding/pages/onboarding-ai-page'))
const OnboardingDemoPage = lazy(() => import('../features/onboarding/pages/onboarding-demo-page'))

export const router = createBrowserRouter([
  {
    path: '/onboarding',
    children: [
      { path: 'profile', element: <OnboardingProfilePage /> },
      { path: 'ai',      element: <OnboardingAIPage /> },
      { path: 'demo',    element: <OnboardingDemoPage /> },
    ],
  },
  {
    path: '/',
    element: <RootLayout />,  // sidebar, command palette, global providers
    children: [
      { index: true, element: <HomePage /> },
      {
        path: 'training',
        children: [
          { index: true, element: <TrainingPage /> },
          { path: 'session', element: <SessionPage /> },
          { path: 'recap',   element: <RecapPage /> },
        ],
      },
      {
        path: 'library',
        children: [
          { index: true, element: <LibraryPage /> },
          { path: 'new',         element: <NewTopicPage /> },
          { path: ':topicId',    element: <TopicDetailPage /> },
          { path: 'vocab',       element: <VocabPage /> },
        ],
      },
      { path: 'progress', element: <ProgressPage /> },
      { path: 'settings', element: <SettingsPage /> },
    ],
  },
])
```

## Typed Route Params

```typescript
// ✅ Use useParams with explicit typing — never assume params are defined
import { useParams } from 'react-router'

function TopicDetailPage() {
  const { topicId } = useParams<{ topicId: string }>()

  // topicId CAN be undefined if route is misconfigured — guard it
  if (!topicId) return null

  return <TopicDetail topicId={topicId} />
}
```

## Navigation from Hooks

```typescript
// ✅ Use useNavigate inside hooks — not window.location
import { useNavigate } from 'react-router'

export function useSession() {
  const navigate = useNavigate()

  const endSession = async () => {
    const recap = await trainingRepository.endSession()
    store.setRecap(recap)
    navigate('/training/recap')  // ✅
  }

  return { endSession }
}

// ❌ WRONG
window.location.href = '/training/recap'
window.location.pathname = '/training/recap'
```

## Lazy Loading with Suspense

```typescript
// ✅ Wrap lazy routes in Suspense at the router level
function RootLayout() {
  return (
    <div>
      <Sidebar />
      <Suspense fallback={<PageSkeleton />}>
        <Outlet />
      </Suspense>
    </div>
  )
}
```

## Programmatic Navigation Patterns

```typescript
// Navigate back after destructive action
navigate(-1)

// Navigate and replace history (no back button after onboarding)
navigate('/', { replace: true })

// Navigate with state (e.g., pass data to recap without storing in global store)
navigate('/training/recap', { state: { sessionId: recap.id } })

// Read state in destination
const location = useLocation()
const { sessionId } = location.state as { sessionId: string }
```

## Rules

- **No TanStack Router, no Next.js routing.** The router is `react-router` v7.
- **All pages are lazy-loaded** via `React.lazy` + `Suspense`. No eager page imports at the router level.
- **`useNavigate` not `window.location`.** All programmatic navigation through the React Router API.
- **Guard route params.** `useParams` values can be undefined — always check before using.
- **Page components use default export.** React Router page components are the ONE exception to the no-default-exports rule.
- **Feature pages live in `features/{feature}/pages/`**, not in `app/pages/`. The router file imports from features.
