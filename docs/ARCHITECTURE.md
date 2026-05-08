# Architecture

> **Owner:** `[CTO]`
> **Last updated:** [DATE]
> Update this file when the system shape changes. Never let it drift silently.

---

## System Overview

[One paragraph describing what this system is and how its major parts relate.]

---

## Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | [e.g. Next.js 15] | [reason] |
| Backend | [e.g. Next.js API routes] | [reason] |
| Database | [e.g. PostgreSQL via Prisma] | [reason] |
| AI | [e.g. Anthropic Claude] | [reason] |
| Auth | [e.g. Auth.js] | [reason] |
| Testing | [e.g. Vitest + Playwright] | [reason] |
| Deployment | [e.g. Vercel] | [reason] |

---

## Folder Structure

```
[project-root]/
├── [describe top-level folders and their purpose]
│   ├── [subfolder] — [purpose]
│   └── [subfolder] — [purpose]
└── [describe more top-level folders]
```

---

## Module Boundaries

Agents respect these boundaries and do not cross them via internal paths.

| Module | Public interface | Owns |
|---|---|---|
| [Module A] | `[path/index.*]` | [what it owns] |
| [Module B] | `[path/index.*]` | [what it owns] |

---

## Data Model

[Describe the core entities and their relationships. Can be prose or a table.]

| Entity | Key fields | Relationships |
|---|---|---|
| [Entity] | [fields] | [relationships] |

---

## Key Patterns

- **[Pattern name]:** [What it is and why we use it]
- **[Pattern name]:** [What it is and why we use it]

---

## What We Deliberately Chose Not To Do

[Explicitly name architectural choices that were considered and rejected, with reasons.]

- Not [X] because [reason]
- Not [Y] because [reason]

---

## Known Constraints

- [Constraint and its source]
- [Constraint and its source]
