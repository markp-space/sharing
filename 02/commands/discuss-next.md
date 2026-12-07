---
description: Reads the user's reply at the end of discuss-[n].md, opens a NEW discuss-[n+1].md and continues there. Run /discuss-next [number]; without a number it takes the highest number plus one.
---

The user has written a reply at the end of a discussion file and wants to **open a new discussion file (the next number)** to continue there. Do this:

## Step 1 — Find the current file (the OLD one)

- With a number: `$1` (for example `/discuss-next 17` → the old file is `docs/discuss/discuss-17.md`).
- Without a number: find the `discuss-*.md` file with the **highest number** in the repo's discussion folder (`docs/discuss/` when it exists, otherwise the working folder).

## Step 2 — Read the new reply in the old file

- Read the WHOLE old file.
- Find the **latest user reply** (usually at the end, as `=> ...`, or content the user added at the bottom).
- Collect the decisions already locked in the old file (the "locked" or "conclusion" sections, when present).

## Step 3 — Create the NEW file (number + 1)

- The new number = the old number + 1 (for example 17 → 18).
- Header, per the template:
  ```markdown
  # Discussion [n+1]: <short topic>

  **Date:** YYYY-MM-DD
  **Project:** <project name>
  **Goal:** <one sentence>

  ---
  ```
- Open the new file with a short **"1. Continuation"** section: what the previous file `discuss-[n].md` locked (a summary of the related decisions), and why a new file was opened.

## Step 4 — Continue the discussion (in the new file)

- Per the `discuss-custom` skill: short chat, Q&A logged in the new file.
- If ambiguity remains → ask the next question (as a cluster, with your recommendation).
- If there are no more questions → say `"I have no more questions, waiting for your confirmation to end the discussion"` and go silent.

## Rules

- Do not edit the old file (unless the user asks) — read it only.
- Do not create a plan file or change code during the discussion.
- Do not write a requirement or a plan while ambiguity remains (unless the user asks).
- Chat reply is one or two lines: the new file is created, the state, plus what was asked or locked.
