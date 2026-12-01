---
name: kortoei-review-summary
description: >-
  Use when the user wants a quick read of what a pull request changes before
  reviewing it — "what does this PR change", "summarize PR #123", "before/after",
  "give me the gist of this PR", or in Thai "สรุปให้หน่อยว่าแก้อะไรมาบ้าง",
  "PR นี้แก้อะไร", "before/after หน่อย". Also when the user names a ticket or card
  and asks what its PR did. Read-only: it summarizes, it does not review, approve
  or comment. Also when invoked as /kortoei-review-summary.
---

# Review summary: what a PR changes, before and after

A rough pre-review read of one pull request, always in the same shape, so the
reader can decide in a minute whether the change is right and where to look
harder. It is not the review itself: nothing is posted, approved or recorded.

## Rules

- **Read-only.** Read the PR, its diff, its linked ticket and the repo's files.
  Never check out the branch, push, comment, approve, or change a ticket.
- **The PR description is a claim; the diff is the evidence.** Read both. Every
  table row and every code bullet must be backed by the diff, the linked ticket's
  reproduction steps, or a verification/test artifact in the PR. Mark anything
  inferred as "likely".
- **Language.** Section headings are always the English ones below. Write the
  prose in the language the user is talking in. Quote on-screen text, error
  messages and other product copy verbatim in their original language. Code
  identifiers, file paths, commands and status codes stay as they are.
- **Concise.** No preamble, no closing recap, no section that would be empty.
- **Repo rules first.** If the repo has agent instructions (`CLAUDE.md`,
  `AGENTS.md`, `CONTRIBUTING.md`, a review checklist), read them and follow their
  limits on how to run commands. Use them as the checklist for the review notes.

## 1. Collect

1. **Find the PR.** Accept a PR number, a PR URL, a branch name, or a ticket key.
   For a ticket key, use the repo's tracker tool if one is available and take the
   PR linked as the ticket's own work (open, else the newest). Otherwise search
   the PRs by the key: `gh pr list --search "<key>"`.
2. **Read the PR:**
   ```
   gh pr view <n> --json title,body,files,additions,deletions,state,mergeable,statusCheckRollup,reviews
   gh pr diff <n>
   ```
   If the diff is too large to read whole, save it to a temp file and read the
   hunks of the non-test, non-generated files first.
3. **Read the evidence** when it exists:
   - the linked ticket's reproduction steps and actual result, which give the
     "Before" column;
   - any verification, test-plan or acceptance-criteria file the PR adds, for its
     admitted gaps and pass/fail table;
   - the commit list, to see whether a failing test came before the fix.

## 2. Output: always this shape

### Lead (one or two sentences, no heading)

`PR [#<n>](<pr-url>) now <what is true after the change>, instead of <what
happened before>.` Use business terms and lead with the user-facing, money or
data effect. No file names here.

### `## Before / After`

1. **One Mermaid diagram** of the scenario the PR fixes:
   - an interaction between actors (user, admin, server, third party) →
     `sequenceDiagram`, with `Note over` lines marking `Before: … ✗` and
     `After: … ✓` at the step where the outcomes differ;
   - a state or branching change → `flowchart`.
   Skip the diagram only when nothing moves (a pure copy or styling change).
2. **One table** with columns `| | Before | After |`. One row per observable
   behaviour, in this order:
   1. the main case the PR fixes;
   2. what each affected actor sees, with on-screen text quoted;
   3. side effects: data written, money moved, messages sent, what other roles see;
   4. new guards or UI states the PR adds (say when one came from a review
      finding);
   5. a **regression guard** row: the normal case still behaves as before.

   Use concrete values from the ticket or tests (amounts, status codes, counts).
   Write `(did not exist)` in a cell where the case had no behaviour before.

### `## What changed in the code`

One bullet per layer the diff touches. Put the layer name in bold, then a
clickable `file:line` link, then what changed and why in one sentence:

- **Server / API** ([handler.go:120](path/to/handler.go:120)): …
- **Client / UI** ([checkout.tsx:88](path/to/checkout.tsx:88)): …
- **Copy / messages**, **Database / migration**, **Config / infra**: only the
  layers that are in the diff.
- **Tests:** how many and of which kind (unit, integration, end-to-end), and
  whether the test was written first and failed first, when the commits or
  artifacts show it.

### `## Worth checking in review`

Bullets. Each one is a concrete thing for the reviewer to check, with the reason:

- gaps the PR or its artifacts admit (clients that are already open, skipped
  tests, coverage not measured);
- risks you see in the diff yourself, for example:
  - comparisons that depend on formatting or rounding;
  - a shared code path whose change also alters another flow;
  - a query inside a loop, an unindexed query, or a long lock;
  - missing authorization or tenant/branch scoping;
  - a rule the repo's instructions require that the diff skips;
- whether a data migration is involved and how a rollback would work;
- **last bullet, always:** CI status (all green, or which check failed) and
  review status (none yet, who approved, or changes requested).

### Closing line

The command for the real review: the repo's own review command if it documents
one, otherwise `/code-review <n>`.

## Example (abridged)

````markdown
PR [#412](https://github.com/acme/shop/pull/412) now refuses a bank-transfer receipt paid at an outdated price, instead of creating the order at a new price the customer never saw.

## Before / After

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Admin
    participant S as Server
    C->>S: Open payment QR ($49.90)
    A->>S: Change price to $52.00
    C->>S: Upload receipt (paid $49.90)
    Note over S: Before: order created at $52.00 ✗
    Note over S: After: 409, no order created ✓
```

| | Before | After |
|---|---|---|
| Receipt sent after a price change | Order created at $52.00 | Refused with 409 before upload; no order, no payment |
| What the customer sees | "Receipt sent — $52.00" with no warning | "The price has changed. Please scan the new QR code." and the QR reloads at $52.00 |
| Submit button | Enabled as soon as a receipt is attached | Disabled until the QR has loaded its amount (from a review finding) |
| Receipt at the current price | 201 | 201, unchanged |

## What changed in the code
- **Server / API** ([payments.go:320](internal/payments/payments.go:320)): `PurchaseTransfer` compares the quoted `amount` with the current price before the upload and answers 409 when they differ.
- **Client / UI** ([checkout.js:1027](web/checkout.js:1027)): the receipt form sends `amount`; a 409 clears the receipt and reloads the QR.
- **Tests:** 1 unit test (written first; it failed with 201), 1 client test, 1 end-to-end test.

## Worth checking in review
- The comparison is an exact string match (`quoted != price`): if any path formats the price differently (`"49.9"`), customers are refused although the price did not change.
- A page opened before the deploy sends no `amount`, so it skips the check until reloaded.
- CI is green; no review yet.

Real review: `/code-review 412`
````
