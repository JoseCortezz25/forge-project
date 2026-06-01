---
paths: src/renderer/**/*.{ts,tsx}
---

# Motion — Animation Conventions

Forge uses the `motion` library (successor to Framer Motion) for all declarative animations. Raw CSS transitions are only used for micro-interactions (hover, focus states).

## Design Tokens

```typescript
// src/renderer/lib/animation-tokens.ts
export const duration = {
  instant:  0,
  fast:     0.15,   // micro-interactions (button press, checkbox)
  normal:   0.25,   // standard transitions (panel slide, fade)
  slow:     0.4,    // complex transitions (flashcard flip, page change)
  deliberate: 0.6,  // onboarding, celebration moments
} as const

export const ease = {
  standard:   [0.4, 0.0, 0.2, 1] as const,    // Material Design standard easing
  decelerate: [0.0, 0.0, 0.2, 1] as const,    // enter: elements entering the screen
  accelerate: [0.4, 0.0, 1.0, 1] as const,    // exit: elements leaving the screen
  spring:     { type: 'spring', stiffness: 400, damping: 30 } as const,
} as const
```

## Flashcard Flip (Critical Animation)

The flashcard flip is the central UI metaphor of Forge. Must be smooth and respect reduced motion:

```typescript
import { motion } from 'motion/react'
import { duration, ease } from '@/lib/animation-tokens'

const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

function FlashCard({ card, isFlipped, onFlip }: FlashCardProps) {
  return (
    <div className="flashcard-scene" style={{ perspective: '1000px' }}>
      <motion.div
        className="flashcard-inner"
        animate={{ rotateY: isFlipped ? 180 : 0 }}
        transition={prefersReducedMotion
          ? { duration: duration.instant }
          : { duration: duration.slow, ease: ease.standard }
        }
        style={{ transformStyle: 'preserve-3d' }}
        role="button"
        tabIndex={0}
        onClick={onFlip}
        onKeyDown={e => e.key === ' ' && onFlip()}
      >
        <div className="flashcard-front" style={{ backfaceVisibility: 'hidden' }}>
          {card.front}
        </div>
        <div className="flashcard-back" style={{ backfaceVisibility: 'hidden', transform: 'rotateY(180deg)' }}>
          {card.back}
        </div>
      </motion.div>
    </div>
  )
}
```

## Page Transitions

```typescript
// src/renderer/app/page-transition.tsx
import { motion, AnimatePresence } from 'motion/react'
import { useLocation } from 'react-router'

const pageVariants = {
  initial: { opacity: 0, y: 8 },
  enter:   { opacity: 1, y: 0 },
  exit:    { opacity: 0, y: -8 },
}

export function PageTransition({ children }: { children: React.ReactNode }) {
  const location = useLocation()

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        variants={pageVariants}
        initial="initial"
        animate="enter"
        exit="exit"
        transition={{ duration: duration.normal, ease: ease.decelerate }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  )
}
```

## Exercise Answer Feedback (Correct / Incorrect)

```typescript
// ✅ Subtle shake for wrong, subtle pulse for correct — not jarring
const feedbackVariants = {
  correct: {
    scale: [1, 1.02, 1],
    transition: { duration: duration.fast }
  },
  incorrect: {
    x: [0, -6, 6, -4, 4, 0],
    transition: { duration: duration.normal }
  },
}

<motion.div
  variants={feedbackVariants}
  animate={answerResult ?? 'idle'}
>
```

## Session Recap — Entry Animation

```typescript
// Stagger children for recap stats
const containerVariants = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.08 } }
}

const itemVariants = {
  hidden:  { opacity: 0, y: 16 },
  visible: { opacity: 1, y: 0, transition: { duration: duration.normal, ease: ease.decelerate } }
}

<motion.div variants={containerVariants} initial="hidden" animate="visible">
  {stats.map(stat => (
    <motion.div key={stat.label} variants={itemVariants}>
      <StatCard {...stat} />
    </motion.div>
  ))}
</motion.div>
```

## Rules

- **Always use tokens.** Never hardcode `duration: 0.3` inline — import from `animation-tokens.ts`.
- **Always respect `prefers-reduced-motion`.** Every animation must have a `duration: 0` path.
- **No layout animations by default.** `layout` prop in Motion causes expensive layout recalculations — only use when the element physically moves position (not just fades).
- **AnimatePresence for mount/unmount.** Elements that enter/exit the DOM must be wrapped in `AnimatePresence`.
- **No animation in lists longer than 50 items.** Animating large lists blocks the main thread.
- **Import from `motion/react`, not `framer-motion`.** This project uses the `motion` package (v11+), not `framer-motion`.
