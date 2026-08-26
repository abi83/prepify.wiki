---
status: implemented
decided: 2026-08-26
decision: "Keep CSS Modules; adopt unstyled Radix UI primitives for interactive components, styled with the existing CSS Modules convention"
related_issues: [76, 54, 46]
---

# ADR: Styling & UI Framework Approach

**Status:** Implemented
**Related:** [[Architecture]] · GitHub #76 (this spike) · follow-up from #54 (Next.js migration) · part of #46

## Context

The Next.js migration (#54) kept the existing CSS Modules approach as-is to stay in scope. Before finalizing Next.js coding guidelines or doing further UI work, this ADR records an explicit decision on styling and component strategy.

Project characteristics that shape this decision:
- **Small team** — effectively a solo side project.
- **Showcase-quality codebase** — the project is publicly visible (e.g. shared on LinkedIn), so code quality and polish matter, but that cuts both ways: a well-reasoned "no change" is as much a showcase signal as an adopted trend.
- **No complex design system yet** — 15 `*.module.css` files across `src/screens/` and `src/components/`, all hand-rolled, no shared `Button`/`Input`/primitives layer.
- **No UI or headless-component library today** — components like [[ShareModal]] and `UploadModal` are custom-built from scratch, including their own modal/overlay behavior.
- Explicit constraint from the project owner: **no migration for migration's sake** — any change needs measurable value, not just alignment with current trends.

## Options Considered

### Styling: CSS Modules (status quo) vs Tailwind CSS

| | |
|---|---|
| Current state | 15 CSS Module files, all working, scoped per component by Next.js out of the box — zero extra config. |
| Migration cost | Rewriting 15 files' worth of hand-written CSS into utility classes, plus retraining muscle memory, for a codebase small enough that this is a real, bounded but non-trivial chunk of work. |
| Bundle size / performance | Negligible difference at this scale — both produce small, cache-friendly CSS. Not a deciding factor here. |
| Developer experience | CSS Modules: context-switch between component and `.module.css` file, but markup stays clean and the design vocabulary (real CSS) is unrestricted. Tailwind: no file-switching, but long utility-class strings in JSX, and a learning curve if not already fluent in it. |
| AI-tooling fit | Tailwind is the default output of most AI code generators and is better represented in LLM training data, so AI-assisted edits tend to be more consistent in Tailwind. A real but secondary factor — this project's UI surface is small enough that this isn't a bottleneck today. |
| Ecosystem | Tailwind is the majority choice for new Next.js projects in 2026 and is what `shadcn/ui` and similar libraries assume by default. |

### Components: hand-rolled (status quo) vs headless primitives (Radix UI) vs shadcn/ui

| | |
|---|---|
| Hand-rolled (current) | Full control, zero dependencies — but real gaps exist today. [[ShareModal]] has no focus trap, no Escape-to-close, no `role="dialog"`/`aria-modal`, and no focus return on close. Reimplementing correct accessibility behavior for every interactive component (modals, dropdowns, selects) is a real, recurring cost, not a one-off. |
| Radix UI (headless primitives) | Unstyled, accessible primitives (Dialog, Dropdown, Select, etc.) — handles focus management, keyboard nav, and ARIA correctly, ships no CSS or opinionated markup. Installed as plain npm packages and styled however the project already styles things — a direct fit for keeping CSS Modules while fixing the accessibility gap. |
| shadcn/ui | Radix (or Base UI) primitives pre-styled with Tailwind, distributed as copy-in component source rather than a dependency. Excellent bootstrap speed, but its styling layer assumes Tailwind — adopting it without adopting Tailwind means fighting the tool rather than benefiting from it. |

## Decision

**Keep CSS Modules.** No measurable value case for rewriting 15 already-working stylesheets to Tailwind at this project's current size — the commonly-cited advantages (bundle size, AI-generation consistency) aren't bottlenecks here today, and the project owner was explicit that trend-alignment alone isn't sufficient reason to migrate. Revisit if/when the component surface grows enough that hand-written CSS duplication becomes a real maintenance cost, or if heavy reliance on AI-generated Tailwind elsewhere in the ecosystem starts to matter for this project specifically.

**Adopt Radix UI's unstyled primitives** for interactive components — starting with dialogs/modals — styled through the existing CSS Modules convention. This is chosen over `shadcn/ui` specifically because `shadcn/ui`'s value proposition (fast, pre-styled bootstrap) is built on Tailwind, and pairing it with CSS Modules would mean discarding most of what it offers while still taking on a Tailwind-shaped dependency. Radix alone gives the actual measurable value here — correct accessibility behavior — without forcing a styling-system change.

Reasoning against the "no migration without measurable value" constraint:
1. **CSS Modules → Tailwind** has no concrete, present cost in this codebase that Tailwind would fix — it's a lateral move, not an improvement, at this project's current scale.
2. **Hand-rolled → Radix primitives** has a concrete, present cost today: [[ShareModal]]'s modal is missing standard accessibility behavior (focus trap, Escape handling, ARIA role, focus return). That's a real bug class, not a hypothetical one, and Radix is a targeted fix for it rather than a wholesale rewrite.

## Consequences

- New interactive components (modals, dropdowns, comboboxes) should be built on Radix UI primitives rather than hand-rolled from scratch; style them with a `*.module.css` file per the existing convention.
- Existing hand-rolled modals ([[ShareModal]], `UploadModal`) are not required to migrate immediately — this ADR unblocks incremental migration as those components are touched for other reasons, rather than mandating a dedicated rewrite pass.
- No `Button`/`Input`/shared-primitives layer is introduced by this ADR alone; if one becomes worth building, it should wrap Radix primitives where an interactive/accessible primitive exists (e.g. building on Radix's `Dialog`), and stay hand-rolled CSS Modules for purely visual elements.
- This decision is revisitable, not permanent — it reflects the project's current size. A future ADR should reopen the Tailwind question if the component count or AI-generated-UI workflow changes the calculus above.

## Sources / further reading

Researched in August 2026: comparative analysis of Tailwind vs CSS Modules tradeoffs (bundle size, DX, AI-tooling fit) and Radix UI vs shadcn/ui vs hand-rolled components for small Next.js projects, cross-referenced against this repo's actual CSS Module usage (`src/screens/`, `src/components/`) and a concrete accessibility gap found in `ShareModal.tsx`. As with the Hosting ADR, ecosystem framing shifts quickly — re-verify before treating "majority choice" claims as settled fact.
