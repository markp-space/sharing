---
name: plan-custom
description: Use this skill when the user asks to create a detailed implementation plan or run the dedicated planning mode.
---

# Plan Custom

## Goal

Produce a `plan.md` so detailed that a fresh AI agent — or you, weeks later — can read it and execute the whole task without asking again about anything that was already decided.

## Overall flow

```
[1. Gather context] → [2. Map] → [3. Write the plan] → [4. Submit for review] → [5. Create ADRs on approval]
```

These steps **must run in order**. No skipping.

---

## Step 1 — Gather context

Before writing a single word of the plan, read every source below. If one is missing, stop and ask the user.

### 1A. Read the task input
- `new_task.md` (if present) — the original request
- `discuss*.md` (if present) — decisions already made in discussion
- The user's current message

### 1B. Read the project context
- **`AGENTS.md`** at the project root — tech stack, operational commands, workflow constraints, self-healing rules
- Same file, or `CLAUDE.md` in older repos — instructions written for the AI
- **`README.md`** (if present)

If there is no `AGENTS.md`, ask the user: "Does this project have an `AGENTS.md`? Give me the path."

### 1C. Load the supporting skills that fit
Based on the nature of the task, load the matching skill:
- `collect-context` — if the project has docs that must be read first
- `discuss-custom` — if the request is still ambiguous and needs a discussion before it can be decided
- Any other skill that clearly fits

### 1D. Identify the affected project(s) and read their docs

A system can span several repos. Fill in your own below:

| Project    | Location            | Tech     | What it is                       |
| ---------- | ------------------- | -------- | -------------------------------- |
| **BE**     | `<be-repo>/`        | Backend  | Backend, database, APIs          |
| **FE (customer)** | `<fe-repo>/` | Frontend | Frontend for end users           |
| **FE (ops)** | `<fe-ops-repo>/`  | Frontend | Frontend for internal operations |

A task can touch one, two or all three. Work that out first.

**Once you know which projects are affected, read these docs in priority order:**

#### Required (read for every affected project)

| Order | Doc | What it gives you |
|---|---|---|
| 1 | `AGENTS.md` (project root) | Tech stack, operational commands (`pnpm dev`, `pnpm build`, `pnpm test`…), workflow constraints, self-healing rules |
| 2 | `docs/SYSTEM_CONTEXT.md` | Scope, goals, system boundaries, invariants |
| 3 | `docs/ARCHITECTURE.md` | Project structure, directory layout, design patterns (FSD / Clean Architecture) |
| 4 | `docs/DOMAIN_REFERENCE.md` | Business logic, terminology, business rules |
| 5 | `docs/CODING_RULES.md` | Coding conventions: type hints (Python) / strict mode (TS), naming, error handling |
| 6 | `docs/TESTING_GUIDE.md` | How tests are written, the runner, coverage requirements |

#### Project-specific

| If affected | Also read | Why |
|---|---|---|
| **BE** | `docs/DATABASE_CODING_RULES.md` | Naming conventions for FK, index, constraint; Alembic migration rules |
| **FE (customer)** | `DESIGN_SYSTEM.md` (project root) | Design tokens: colours, border radius, button styles, form patterns, layout rules |
| **FE (ops)** | `docs/DESIGN/DESIGN.md` | Design tokens, YAML frontmatter format |
| **BE** | `docs/WORKFLOW_GUIDE.md` | Agent workflow and process guide (if present) |

#### Read on demand (depending on the task)

| When the task touches | Read |
|---|---|
| An API | `docs/flows/` (flow docs), the API contract if one exists in the docs repo |
| The DB | DB schema docs, migration files |
| Architecture | `02_Architecture/ADRs/`, `02_Architecture/*` (in the docs repo) |
| A UI component | The design system of the matching project |
| Auth | `docs/flows/AUTH_FLOW.md` (BE), `docs/FE_AUTH_FLOW.md` (FE ops) |

#### Practice

- If it is unclear which project the task touches → ask the user.
- Do not read everything. Read the docs of the affected project(s) only.
- If the task changes documentation, read the matching docs in the docs repo (see that repo's `AGENTS.md`).

### 1E. Read the relevant source code
Read the code the task will actually touch, to learn its current shape:
- Existing routes / components / services / models
- Above all the files that will be modified — read them first so you know the structure and conventions

---

## Step 2 — Architecture and mapping

Work out exactly:

### 2A. Which files are affected
A concrete list:
- Absolute path from the project root
- Exact class / function / component names
- Reference line numbers (when useful)
- Marked: 🟢 new / 🟡 modified / 🔴 deleted

### 2B. Data flow
- Input → processing → output
- Services and API calls involved
- Error paths

### 2C. Convention constraints

#### Input
For each affected project, read its convention files:

| Project | Convention files |
|---|---|
| **BE** | `docs/CODING_RULES.md`, `docs/DATABASE_CODING_RULES.md` |
| **FE (customer)** | `docs/CODING_RULES.md`, `DESIGN_SYSTEM.md` (project root) |
| **FE (ops)** | `docs/CODING_RULES.md`, `docs/DESIGN/DESIGN.md` |

#### Expected in `plan.md`

Do not just point at the convention. The plan must **use the convention in the design itself**:

| Wrong | Right |
|---|---|
| `FK follows DATABASE_CODING_RULES.md` | `FK: fk_{table}_{parent}` |
| `Button per DESIGN_SYSTEM.md` | `variant="destructive"` (delete), `variant="outline"` (cancel) |
| `Form validated per CODING_RULES.md` | `zod schema with refine()` |

If a convention defines a concrete pattern (FK name, index, button variant, error format…), write that pattern directly. The reader of the plan should never have to look it up.

### 2D. Related documents
- Does any ADR affect this decision?
- Does any flow doc need updating after the change?
- Does any API contract or DB schema need changing?
- Does any index file need updating?

### 2E. Boundaries check
- Read `BOUNDARIES.md` (if present) — find the entries relevant to this task
- **Always**: what may be done without asking (generate docs? update timestamps?)
- **Ask first**: what needs a user decision? (new dependency? DB schema? breaking change?)
- **Never**: which rules must not be broken? (commit a secret? skip tests? push to main?)

---

## Step 3 — Write the plan

Create `plan.md` at the project root, following this structure:

### 3.1 File structure (template)

See [plan-template.md](plan-template.md). Write `plan.md` using that structure.

### 3.2 Rules for writing the plan

1. **Specific to the letter.** No "similar to", no "see the code", no "same as before". If you must point somewhere, write `file:line`.
2. **Absolute paths.** Always from the project root (e.g. `src/features/{module}/components/{Component}.tsx`, never `./components/...`).
3. **Exact names.** Use the real function/class/component names from the codebase; never invent a new one.
4. **AFK over HITL.** Shape each slice so the AI can carry as much as possible alone. Reserve human review for decisions that genuinely need a human.
5. **Estimate each slice.** If a slice would take more than an hour of coding, split it.

---

## Step 4 — Submit for review and wait

When `plan.md` is written, say exactly this:

> The plan is at `plan.md`. Please review and approve before I start coding.

**Write no code until the user says "ok", "approve" or "go ahead"** — in whatever language they speak.

---

## Step 5 — Create ADRs (after approval)

Once the user approves, check **Section 8 (ADR Candidates)**:

- For each candidate that meets all three criteria (hard to reverse, surprising, a real trade-off), create an ADR file.
- Format:
  ```markdown
  ---
  status: accepted
  tags: [adr, architecture]
  project: [project name]
  review_date: YYYY-MM-DD
  ---

  # [Short title]

  [Context → Decision → Rationale — 1 to 3 sentences]
  ```
- Number the ADR: scan the ADR folder, take the highest number, add one.
- Update the ADR index if you keep one (skip if it is generated by a query).

---

## Quality checklist (before handing over the plan)

Before saying "the plan is at `plan.md`", check yourself:

- [ ] Identified the affected project(s) correctly? (Step 1D)
- [ ] Read `AGENTS.md`, `SYSTEM_CONTEXT.md` and `CODING_RULES.md` for each affected project? (Step 1D)
- [ ] If BE is affected, read `DATABASE_CODING_RULES.md`? If FE is affected, read the design system? (Step 1D)
- [ ] Conventions quoted from the right project — no BE convention applied to FE or the reverse? (Step 2C)
- [ ] Every path absolute, nothing left vague? (Step 2A / 3.2)
- [ ] Every slice demoable, none too large? (Step 3.2)
- [ ] Verify steps listed for each project (linter, typecheck, test)? (template §6)
- [ ] If the task touches docs, is there a "Docs Update" slice? (template §5)
- [ ] ADR candidates thought through? (template §8)
- [ ] Rollback / self-healing considered? (template §6 and §7)
- [ ] Input normalisation strategy for every string comparison and dedup? (template §4)
- [ ] Async state consistency reviewed — snapshot before `await`, lock around batch operations? (template §4)

---

## Handling situations

### When verification fails during execution
1. Read the error log and find the root cause.
2. Fix it. If the fix does not change the plan → carry on.
3. If the fix changes scope or structure → update `plan.md` and tell the user.

### When you discover missing context mid-task
1. Stop. Read the docs or source you still need.
2. If it is still unclear → ask the user. Do not guess.

### When the user says the plan is missing something or wrong
1. Do not argue. Ask which part exactly.
2. Revise the plan on that feedback.
3. Submit it again.

---

## Constraints

- **Do not write code** until the user approves the plan.
- **Do not commit or push** until the user asks.
- **Do not change** an approved plan without telling the user — the one exception is an obvious mistake (a typo, clearly wrong logic) found while executing.
- If execution reveals something that should change the plan → stop, tell the user, wait for their decision.
