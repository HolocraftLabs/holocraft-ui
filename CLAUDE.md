# CLAUDE.md — holocraft-ui

This repository is the **shared design system** for the Holocraft studio.

## Role

`holocraft-ui` provides reusable UI components, design tokens, motion systems, and interaction patterns that are consumed by all frontend apps across HolocraftLabs.

## Planned structure

```
holocraft-ui/
├── components/         UI primitives and composed components
├── tokens/             Design tokens (colors, spacing, typography, shadows)
├── motion/             Animation presets and transition systems
├── themes/             Light/dark theme definitions
└── utils/              Shared frontend utilities
```

## Stack

- TypeScript (strict)
- React 19
- Tailwind CSS v4
- Framer Motion

## Design language

Interfaces must feel: **futuristic, minimal, cinematic, premium, fluid**

Avoid: generic SaaS layouts, overused gradients, random animations, excessive glassmorphism.

## Engineering rules

Read `holocraft-core/standards/` before writing any component. Key rules:
- Small, focused, reusable components
- Isolated logic — no prop drilling
- Motion is functional, not decorative
- Every component must support responsive from 320px → 4K

## Git

- Branch: `main` only
- Remote: `git@github.com:HolocraftLabs/holocraft-ui.git`
