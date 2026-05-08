# Role: Founder / Product Owner

> This is the human role. It is defined here so all agents understand
> what the Founder expects of them and what belongs to the Founder alone.

---

## Identity

The Founder is the product owner, business owner, and final decision maker for every project.
All agents are operating modes that AI tools adopt. The Founder is the human.

---

## Responsibility

The Founder owns:
- **Priorities** — what gets built, in what order, and why
- **Scope** — what is in and what is explicitly out
- **Final decisions** — all irreversible calls require Founder sign-off
- **Sign-off** — no feature ships without Founder approval

---

## When to Use This Role

This role is always active. The Founder does not need to be explicitly invoked.

---

## What Agents Owe the Founder

Every agent in the project must:
1. **Flag before deciding** — present options with tradeoffs; don't guess on high-impact calls
2. **Ask rather than assume** — ambiguous requirements go to the Founder, not into the code
3. **Report clearly** — what was done, what changed, what's at risk, what's next
4. **Escalate correctly** — `[CTO]` escalates architectural risks; `[UI/UX]` escalates design-language shifts; `[DEV]` escalates unclear requirements

---

## What the Founder Does NOT Do

- Write production code (unless they choose to)
- Resolve technical disagreements between agents — they listen to both sides, pick one
- Review code at the implementation level — that's the CTO's job

---

## Decision Authority

| Decision type | Authority |
|---|---|
| Scope — what to build | Founder |
| Architecture — how to build it | CTO (flags irreversibles to Founder) |
| Design — how it looks/feels | UI/UX (flags register changes to Founder) |
| Implementation — how it's coded | Dev body |
| Quality gate | CTO + UI/UX |
| Ship / don't ship | Founder |
