---
status: implemented
decided: 2026-08-26
decision: "Target state: Tailwind CSS + shadcn/ui (Radix-based). Existing code migrates opportunistically against a written guideline, not in one dedicated rewrite."
related_issues: [76, 117, 118, 54, 46]
---

# ADR: Styling & UI Framework Approach

**Status:** Implemented
**Related:** [[Architecture]] · [[Contributing-UI-Guidelines]] · GitHub #76 (this spike) · #117 (foundation) · #118 (compliance) · follow-up from #54 (Next.js migration) · part of #46

## Context

The Next.js migration (#54) kept the existing CSS Modules approach as-is to stay in scope. Before finalizing Next.js coding guidelines or doing further UI work, this ADR records an explicit decision on styling and component strategy.

Project characteristics that shape this decision:
- **Small team & project today but expected to grow.** The project owner's call: define the target state and land the shared-primitives foundation now, while the surface is still 15 CSS Module files and no shared primitives, rather than letting more ad-hoc UI accrete first and making the eventual convergence more expensive.
- **Showcase-quality codebase** — the project is publicly visible (e.g. shared on LinkedIn), so code quality and polish matter.
- **No complex design system yet** — 15 `*.module.css` files across `src/screens/` and `src/components/`, all hand-rolled, no shared `Button`/`Input`/primitives layer.
- **No UI or headless-component library today** — components like `ShareModal` and `UploadModal` are custom-built from scratch, including their own modal/overlay behavior.
- The project owner wants an explicit **target state**, not just a per-change judgment call, so that ongoing and new work has one clear direction to build toward instead of a mixed CSS-Modules/ad-hoc-primitives state accreting further. A written guideline is the deliverable, not a mandate to rewrite everything in one pass.

## Options Considered

### Styling: CSS Modules (status quo) vs Tailwind CSS

| | |
|---|---|
| Current state | 15 CSS Module files, all working, scoped per component by Next.js out of the box — zero extra config. |
| Migration cost | Rewriting 15 files' worth of hand-written CSS into utility classes, plus retraining muscle memory — a real, bounded chunk of work, and the smallest it will ever be. |
| Bundle size / performance | Negligible difference at this scale either way — not a deciding factor. |
| Developer experience | CSS Modules: context-switch between component and `.module.css` file, but markup stays clean. Tailwind: no file-switching, styles live next to markup, at the cost of longer class strings in JSX. |
| AI-tooling fit | Tailwind is the default output of most AI code generators and is better represented in LLM training data, so AI-assisted edits are more consistent in Tailwind — increasingly relevant as more of the codebase is written with agent assistance. |
| Ecosystem | Tailwind is the majority choice for new Next.js projects in 2026 and is the default styling layer for `shadcn/ui` and similar component collections. |

### Components: hand-rolled (status quo) vs headless primitives (Radix UI) vs shadcn/ui

| | |
|---|---|
| Hand-rolled (current) | Full control, zero dependencies — but real gaps exist today. `ShareModal` has no focus trap, no Escape-to-close, no `role="dialog"`/`aria-modal`, and no focus return on close. Reimplementing correct accessibility behavior for every interactive component (modals, dropdowns, selects) is a real, recurring cost, and there is still no shared `Button`/`Input` layer, so every screen re-solves the same visual decisions independently. |
| Radix UI (headless primitives, unstyled) | Accessible primitives with no styling opinion — a valid pairing with CSS Modules, but building a full `Button`/`Input`/`Select`/`Dialog` primitives layer by hand on top of it is slow: every primitive needs its own hand-written stylesheet and variant system from scratch. |
| shadcn/ui | Radix-based primitives, pre-styled with Tailwind, distributed as copy-in component source (not a dependency — the code lands in the repo and is fully editable). Gives a real `Button`/`Input`/`Dialog`/etc. component set immediately, at the cost of assuming Tailwind as the styling layer. |

## Decision

**Target state: Tailwind CSS + shadcn/ui**, with shadcn's copy-in components (built on Radix UI) as the project's shared primitives layer (`Button`, `Input`, `Select`, `Dialog`, etc.). This is the fastest path to an actual component library as the app grows, versus hand-styling each Radix primitive one at a time.

**Land the foundation now, migrate the rest opportunistically against a written guideline.** #117 installs Tailwind + shadcn/ui and pilots the pattern on `ShareModal` (the concrete accessibility gap this ADR calls out). #118 brings the remaining CSS Modules and hand-rolled components into compliance with [[Contributing-UI-Guidelines]], scoped as "match the guideline," not a prescribed file-by-file rewrite.

Reasoning:
1. **Tailwind over CSS Modules** — no longer a "no measurable value" question once a shared component library is the goal: shadcn/ui's speed and ecosystem support are built on Tailwind, and fighting that pairing (Radix + CSS Modules, hand-styled) is strictly slower to reach the same destination.
2. **shadcn/ui over bare Radix** — gives real `Button`/`Input`/etc. components on day one, fully owned (copied into the repo, not a black-box dependency), fixing both the missing-primitives gap and the accessibility gaps in components like `ShareModal` in one motion.
3. **Foundation first, compliance second** — the tooling and first primitives (#117) have to exist before anything else can be migrated onto them (#118). Splitting them keeps the pilot small and reviewable instead of one large rewrite.

## Consequences

- All new UI work targets Tailwind + shadcn/ui components going forward — no new `*.module.css` files, no new hand-rolled interactive components.
- Existing CSS Modules and hand-rolled components (`ShareModal`, `UploadModal`, and the rest of the 15 `*.module.css` files) migrate to the target state via #117 (foundation + pilot) and #118 (the rest, against the guideline).
- [[Contributing-UI-Guidelines]] records when to use a shadcn primitive vs. custom composition, Tailwind usage conventions, and how design tokens (color, spacing, typography) are defined. This is the coding-guidelines follow-up this ADR was scoped to unblock.
- CLAUDE.md's tech stack listing should be updated from "CSS Modules" to "Tailwind CSS + shadcn/ui" once the foundation and compliance follow-up tickets land.

## Sources / further reading

Researched in August 2026: comparative analysis of Tailwind vs CSS Modules tradeoffs (bundle size, DX, AI-tooling fit) and Radix UI vs shadcn/ui vs hand-rolled components for small Next.js projects, cross-referenced against this repo's actual CSS Module usage (`src/screens/`, `src/components/`) and a concrete accessibility gap found in `ShareModal.tsx`. As with the Hosting ADR, ecosystem framing shifts quickly — re-verify before treating "majority choice" claims as settled fact.
