---
name: kortoei-sdlc-business-brief
description: Use when a BA (or anyone triaging) on a TheGang AI SDLC repo wants a TG SDLC card explained in business terms before accepting, declining or speccing it — "สรุป PACKLY-758 แบบภาษา business", "explain 775 for the BA", "what's the point of this bug", "business brief for PAY-42", "ร่าง AC ให้หน่อย". Gives the problem's point in plain words, a Mermaid diagram of what happens, an expected-fix diagram ready to post on the card for the team, and draft acceptance criteria and edge cases as tables. Read-only. Also as /kortoei-sdlc-business-brief.
---

# Business brief for a card

One card in, one brief out, in the same shape every time, so a BA can decide in
a minute whether to accept it and what "fixed" means. It drafts; it never
records. Nothing is posted, accepted, edited or claimed.

`<KEY>-<n>` is the card key; `<KEY>` is `.sdlc/config.json → tracker.project`.
A bare number means a card in this repo's project. Several keys: one brief each,
in the order given.

## Rules

- **Read-only.** `get_card` (and `get_timeline` when the last 30 items don't
  reach the start), plus repo reads (Read, Grep, `git show origin/<branch>:<path>`)
  to check a technical note. Never `card_action`, `update_card`, `add_comment`,
  `claim`, and never check out a branch.
- **Business words.** Write for an owner, not an engineer: who is affected, what
  they try to do, what goes wrong, what it costs. No endpoint, status code,
  cookie, table or function names in the brief; those go only in the last
  section, *Technical notes*.
- **The card is evidence; quote it, don't invent.** Every behaviour in the brief
  comes from the card's body, its comments, or the code you read. Mark anything
  you infer (frequency, which users, production impact) as "likely". When the
  card says too little to judge, say what is missing.
- **Language.** Write the brief in the language the user is talking in, headings
  and table labels included. Quote on-screen text verbatim in its original
  language. Role and domain names use the product's own terms (for Packly, the
  Thai names in the glossary at `docs/features/README.md`). AC that go onto the
  card are records: they are written in English, later, via `/sdlc:spec`, not
  here.
- **Codes come with their meaning.** Whenever the brief names a test case,
  AC, edge case or step by its ID (`EC-3`, `AC-2`, `TC-14`, `e2e-booking-07`),
  give a few words of what it checks right beside it: "EC-3 (two tabs paying at
  once)", never "EC-3" alone. The reader should never have to scroll back or
  open another file to know what an ID means.
- **Concise.** No preamble, no closing recap, no empty section.

## 1. Collect

1. `get_card {card}`: title, body, type, priority, labels, links, status,
   `nextSteps`, `awaitingReplies`, open `asks`, and the comments in the timeline.
2. Linked cards that change the picture (`duplicate_of`, `found_while_testing`,
   `blocks`): read their title and status only.
3. When the body names code (a file, a rule), open it to confirm the cause still
   holds on `origin/<branches.dev>`. A cause that no longer holds is the
   headline: the card may be stale (suggest Decline).

## 2. Output: always this shape

Section names below are the English originals; translate them into the user's
language.

### Lead (no heading)

One or two sentences: `<KEY>-<n>: <who> tries to <do what>, and <what goes
wrong>`, then why it matters. This is the point of the problem; everything after
supports it.

### Who and what

Bullets, one fact each:
- **Who hits it:** the role (customer, staff, shop owner) and the situation.
- **What happens:** the steps as the user lives them, ending in the failure,
  with on-screen text quoted.
- **What should happen:** the expected outcome in one line.

### Diagram

One Mermaid diagram of the user's journey, today vs fixed:
- an exchange between people and the system → `sequenceDiagram`, participants
  named as the business sees them (customer, app, shop, payment provider), with
  `Note over` lines marking `Today: … ✗` and `Should: … ✓` where they part;
- a path with branches or states → `flowchart LR`, the failing branch styled red
  (`style X fill:#fdd`) and the fixed path green (`fill:#dfd`).

Keep it under about 12 nodes, labels in the user's language. Skip it only when
nothing moves (a pure wording or styling fix), and say so in one line.

### Business impact

| | |
|---|---|
| Who | the role, and how many: everyone, one device, a rare race (mark "likely" if inferred) |
| How often | every time, under a condition, or rarely |
| Money / data | money or records wrong, or none |
| How it feels | what the user would think or do (call the shop, give up, pay twice) |
| Workaround | the workaround, and whether an ordinary user would find it |
| Urgency | suggested priority (p1–p4) and one reason |

### Acceptance criteria (draft)

A table. Each row is observable and either true or false; never "works
correctly". For a bug, each Actual Result line becomes one row whose expected
value is the card's Expected Result (CLAUDE.md, *A bug's Actual Result is a
criterion*). Last row: a regression guard, the normal path still works.

| # | Given | When | Then |
|---|---|---|---|
| AC-1 | … | … | … |

### Edge cases

A table of situations a developer or QA would miss, each with what should
happen. Cover those that apply: the other channel (SMS vs email, cash vs QR),
another device or browser, a slow or repeated action, two people at once,
another branch or role, an expired or cancelled state, data that exists from
before the fix. Mark each one the card leaves open as **needs a decision**, with
the options.

| # | Situation | Should happen | Status |
|---|---|---|---|
| EC-1 | … | … | clear from the card / needs a decision |

### Expected diagram (for the card)

A second Mermaid diagram showing the direction of the fix, ready to paste into a
comment on the card so the team can discuss it. It differs from *Diagram* above:
that one explains the problem to the BA in the user's language; this one is a
record for the team.

- **English labels**, since it goes on the card; on-screen text stays in its
  own language, quoted (`«ไม่มีจำหน่ายที่สาขาของคุณ»`).
- **Today vs fixed, then the way back to normal**: the failing branch, the
  fixed branch, and the step after it (the customer corrects it, the next
  screen), so the team sees the whole fixed journey, not one box.
- **When the card leaves a fix direction open** (an edge case that **needs a
  decision**), draw one fixed branch per option (`Option A`, `Option B`) and say
  which is recommended in the heading line. Once the BA picks, redraw with that
  option only.
- **Readable in dark mode**: every light fill sets the text colour too,
  `style X fill:#fdd,color:#000` (red, today) and `fill:#dfd,color:#000`
  (green, fixed). TG SDLC renders node text white otherwise, and it can't be
  read on a light fill.
- Under about 10 nodes.

Give it as a ready-to-post block: a bold heading line
(`**Today vs. fixed (Option A)**`) followed by the fenced `mermaid` block, and
nothing else. It is posted only on the user's yes, as a comment, like every
other card change.

Skip it when *Diagram* was skipped (nothing moves).

### Decision for the BA

Bullets:
- **Recommend:** Accept, Decline, make it a task, or wait for someone, with the
  reason in one line (stale cause → Decline; a setting, not code → task; waiting
  on an answer → who, and since when).
- **Before accepting:** fields to fix (a `feature` type that is really a bug, a
  missing priority, a missing `money-path` label) and each edge case that
  **needs a decision**.
- **Next:** `/sdlc:spec <KEY>-<n>` turns the draft AC into the spec (full track)
  or the card body (light track).

### Technical notes

Last, for the engineer who picks it up: the cause in engineering terms. Omit the
section when there is nothing technical to say. Format:

- A normal heading and a `-` bullet list, one fact per bullet. Never a
  `<details>` block or any other raw HTML: the chat shows it as literal tags,
  and lines inside it lose their bullets and run together.
- Every identifier, constant, cookie, status code, route and HTML snippet in
  backticks (`authStateTTL`, `400`, `/login`, `<p data-testid="…">`), so it is
  neither rendered nor swallowed.
- Every location as a clickable link, `[authkit.go:48](internal/auth/authkit.go:48)`,
  not a bare `authkit.go:48` or `L299`.
- Close with one bullet naming the branch and date checked
  (`origin/develop`, 2026-11-25).

## 3. Close

End with one line offering the next step (accept, decline, or `/sdlc:spec`),
and posting the expected diagram as a comment on the card.
Any change to the card is confirm-first and follows the tracker rules: show what
will change, and act only on the user's yes, never from this skill on its own.
