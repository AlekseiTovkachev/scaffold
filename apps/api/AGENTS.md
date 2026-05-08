# API / Backend — Local Agent Rules

> **Scope:** Backend/API layer only.
> **Authority:** Root `AGENTS.md` applies first. This file adds backend-specific rules.
>
> Reading order: Root `AGENTS.md` → Root `CONTEXT.md` → this file.

---

## Ownership

`[DEV:backend]` owns everything under `apps/api/`:
- API routes and controllers
- Business logic and services
- Data access layer
- AI integrations
- Auth middleware

---

## Backend Rules

- **Validate all external input** — never trust data that crosses the system boundary.
- **No credentials in code** — API keys, secrets, and connection strings in environment variables only.
- **No sensitive data in logs** — sanitize before logging; no user PII, no API keys, no stack traces.
- **Error handling** — catch errors at the boundary; return structured error responses; never expose internal details.
- **Auth server-side** — protected routes validated on the server, not just the client.
- **Parameterize queries** — no string interpolation with user data in DB queries.
- **Schema changes are irreversible** — flag to CTO before running any migration.

---

## API Contract

- Document all API contracts in sprint specs (`docs/sprints/sprint_NN/dev_todo.md`) before implementation.
- `[DEV:frontend]` builds against the documented contract; don't change the contract mid-sprint without flagging.
- Use consistent error response shapes across all routes.

---

## Stack-Specific Notes

<!-- Fill in after Sprint 0 stack decision -->

- **Runtime:** [e.g. Node.js / Python / Go]
- **Framework:** [e.g. Express / FastAPI / Next.js API routes]
- **Database:** [e.g. PostgreSQL via Prisma]
- **Auth:** [e.g. Auth.js / JWT / session-based]
- **AI integration:** [e.g. Anthropic SDK / OpenAI SDK]

---

## What NOT to Do

- Don't add backend dependencies without flagging to `[CTO]`
- Don't change DB schema without CTO sign-off (irreversible)
- Don't change external API integrations without CTO sign-off (irreversible)
- Don't expose internal error details in API responses
- Don't write to files outside the designated upload directory
