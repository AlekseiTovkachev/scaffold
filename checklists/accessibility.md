# Checklist: Accessibility

> Run this for every UI change before declaring it done.
> Failing any item marked 🔴 blocks shipping.

---

## Color & Contrast

- [ ] 🔴 Body text contrast ≥ 4.5:1 against background
- [ ] 🔴 Large text (≥18pt or ≥14pt bold) contrast ≥ 3:1
- [ ] 🔴 Interactive element states distinguishable without color alone
- [ ] Information is not conveyed by color alone (icons, labels, patterns as backup)

## Focus Management

- [ ] 🔴 Every interactive element has a visible focus indicator
- [ ] 🔴 Focus order is logical (matches visual reading order)
- [ ] Modal/drawer/dialog traps focus correctly while open
- [ ] Focus returns to trigger element after modal closes
- [ ] Skip-to-content link present on pages with navigation

## Keyboard Navigation

- [ ] 🔴 All interactive elements reachable by keyboard (Tab, Shift+Tab)
- [ ] 🔴 All interactive elements operable by keyboard (Enter, Space, Arrow keys as appropriate)
- [ ] No keyboard traps (except intentional focus traps in modals)
- [ ] Custom components follow ARIA patterns (e.g., listbox, combobox, dialog)

## Touch Targets

- [ ] 🔴 All tap/click targets ≥ 44×44px on mobile
- [ ] Sufficient spacing between targets to prevent mis-taps

## Motion & Animation

- [ ] 🔴 All animations have a `prefers-reduced-motion` fallback
- [ ] Animations don't auto-play for more than 5 seconds (or have a pause control)
- [ ] No flashing content (potential seizure trigger)

## Semantic HTML & ARIA

- [ ] Headings are hierarchical (h1 → h2 → h3, no skipped levels)
- [ ] Images have descriptive `alt` text (or `alt=""` for decorative)
- [ ] Form inputs have associated labels
- [ ] Error messages are programmatically associated with their inputs (`aria-describedby`)
- [ ] Status messages use `aria-live` appropriately
- [ ] Interactive non-button elements have correct ARIA roles

## Forms

- [ ] Required fields indicated (not just with color)
- [ ] Validation errors are clear, specific, and associated with the input
- [ ] Error messages suggest how to fix the issue

## Screen Reader

- [ ] Page has a meaningful `<title>`
- [ ] Decorative images are hidden from screen readers (`aria-hidden="true"` or `alt=""`)
- [ ] Dynamic content changes announced appropriately (`aria-live`)
