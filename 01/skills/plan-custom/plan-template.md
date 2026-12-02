# Plan: [Task name]

## 1. Background
- Short description of the module or project affected
- Why this task exists
- Link back to the source (new_task.md, discuss files, user message)

## 2. Requirements
- Functional requirements (summarised from the task input and discuss files)
- Non-functional requirements (performance, security, UX)
- Acceptance criteria (measurable, checkable)

## 3. Architecture and mapping
(Taken from Step 2 — list it all)
- Affected files (absolute paths, marked new / modified / deleted)
- Data flow
- Coding conventions to follow
- Boundaries (the Always / Ask First / Never items relevant to this task)
- Docs to update after the task

## 4. Detailed logic
- Pseudocode or a step-by-step description
- Branching (happy path, error path, edge cases)
  - **Input normalisation**: every string that gets compared or deduped — state the normalisation rule (trim, trailing slash, case, encoding). If "A" and "A/" are the same folder, normalise before comparing.
  - **Async state consistency**: every flow with `await` between reading and writing state — state the snapshot (`Map<url, id>` pattern), the lock (`isVerifying` pattern), and the fallback if state changes while waiting.
- Guard conditions, validations
- Input and output of each step

## 5. Vertical slices

Cut the task into vertical slices (tracer bullets). Each slice runs through every layer (DB → API → logic → UI). Each slice, on its own, is demoable.

### Slice 1: [Title] — AFK / HITL
- **Spans**: [the layers: schema → service → route → component]
- **User story**: "When…, I want…, so that…"
- **Blocked by**: none / Slice X
- [ ] **RED**: write the test for this slice (unit / integration)
- [ ] **GREEN**: implement until the test passes
- [ ] **REFACTOR**: clean up, confirm the tests still pass
- **Verify**: the commands that check this slice (test + lint + typecheck)
### Slice 2: … (repeat)

**Rules for slices:**
- Each slice is a complete demo. If it can't be demoed → the slice is too big, split it.
- **AFK** = the AI can do it alone. **HITL** = needs a human review or decision.
- Prefer many thin slices over a few thick ones (30–45 minutes of AI coding per slice, at most).
- A small task (1–2 files) still uses this format; only the number of slices changes.
- **TDD is mandatory**: every coding slice goes RED → GREEN → REFACTOR. Never collect the tests into one final slice.
  - When building, load the `test-driven-development` and `incremental-implementation` skills before the first slice.
  - Tests are written *inside* the slice, not after it.
- **A "Docs Update" slice is required** if the task touches an API contract, DB schema, flow doc or ADR.

## 6. How to verify
- Take the real commands from `AGENTS.md`: `pnpm typecheck`, `pnpm lint`, `pnpm test -- run`, `pnpm build`…
- **Static analysis is mandatory**: every coding slice needs at least one automated check (lint/typecheck).
- Concrete test commands — never a vague "run the tests".
- UI verification: responsive breakpoints, text overflow, empty states.
- Rollback plan: what happens if verification fails? (fix and retry, or revert and ask the user.)

## 7. Risks and open items
- Things that are not certain
- Items the user must confirm before coding starts
- Impact on other modules

## 8. ADR candidates
- Which decisions meet all three criteria: (1) hard to reverse, (2) surprising, (3) a real trade-off?
- List them with the reason
