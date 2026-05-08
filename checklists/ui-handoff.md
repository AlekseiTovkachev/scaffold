# Checklist: UI Handoff

> Use this when `[UI/UX]` hands a spec to `[DEV:frontend]` for implementation.
> `[UI/UX]` completes the "Before handoff" section.
> `[DEV:frontend]` completes the "Before calling it done" section.

---

## Before Handoff (owned by `[UI/UX]`)

### Spec completeness

- [ ] Component anatomy documented (structure, composition rules)
- [ ] All states specified: default, hover, focus, active, disabled, loading, error, empty
- [ ] Props documented (what `[DEV:frontend]` needs to parameterize)
- [ ] All token references named — no values invented, all trace to `UI_KIT.md`
- [ ] Copy written for all UI text, labels, error messages, empty states
- [ ] Responsive behavior defined (mobile-first, breakpoints)

### Accessibility requirements

- [ ] ARIA roles and properties specified for custom interactive elements
- [ ] Keyboard behavior defined (what keys do what)
- [ ] Focus management documented (where focus goes after interactions)
- [ ] Reduced-motion behavior specified for animations

### Handoff note

Summarize in `docs/ui/COMPONENT_SPECS.md` (or the relevant file):
- What the component does
- Key design decisions and why
- What `[DEV:frontend]` must escalate back to `[UI/UX]` if unclear

---

## Before Calling It Done (owned by `[DEV:frontend]`)

### Implementation

- [ ] Spec read fully before starting
- [ ] All states implemented — nothing skipped
- [ ] All token values used — no hardcoded hex, font, or spacing
- [ ] Responsive behavior implemented correctly
- [ ] Copy matches spec exactly — no improvised strings

### Verification

- [ ] Visually compared against spec at mobile (375px)
- [ ] Visually compared against spec at desktop
- [ ] All interactive states reachable in the browser
- [ ] `prefers-reduced-motion` tested (CSS `@media` or browser preference toggle)
- [ ] Keyboard navigation tested
- [ ] Focus states visible

### Ready for design review

- [ ] Screenshots captured and saved to `tests/screenshots/`
- [ ] `[UI/UX]` notified to run Good/Bad/Ugly review
