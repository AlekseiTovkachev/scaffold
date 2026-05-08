# Web App — Local Agent Rules

> **Scope:** Frontend web application only.
> **Authority:** Root `AGENTS.md` applies first. This file adds frontend-specific rules.
>
> Reading order: Root `AGENTS.md` → Root `CONTEXT.md` → this file → relevant `docs/ui/` files.

---

## Ownership

`[DEV:frontend]` owns everything under `apps/web/`:
- Pages and layouts
- UI components
- Client-side state and hooks
- Styles and design token implementation

`[UI/UX]` owns the design specs in `docs/ui/`. `[DEV:frontend]` implements them.

---

## Frontend Rules

- Every value (color, font, spacing, shadow) traces to `docs/ui/UI_KIT.md`. No hardcoded values.
- Every component implements all states: default, hover, focus, active, disabled, loading, error, empty.
- Mobile-first: 375px before desktop.
- Accessibility floors: contrast, focus rings, keyboard nav, reduced-motion, 44px tap targets — non-negotiable.
- Components talk to the backend through the API layer, not through internal service imports.
- No direct DB access from the frontend.

---

## Stack-Specific Notes

<!-- Fill in after Sprint 0 stack decision -->

- **Framework:** [e.g. Next.js 15 / React / Vue]
- **Styling:** [e.g. Tailwind CSS — classes map to UI kit tokens]
- **State:** [e.g. Zustand / React Query / Server Components]
- **Testing:** [e.g. Vitest for units, Playwright for E2E]

---

## What NOT to Do

- Don't invent design values — ask `[UI/UX]`
- Don't hardcode strings that belong in the design system (copy, labels, error messages)
- Don't make API calls directly from components without going through the data layer
- Don't add frontend dependencies without flagging to `[CTO]`
