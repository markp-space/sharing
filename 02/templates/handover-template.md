---
tags: [handover]
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Handover — <task name>

**Date:** YYYY-MM-DD
**Session summary:** <one or two sentences on the session>

---

## 1. Documents to read first

> Read in order. Optional — pick the ones that fit the task.

| # | File | What it gives you |
|---|------|----------|
| 1 | `HANDOVER_<N>_<date>.md` | the task overview from the previous handover |
| 2 | `discuss-N.md` | flow and architecture decisions |
| 3 | `plan-context.md` | confirmed decisions |
| 4 | `plan.md` | the implementation plan |
| 5 | `seq-*.md` | sequence diagrams, when your project has them |
| 6 | scenarios in the vault (`<vault>/<testing-dir>/...`) | behaviour from the user's side |

## 2. Where the task stands

Describe the current task: which phase, what the scope includes, what it does not.

### Current state

- [ ] Not started
- [ ] In DISCUSS / PLAN / BUILD / REVIEW / ...
- [ ] Done

### Phase N scope

- **Includes:**
- **Does not include:**
- **The next phase (N+1) will:**

## ⚠️ Key decisions — DO NOT VIOLATE

> The decisions locked across the feature. If the agent plans to implement something else — stop and check this section first.

| Decision | Source | Note |
|----------|--------|------|
| | | |

---

## 3. What was done

### Changes

| File | Change | Why |
|------|--------|-------|
| `path/to/file` | short description | optional |

### Problems found and handled

> Bugs, scope creep and mistakes found during the session.

| Problem | Severity | How it was handled |
|---------|--------|------------|
| | | |

### New backlog

> When an issue needs its own tracker.

| Backlog | Why |
|---------|-------|
| `BL-NNN` | description |

## 4. Open problems / not yet reviewed

> Things still open that the next session must handle.

- Item 1
- Item 2

## 5. Files changed

### Backend

| File | Action | Description |
|------|--------|-------|
| | 🟢 new / 🟡 changed / 🔴 deleted | |

### Frontend

| File | Action | Description |
|------|--------|-------|
| | 🟢 new / 🟡 changed / 🔴 deleted | |

### Vault / docs

| File | Action | Description |
|------|--------|-------|
| | 🟢 new / 🟡 changed | |

## 6. Next work (suggested)

> Optional. Do it now or later.

- Item 1 — <why>
- Item 2 — <why>

## 7. Other notes

> Dashboard links, test numbers, CI warnings, and so on.

- Tests: X passed / Y failed
- Backend lint: clean / N issues
- Frontend typecheck: clean / N errors
- Secret scan: clean / N false positives
