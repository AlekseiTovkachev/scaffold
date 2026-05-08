# Workflow: UI

> **When to use:** Any work that involves the visual layer — components, layouts,
> design tokens, animations, or states. Covers both design-side (`[UI/UX]`) and
> implementation-side (`[DEV:frontend]`) responsibilities.

---

## Rules

- Design and implementation are separate steps, owned by separate roles.
- `[UI/UX]` specs; `[DEV:frontend]` implements. They do not swap.
- No hardcoded hex, font, or spacing — every value traces to `docs/ui/UI_KIT.md`.
- Every new component has all states: default, hover, focus, active, disabled, loading, error. Missing states are 🔴 blocking.
- Mobile-first: every layout works at 375px before desktop.
- Accessibility is structural: contrast ≥4.5:1, focus rings, keyboard nav, `prefers-reduced-motion`, 44px tap targets.
- `[UI/UX]` review is a quality gate before the Founder sees UI work as "done."

---

## Process

### Phase 1 — UI Spec (owned by `[UI/UX]`)

**Trigger:** CTO adds a UI task to the sprint.

1. **Read the design system**
   - `docs/ui/REGISTER.md` — the design language and its rules
   - `docs/ui/UI_KIT.md` — all tokens
   - `docs/ui/COMPONENT_SPECS.md` — existing components
   - `docs/ui/PAGE_LAYOUTS.md` — page composition
   - `docs/ui/STATES.md` — empty/loading/error states

2. **Write or update the spec**
   - Component anatomy: structure, variants, composition rules
   - States: default, hover, focus, active, disabled, loading, error, empty
   - Props: what `[DEV:frontend]` needs to implement it
   - Accessibility requirements: ARIA roles, keyboard behavior, focus management
   - Copy: exact strings for labels, errors, empty states (no improvising)
   - Token references: which kit values apply — never invent new ones

3. **Escalate before starting if:**
   - The register hasn't been confirmed for this project
   - A new token type is needed (not just a new value)
   - A design rule conflicts with an architectural constraint
   - The component requires a structural design decision

**Output:** Updated or new file in `docs/ui/` (typically `COMPONENT_SPECS.md` or `STATES.md`).

---

### Phase 2 — Implementation (owned by `[DEV:frontend]`)

**Trigger:** Spec is complete and in `docs/ui/`.

1. **Read the spec** — fully, before writing a line.
2. **Implement against tokens** — pull every value from the kit, never hardcode.
3. **Implement all states** — no partial implementations.
4. **Accessibility first** — not an afterthought.
5. **Test** — visual output must match the spec; write E2E or screenshot tests.

**When to escalate to `[UI/UX]`:**
- A spec is missing or ambiguous
- A token value seems wrong or absent
- A new error state appears that `STATES.md` doesn't cover
- A design rule and a technical constraint conflict

---

### Phase 3 — Design Review (owned by `[UI/UX]`)

**Trigger:** `[DEV:frontend]` declares implementation done.

Use the Good/Bad/Ugly format (see `workflows/review.md`).

**Quality checks:**
- Token compliance: every value traces to the kit ☑ / ☒
- Silhouette test: does the layout read at reduced detail? ☑ / ☒
- Visual verification: browser-tested ☑ / code-reviewed only ⚠️ / not verified ☒
- Reduced-motion fallback: ☑ / ☒ / N/A
- Accessibility floor: contrast, focus, keyboard, tap targets ☑ / ⚠️ / ☒ (blocking)
- All states present: default, hover, focus, active, disabled, loading, error ☑ / ☒

---

## Expected Output per Phase

| Phase | Owner | Output |
|---|---|---|
| UI Spec | `[UI/UX]` | Updated `docs/ui/` file with component spec, states, copy, token refs |
| Implementation | `[DEV:frontend]` | Implemented component/page with tests |
| Design Review | `[UI/UX]` | Good/Bad/Ugly review; list of P0/P1/P2 issues |

---

## What NOT to Do

- Don't implement without a spec — ask `[UI/UX]`.
- Don't invent tokens — escalate the gap.
- Don't hardcode values — always use tokens.
- Don't ship without `[UI/UX]` review.
- Don't treat empty/error states as optional — they're first-class screens.
- Don't skip reduced-motion fallbacks for animations.
