# UI Kit — Design Tokens

> **Owner:** `[UI/UX]`
>
> This is the single source of truth for all design tokens.
> Every color, font, spacing, and motion value in the codebase must trace to this file.
> No hardcoded values anywhere. When a token is missing, escalate — never invent.

---

## Color Palette

<!-- Define your color tokens here -->

| Token | Value | Usage |
|---|---|---|
| `--color-bg-primary` | `#[hex]` | Main background |
| `--color-bg-secondary` | `#[hex]` | Secondary surfaces |
| `--color-text-primary` | `#[hex]` | Body text |
| `--color-text-secondary` | `#[hex]` | Supporting text, labels |
| `--color-accent` | `#[hex]` | Primary accent / CTA |
| `--color-accent-hover` | `#[hex]` | Accent hover state |
| `--color-error` | `#[hex]` | Error states |
| `--color-success` | `#[hex]` | Success states |
| `--color-border` | `#[hex]` | Borders, dividers |

---

## Typography

| Token | Value | Usage |
|---|---|---|
| `--font-display` | `[font name]` | Headlines, hero text |
| `--font-body` | `[font name]` | Body text, UI copy |
| `--font-mono` | `[font name]` | Code, data |
| `--text-xs` | `[size/line-height]` | Fine print |
| `--text-sm` | `[size/line-height]` | Secondary labels |
| `--text-base` | `[size/line-height]` | Body text |
| `--text-lg` | `[size/line-height]` | Lead text |
| `--text-xl` | `[size/line-height]` | Small headings |
| `--text-2xl` | `[size/line-height]` | Section headings |
| `--text-3xl` | `[size/line-height]` | Page titles |

---

## Spacing

| Token | Value | Usage |
|---|---|---|
| `--space-1` | `4px` | Micro gaps |
| `--space-2` | `8px` | Tight spacing |
| `--space-3` | `12px` | Small gaps |
| `--space-4` | `16px` | Base unit |
| `--space-6` | `24px` | Component padding |
| `--space-8` | `32px` | Section gaps |
| `--space-12` | `48px` | Large gaps |
| `--space-16` | `64px` | Section spacing |

---

## Border Radius

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | `[value]` | Inputs, badges |
| `--radius-md` | `[value]` | Cards, buttons |
| `--radius-lg` | `[value]` | Modals, panels |
| `--radius-full` | `9999px` | Pills, avatars |

---

## Shadows

| Token | Value | Usage |
|---|---|---|
| `--shadow-sm` | `[value]` | Subtle elevation |
| `--shadow-md` | `[value]` | Cards, dropdowns |
| `--shadow-lg` | `[value]` | Modals, overlays |

---

## Motion

| Token | Value | Usage |
|---|---|---|
| `--duration-fast` | `100ms` | Hover state transitions |
| `--duration-base` | `200ms` | Standard transitions |
| `--duration-slow` | `400ms` | Page transitions, reveals |
| `--ease-default` | `ease-in-out` | General motion |
| `--ease-enter` | `ease-out` | Elements entering |
| `--ease-exit` | `ease-in` | Elements leaving |

**All animations must have a `prefers-reduced-motion` fallback.**

---

## Breakpoints

| Token | Value | Usage |
|---|---|---|
| `sm` | `640px` | Small devices |
| `md` | `768px` | Tablets |
| `lg` | `1024px` | Laptops |
| `xl` | `1280px` | Desktops |

Mobile-first: design for 375px, then layer up.

---

## Component Patterns

<!-- Document recurring component patterns here -->

### Buttons

| Variant | Style | When to use |
|---|---|---|
| Primary | [describe] | Main CTA |
| Secondary | [describe] | Supporting action |
| Ghost | [describe] | Low-emphasis action |
| Destructive | [describe] | Delete, remove |
