---
tags: [handover]
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Handover — <task name>

**Date:** YYYY-MM-DD
**Session summary:** <one or two sentences on what this session did>

---

## 1. Documents to read first

> Read in this order. Optional — pick whichever the task needs.

| # | File | What it gives you |
|---|------|-------------------|
| 1 | `HANDOVER-N-xxx.md` | Overview of the task from the previous handover |
| 2 | `discuss-N.md` | Flow and architecture decisions |
| 3 | `plan-context.md` | Confirmed decisions |
| 4 | `plan.md` | Implementation plan |
| 5 | `seq-*.md` | Sequence diagram |
| 6 | Scenarios in the docs repo (`11_Testing/…`) | Behaviour from the user's point of view |

## 2. Where is the task now?

Describe the current task: which phase, what is in scope, what is out of scope.

### Current status

- [ ] Not started
- [ ] In DISCUSS / PLAN / BUILD / REVIEW / …
- [ ] Done

### Phase N scope

- **In scope:**
- **Out of scope:**
- **Phase N+1 will do:**

## ⚠️ Key Decisions — DO NOT VIOLATE

> Decisions already confirmed for this feature. If the AI is about to implement
> something different — stop and check this section first.

| Decision | Source | Note |
|----------|--------|------|
| | | |

---

## 3. What was done

### Changes

| File | Change | Why |
|------|--------|-----|
| `path/to/file` | Short description | Optional |

### Issues found and handled

> Bugs, scope creep, mistakes found during the session.

| Issue | Severity | How it was handled |
|---------|--------|------------|
| | | |

### New backlog items

> If something needs tracking separately.

| Backlog | Reason |
|---------|-------|
| `BL-NNN` | Description |

## 4. Still open / not yet reviewed

> What was not resolved and needs the next session.

- Item 1
- Item 2

## 5. Files changed

### BE

| File | Action | Description |
|------|--------|-------------|
| | 🟢 new / 🟡 modified / 🔴 deleted | |

### FE

| File | Action | Description |
|------|--------|-------------|
| | 🟢 new / 🟡 modified / 🔴 deleted | |

### Docs

| File | Action | Description |
|------|--------|-------------|
| | 🟢 new / 🟡 modified | |

## 6. Next work (suggested)

> Optional. Can be done now or deferred.

- Item 1 — <reason>
- Item 2 — <reason>

## 7. Other notes

> Dashboard links, test counts, CI warnings, anything else.

- Tests: X passed / Y failed
- BE lint: clean / N issues
- FE typecheck: clean / N errors
- Secret scan: clean / N false positives
