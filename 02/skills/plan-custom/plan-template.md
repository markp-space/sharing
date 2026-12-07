# Plan: [Task name]

## 1. Context
- A short description of the module or project affected
- Why this task is being done
- Links to the source of the request (`new_task.md`, the discuss files, the user message)

## 2. Requirements
- Functional requirements (summarised from the task input and the discuss files)
- Non-functional requirements (performance, security, UX)
- Acceptance criteria (measurable, checkable)

## 3. Architecture and mapping
(Taken from Step 2 — list it in full)
- Files affected (path from the root, labelled new/changed/deleted)
- Data flow
- Coding conventions to follow
- Boundaries (the always / ask first / never items that touch this task)
- Docs to update after the task

## 4. Detailed logic
- Pseudocode or a step-by-step description
- The branches (happy path, error path, edge case)
  - **Input normalisation**: every input string that is compared or de-duplicated — write the normalisation (trim, trailing slash, case, encoding). If the URLs "A" and "A/" are the same folder, normalise before comparing.
  - **Async state consistency**: every flow with an `await` between reading and writing state — review the snapshot (`Map<url, id>`), the lock (`isVerifying`), and the fallback when the state changes while waiting.
- Guard conditions, validations
- Input and output of each step

## 5. Vertical slices

Cut the task into vertical slices (tracer bullets). Each slice runs through every layer (DB → API → logic → UI) and can be demonstrated on its own.

### Slice 1: [title] — AFK / HITL
- **Through**: [the layers: schema → service → route → component]
- **User story**: "When..., I want..., so that..."
- **Blocked by**: none / Slice X
- [ ] **RED**: write the test for this slice (unit / integration)
- [ ] **GREEN**: write the code until the test passes
- [ ] **REFACTOR**: clean up, confirm the tests still pass
- **Verify**: the command that checks this slice (test + lint + typecheck)

### Slice 2: ... (repeat)

**Slice rules:**
- Each slice is a complete demo. If it cannot be demonstrated, it is too big; cut it smaller.
- **AFK** = the agent can do it alone. **HITL** = a human reviews or decides.
- Prefer many thin slices over few thick ones (at most 30–45 minutes of agent coding per slice).
- A small task (1–2 files) still uses this shape, only with fewer slices.
- **TDD is mandatory**: every code slice runs RED → GREEN → REFACTOR. Never collect the tests into a separate last slice.
  - During BUILD, load the `test-driven-development` and `incremental-implementation` skills before the first slice.
  - The test is written INSIDE the slice, not after it.
- **There must be a "Docs Update" slice** when the task touches an API contract, DB schema, flow doc or ADR.

## 6. How to verify
- Take the exact commands from `AGENTS.md`: `pnpm typecheck`, `pnpm lint`, `pnpm test -- run`, `pnpm build`, ...
- **Static analysis is mandatory**: every code slice has at least one automated check (lint or typecheck).
- Write the exact test commands (not "run the tests").
- UI verify: responsive breakpoints, text overflow, empty states.
- Rollback plan: what happens when verify fails? (fix → retry, or revert → ask the user)

## 7. Risks and open items
- What is still uncertain
- Items the user must confirm before the code
- Impact on other modules

## 8. ADR candidates
- Which decisions meet all three criteria: (1) hard to reverse, (2) surprising, (3) a trade-off?
- List them with the reason
