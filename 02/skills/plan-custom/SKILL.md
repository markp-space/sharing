---
name: plan-custom
description: Use this skill when the user asks for a detailed implementation plan or runs the dedicated planning mode.
---

# Plan Custom

## Goal

Write a `plan.md` detailed enough that a fresh AI agent, or you six months later, can read it and execute the logic from start to finish without asking the user again about anything already decided.

## Overall flow

```
[1. Gather context] → [2. Map] → [3. Write the plan] → [4. Ask for approval] → [5. Create ADRs on approval]
```

This flow **runs in order**. Do not skip a step.

---

## Step 1 — Gather context

Before writing a word of the plan, read every source below. If one is missing, stop and ask the user.

### 1A. Read the task input
- `new_task.md` (when present) — the original request
- `discuss*.md` (when present) — the decisions already taken
- The user's current message

### 1B. Read the project context
- **AGENTS.md** at the project root — tech stack, operational commands, workflow constraints, self-healing rules
- **CLAUDE.md** at the project root (when present) — extra instructions
- **README.md** (when present)

If there is no AGENTS.md, ask the user: "Does this project have an AGENTS.md? Give me the path."

### 1C. Load the skills that fit
Depending on the task, load the matching skill:
- `collect-context-general` — reads `AGENTS.md` and `docs/general/` first
- `discuss-custom` — when the request is not clear yet and a discussion is needed
- Any other skill that fits

### 1D. Identify the affected project(s) and read their docs

The original setup has three separate repos:

| Project | Location | Tech | What it is |
| ---------- | ------------------- | --------------- | ------------------------------------ |
| **Backend** | `<backend-repo>/` | Python FastAPI | sample domain service, database, APIs |
| **FE customer** | `<fe-customer-repo>/` | React + Vite | customer frontend (upload documents, manage) |
| **FE ops** | `<fe-ops-repo>/` | React + Vite | ops frontend (internal admin) |

A task may touch one, two or all three. Decide that first.

**Once you know the affected projects, read these docs in priority order:**

#### Mandatory (every affected project)

| Order | Doc | Purpose |
|---|---|---|
| 1 | `AGENTS.md` (project root) | tech stack, operational commands (`pnpm dev`, `pnpm build`, `pnpm test`...), workflow constraints, self-healing rules |
| 2 | `docs/general/SYSTEM_CONTEXT.md` | scope, goals, system boundaries, invariants |
| 3 | `docs/backend/ARCHITECTURE.md` | project structure, directory layout, design patterns (FSD / Clean Architecture) |
| 4 | `docs/general/DOMAIN_REFERENCE.md` | business logic, terminology, business rules |
| 5 | `docs/backend/CODING_RULES.md` | coding conventions: type hints (Python), strict mode (TS), naming, error handling |
| 6 | `docs/testing/TESTING_GUIDE.md` | how to write tests, the runner, the coverage required |
| 7 | `docs/backend/BOUNDARIES.md` | always / ask first / never rules |

#### Per project

| If affected | Read also | Why |
|---|---|---|
| **Backend** | `docs/backend/DATABASE_CODING_RULES.md` | naming for FKs, indexes, constraints, Alembic migration rules |
| **FE customer** | `DESIGN_SYSTEM.md` (project root) | design tokens: colours, radius, button styles, form patterns, layout rules |
| **FE ops** | `docs/DESIGN/DESIGN.md` | the same tokens, in YAML frontmatter |
| **Backend** | `docs/backend/WORKFLOW_GUIDE.md` | agent workflow and process guide, when present |

#### Read when needed (depending on the task)

| When the task involves | Read |
|---|---|
| an API change | `docs/flows/` (the flow docs), the API contract in the vault when there is one |
| a DB change | the DB schema docs, the migration files |
| architecture | `<vault>/<adr-dir>/` |
| a UI component | the design system of that project |
| auth | `docs/flows/AUTH_FLOW.md` (backend), `docs/FE_AUTH_FLOW.md` (FE ops) |

#### Practice

- If it is not clear which project is affected, ask the user.
- Do not read everything. Read the docs of the affected project(s) only.
- If the task changes vault docs, read the matching vault docs too (see the vault's `AGENTS.md`).

### 1E. Read the related source code
Read the files the change touches, to learn the current code:
- the current routes, components, services and models
- especially the files that will be edited — read them before writing the plan, so the plan matches the real structure and conventions

---

## Step 2 — Architecture and mapping

Decide exactly:

### 2A. The files the change touches
A concrete list:
- the path from the project root
- the class, function or component name
- a line reference when useful
- a label: 🟢 new / 🟡 changed / 🔴 deleted

### 2B. Data flow
- input → processing → output
- the services and API calls involved
- the error paths

### 2C. Convention constraints

#### Input
For each affected project, read its convention files:

| Project | Convention files |
|---|---|
| **Backend** | `docs/backend/CODING_RULES.md`, `docs/backend/DATABASE_CODING_RULES.md` |
| **FE customer** | `docs/CODING_RULES.md` (customer frontend repo), `DESIGN_SYSTEM.md` (project root) |
| **FE ops** | `docs/CODING_RULES.md` (ops frontend repo), `docs/DESIGN/DESIGN.md` |

#### What the plan must contain

Do not just point at the convention. The plan **uses the convention in the design itself**:

| Wrong | Right |
|---|---|
| `FK follows DATABASE_CODING_RULES.md` | `FK: fk_items_owners` |
| `Button per DESIGN_SYSTEM.md` | `variant="destructive"` (Delete), `variant="outline"` (Cancel) |
| `Form validated per CODING_RULES.md` | `zod schema with refine()` |

When a convention fixes a concrete pattern (FK name, index, button variant, error shape), write that pattern down. The reader of the plan should not have to look it up.

### 2D. Related documents
- Is there an ADR that affects this decision?
- Is there a flow doc that must be updated after the code?
- Is there an API contract or DB schema to change?
- Is there an `_Index.md` to update?

### 2E. Boundaries check
- Read `docs/backend/BOUNDARIES.md` — find the items that touch this task
- **Always**: what happens automatically (generate docs? update the timestamp?)
- **Ask first**: does anything need the user? (a new dependency? a schema change? a breaking change?)
- **Never**: is any rule broken? (committing a secret? skipping a test? pushing to main?)

---

## Step 3 — Write the plan

Write `plan.md` at the project root, in this shape:

### 3.1 File structure (template)

See [plan-template.md](plan-template.md). Write `plan.md` in that shape.

### 3.2 How to write it

1. **Concrete to the word**: no "similar to", "see the code", "as before". When a reference is needed, write file:line.
2. **Path from the root**: always from the project root (for example `src/features/items/components/ItemList.tsx`, not `./components/ItemList.tsx`).
3. **Exact names**: use the function, class and component names from the codebase, do not rename them in the plan.
4. **AFK over HITL**: design the slices so the agent can do as much as possible alone. Human input only for decisions that truly need one.
5. **Estimate each slice**: if a slice is too big (over an hour of code), cut it smaller.

---

## Step 4 — Ask for approval

When `plan.md` is written, say exactly one sentence:

> The plan is in `plan.md`. Please review it and approve before I start coding.

**Do not code until the user says "ok", "approve" or "go".**

---

## Step 5 — Create the ADRs (after approval)

When the user approves, check **Section 8 (ADR Candidates)**:

- For each candidate that meets all three criteria (hard to reverse, surprising, a trade-off), write an ADR file.
- Format:
  ```markdown
  ---
  status: accepted
  tags: [adr, architecture]
  project: [project name]
  review_date: YYYY-MM-DD
  ---

  # [short title]

  [Context → Decision → Rationale — one to three sentences]
  ```
- Number it: scan `<vault>/<adr-dir>/`, take the highest number, add one.
- Update the ADR `_Index.md` when needed (skip it when the list is a Dataview query).

---

## Quality checklist (self-check before handing over the plan)

Before saying "The plan is ready", check:

- [ ] The affected project(s) are right (backend / FE customer / FE ops)? (Step 1D)
- [ ] `AGENTS.md` + `SYSTEM_CONTEXT.md` + `CODING_RULES.md` read for each affected project? (Step 1D)
- [ ] If the backend is affected, `DATABASE_CODING_RULES.md` read? If a frontend is affected, the design system read? (Step 1D)
- [ ] The conventions come from the right project — no backend convention applied to a frontend, or the reverse? (Step 3)
- [ ] Every path in the plan is from the root, nothing vague? (Step 4)
- [ ] Every slice can be demonstrated, none is too big? (Step 4)
- [ ] The verify steps (linter, typecheck, test) are listed for each project? (Section 6)
- [ ] If the task touches docs, is there a "Docs Update" slice? (Section 5)
- [ ] Were the ADR candidates considered carefully? (Section 8)
- [ ] Are rollback and self-healing covered? (Sections 6 and 7)
- [ ] Is there an input-normalisation strategy for every string comparison and dedup? (Section 4)
- [ ] Was the async state consistency reviewed? Snapshot before await? A lock for a batch operation? (Section 4)

---

## Handling problems

### When a verify step fails during execution
1. Read the error log, find the root cause.
2. Fix it. If the fix does not change the plan, continue.
3. If the fix changes the scope or the structure, update `plan.md` and tell the user.

### When context turns out to be missing
1. Stop. Read the docs or the source you need.
2. If it is still unclear, ask the user. Do not guess.

### When the user says "this plan is missing something / wrong"
1. Do not argue. Ask which part.
2. Change the plan from the feedback.
3. Present it again.

---

## Constraints

- **No code** until the user approves the plan.
- **No commit or push** until the user asks.
- **No change** to an approved plan without telling the user, except an obvious error found during execution (a typo, an obvious logic mistake).
- If execution shows the plan must change → stop, report, wait for the user.
