---
name: discuss-custom
description: Structured technical discussion. Interviews the user through the full decision tree and logs every question and answer to discuss-[n].md. Use when the request needs clarifying, a plan needs stress-testing, or a design decision is ambiguous.
---

# Discuss Custom

## Goal
Open a dedicated technical discussion that walks every branch of the decision tree until no ambiguity is left. All Q&A is logged to `discuss-[n].md`; chat replies stay short to save tokens.

## Instructions

### Logging (token saving)
- Work out the next free index `n` from the existing `discuss.md`, `discuss-1.md`, `discuss-2.md`...
- Create `discuss-[n].md` with this header:

  ```markdown
  # Discussion [n]: [short topic]

  **Date:** YYYY-MM-DD
  **Project:** [project name]
  **Goal:** [one sentence on the goal of this discussion]

  ---
  ```

  When `new_task.md` exists, take the topic and the project from it.
- **Write the whole discussion to this file only.**
- The discussion file lives in the repo's discussion folder: `docs/discuss/` when it exists, otherwise the working folder. If the user asks for another place, follow that.
- Chat reply: **one or two lines** summarising what was asked and decided, plus a confirmation that the file was written.
  - Right: `"Wrote discuss-3.md. Asked about X, you chose Y."`
  - Wrong: a long chat answer, then the same text copied into the file — that pays for it twice.
- Append each Q&A to the file as soon as it happens.
- Format the file in standard Markdown (headings, lists, code blocks).
- Use plain, professional language.

### Questioning technique
- **Ask in clusters (branch batching)**: several questions at once are fine, but only inside one decision tree or one branch. Questions in a cluster do not depend on each other's answers.
  - Right: "Which database? MySQL or Postgres. And which migration tool? Alembic or raw SQL?" — same tree, independent.
  - Wrong: "Do we use a queue? And what is the worker timeout?" — the second depends on the first.
- **Group by decision point**: when several questions depend on one decision, group them — "These three all depend on A. Do you pick A1 or A2?" → wait for the answer → continue.
- **Walk the tree**: finish a cluster → lock it → move to the child or the next cluster. Keep going until no ambiguity is left.
- **Always recommend**: every question comes with your recommendation. Never ask without one.
- **Edge-case probes**: for each decision that is locked, ask:
  - **Input sanitisation**: when the spec has user input (URL, name, query string...), ask: "Can two strings that differ by characters mean the same business entity? (trailing slash, case, encode/decode, extra spaces). Should they be normalised before comparing? What is the rule?"
  - **Async state**: when a flow does "read state → await API → write state", ask: "Can the state change during the await? Do we need a snapshot before the await? Do we need a lock against concurrent action?"
- If a question can be answered by reading the code or the docs, read them instead of asking.

### Termination
- When there are no more questions, state exactly: `"I have no more questions, waiting for your confirmation to end the discussion"`
- Go completely silent until the user confirms.
- Do not create a plan file or change code.

## Constraints
- CRITICAL: do not create `implementation_plan.md` or any temporary plan file.
- CRITICAL: do not change any code in `src/`.
- CRITICAL: do not turn on the AI's internal planning mode. Only log the discussion.
