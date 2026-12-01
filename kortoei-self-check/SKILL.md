---
name: kortoei-self-check
description: >-
  Use when the user asks the agent to audit its own work in this conversation —
  "did you miss anything?", "did you forget something?", "anything wrong?",
  "are you sure?", "double-check what you did", or in Thai "พลาดอะไรไปไหม",
  "ลืมอะไรไปรึป่าว", "มีอะไรพลาดตรงไหน", "ที่ทำมาแน่ใจไหม", "เช็คอีกรอบ".
  Also when invoked as /kortoei-self-check.
---

# Self-check: what did I miss?

## Overview

The user is asking for an audit, not reassurance. "Yes, I'm sure" from memory is
worthless; the answer must come from evidence gathered **now**, after the
question was asked.

**Core rule:** every "done" in the answer points at something you looked at or
re-ran in this check. Anything you could not check is "unverified", never "done".

## Process

1. **Rebuild the ask.** Re-read every user message in the conversation, not just
   the first one. Number each explicit request, each constraint ("don't touch X",
   "in English", "name it Y"), and each requirement from project instructions
   (CLAUDE.md, AGENTS.md, acceptance criteria, conventions). Later messages can
   override earlier ones — note which wins.
2. **Collect what actually happened.** Use tools, not memory: `git status`,
   `git diff` (staged and unstaged), the files you created, the real output of
   commands you ran. If a claim rests on a command whose output you never read,
   it is unverified.
3. **Match ask to evidence.** For each numbered item: Done (with evidence),
   Partial, Not done, or Unverified.
4. **Hunt for the usual misses** — check each that applies to this work:
   - Other callers/usages of anything renamed or changed (grep for them)
   - Tests: written? run? actually passing, or did you skim past a failure?
   - Docs, schema, config, generated code, env examples left out of sync
   - Edge cases: empty input, errors, permissions, i18n, dark mode, mobile
   - Leftovers: debug prints, commented-out code, TODOs, temp files
   - Assumptions you made instead of asking
   - Uncommitted, unpushed, or work left in the wrong branch/folder
   - Something you said you would do later and never did
5. **Re-verify cheaply.** Re-run the smallest check that proves each important
   claim (one test, a build, a grep, a file read). Do not re-run whole suites
   when one targeted check settles it.
6. **Act on findings.**
   - Gap clearly inside the original request and low-risk → fix it now, then
     re-verify it.
   - Gap outside the request, ambiguous, or hard to undo → ask; do not fix.

## Answer shape

Reply in the language the user asked in. In order:

1. **Verdict, first line:** "Found N problems" or "Found nothing missing" — the
   second only when every item is Done with evidence.
2. **Checklist:** each numbered ask → status → evidence (file:line, command and
   its result, or what you read).
3. **What you fixed just now**, and what you re-ran to confirm it.
4. **What still needs the user:** unverified items and open decisions.

## Red flags — stop and actually check

| Thought | Reality |
|---|---|
| "I already verified this earlier" | Earlier is not now. Re-run the cheap check. |
| "I'm confident it's fine" | Confidence is not evidence. Show the evidence. |
| Listing what you *did* | The audit is against what was *asked*. |
| "Nothing missed" after zero tool calls | You did not check. Start at step 1. |
| "That failure is minor/unrelated" | Report it; let the user judge. |
| Fixing everything silently | Say what you found and fixed; the user asked. |
