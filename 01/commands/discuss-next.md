---
description: Read the user's answers in discuss-[n].md, create a NEW discuss-[n+1].md and continue there. Type /discuss-next [number] — without a number it takes the highest existing number + 1.
---

The user has just written answers into the discuss file and wants to **open a new
discuss file (the next number)** to continue. Do this:

## Step 1 — Find the current (old) discuss file

- With a number: `$1` (e.g. `/discuss-next 17` → old file = `docs/discuss/discuss-17.md`).
- Without a number: find the **`discuss-*.md` with the highest number** in this
  repo's discuss folder.

## Step 2 — Read the new answers in the old file

- **Read the WHOLE file** — no `offset`/`limit`, no reading from the middle.
  Read it in **one pass**. If it exceeds the display limit, read it in consecutive
  passes from the top to the end — never skip the beginning because you think
  "I already read that".
- The user's answers can be **anywhere** in the file (after each Q&A, mid-file,
  at the end) — not only at the end. That is why the whole file must be read.
- Identify **every** user response (`=> ...` or text the user added) — and record
  every decision already locked (each "locked" or "conclusion" section).

## Step 3 — Create the NEW discuss file (number + 1)

- New number = old number + 1 (e.g. 17 → 18).
- Header per the standard template (see `references/template.md` in the
  `discuss-custom` skill):
  ```markdown
  # Discussion [n+1]: <short topic>

  **Date:** YYYY-MM-DD
  **Project:** <project name>
  **Goal:** <one sentence>
  **Previous file:** discuss-[n].md — <what was decided>

  ---
  ```
- Open the new file with a short **"1. Continuation"** section stating what
  `discuss-[n].md` already locked (a summary of the relevant decisions) and why a
  new file was opened.
- **The whole new file follows the standard template** (the 9 sections in
  `references/template.md`) — do not invent a format.

## Step 4 — Continue the discussion (in the new file)

- Per the `discuss-custom` skill — short chat, Q&A logged to the new file.
- If ambiguity remains → ask the next question (in a cluster, with a recommendation).
- If there are no more questions → say:
  `"I have no more questions, waiting for your confirmation to end the discussion"`
  and then stay silent.

## Rules

- Do NOT modify the old discuss file (unless the user asks) — read only.
- Do NOT create a plan file, do NOT modify code while discussing.
- Do NOT write a REQ or a plan while ambiguity remains (unless the user asks).
- Keep the chat reply to 1–2 lines: the new file, the status, and what was asked
  or decided.
