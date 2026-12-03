---
name: kortoei-uxui-flow
description: Use when a UX/UI designer wants Claude to draw flow arrows between frames on the Figma canvas — "ลากลูกศรจากหน้านี้ไปหน้านี้", "กดปุ่มนี้แล้วไปหน้าไหน วาดให้หน่อย", "link each button to the screen it opens", "วาด flow ลูกศรให้หน่อย", "ถ้า login แล้วไปหน้า A ไม่งั้นไปหน้า B". Draws attached elbow arrows from one frame (or a button in it) to another, in place, in the file's flow style; when a step has a condition, adds a condition box with Yes/No branches. Also when invoked as /kortoei-uxui-flow <figma link> [the flow in words].
argument-hint: "<Figma link to the frames or page> [the flow in words]"
---

# Draw flow arrows between frames

Two things only:

1. **An arrow from one frame to another**: from the frame, or from a button or element in it,
   to the frame it leads to.
2. **A condition box** when a step depends on a condition: the arrow goes into the box, and a
   Yes arrow and a No arrow come out of it, each to its frame.

The skill adds arrows, condition boxes and Yes/No labels next to the frames. Frames stay where
they are, unless their order fights the arrows: then it proposes a new arrangement and moves
them only on the designer's yes (step 3, *Arranging the frames*).

Arguments: `$ARGUMENTS`

- **Where**: a Figma link to the frames, a section or a page. None: ask for one.
- **The flow**: in words ("View details → Product Detail", "if signed in → A, else → B").
  None: read it from the frames (button labels and the screens they name) and confirm.

Talk in the designer's language. Layer names are English only, Title Case, ` · ` as separator.

## Before anything: load the Figma skills

Load `figma:figma-use` before the first `use_figma` call. Call `create_session` with the file
key and reuse its `sessionId` on every Figma call.

## 1. List the arrows

Write them in chat as a table, one row per arrow:

| From (frame › element) | Condition | To |
|---|---|---|
| Home › View Details | — | Product Detail |
| Product Detail › Buy | Signed in? Yes | Checkout |
| Product Detail › Buy | Signed in? No | Sign In |

- A condition is a question answered from data, and always has both a Yes row and a No row.
- A target frame that doesn't exist: say so and leave that arrow out; never draw a new screen.
- **Chained conditions**: a step that depends on more than one question gets one condition
  box per question, in the order they're checked. The first box's No (or whichever answer
  leads to the next question) points into the next box, never straight to a frame; only the
  last box's two answers end on frames. In the table, write the chain in one cell per row
  ("Open bookings? No → Still active? Yes").

**Check against the product, when you can (optional).** If the project's code or a running app
is available to you, check where each action really goes, read-only: the link or handler
behind the button, or what the app opens when you tap it. Add a column to the table (`Matches
the product?`) and flag every row where Figma and the product disagree, without changing either.
No code, no app, or not allowed to look: skip this, say in one line that the table comes from
the frames only, and go on. Never block the flow on it, and never ask the designer to give
code access or start the app.
- Two or fewer arrows given exactly by the designer: draw straight away. Otherwise, or with any
  condition, confirm the table first with the question tool.

## 2. Use the file's flow style

Look for an existing flow in the file and copy it: a `CONNECTOR` (line type, end cap, stroke
colour, weight), a condition component (a diamond or block named like "Decision" or
"Condition") and Yes/No label components (named like "Label", "Tag" or "Annotate"). Also check
the file's libraries for flow kits. Say in one line what you found.

Nothing in the file or its libraries: ask the designer which colour to use, offering the file's
primary colour first, then use an elbow connector, end cap `ARROW_LINES`, start cap `NONE`,
weight 4; for the condition, a 4-point polygon (`figma.createPolygon()`, `pointCount = 4`) with
the question as a centred text layer, grouped as `Condition · <Short Question>`; a green pill for
Yes and a red pill for No, both taken from the file's success and danger colours when it has
them. Don't turn any of these into components.

## 3. Draw

**Arrows.** Every arrow is a connector attached at both ends.

- The Plugin API can't create a connector in a design file (`figma.createConnector()` is
  FigJam only), but cloning one works: find a template, `template.clone()`, append the clone
  next to the frames, then set
  `connectorStart = { endpointNodeId: <from>, magnet: 'RIGHT' }` and
  `connectorEnd = { endpointNodeId: <to>, magnet: 'LEFT' }` (`'BOTTOM'` / `'TOP'` when the target
  is below), plus the style from step 2.
- **Clear the template's label** on every clone: `clone.text.characters = ''` (load its font
  first). Otherwise the template's own text ("action", "label") is copied onto every arrow. Set
  a label only where the table has one (a trigger that isn't a plain tap).
- **Finding the template.** Search the current page first, then the others, for a node whose
  `type === 'CONNECTOR'`. Files often have none. Then ask the designer to place one, with these
  steps, and wait:
  1. In Figma, press **Shift + C** (or pick the *Connector* tool from the toolbar's shape menu);
     not the *Arrow* tool (Shift + L), which draws a plain line.
  2. Drag from one frame's edge to another so both ends snap (the frames highlight).
  3. Send its link (right-click › *Copy link to selection*).

  Check the node you get: `type` must be `CONNECTOR`. A `VECTOR` or `LINE` means the Arrow tool
  was used: say so, repeat the steps, and wait again. Never use a vector as the template.
- The designer can't place one: draw an elbow `VECTOR` with `strokeCap = 'ARROW_LINES'`, and say
  these arrows won't follow the frames when they move.
- **Endpoints.** From a button, `endpointNodeId` is the button's layer, not the whole frame. A
  layer nested inside an instance (an icon button in a list row, a card inside a dialog, a
  button in a list line) can't be an endpoint: try it, and on failure walk up its parents to
  the **outermost instance inside the frame** and attach there. Keep the real element in the
  arrow's name (`Arrow · <Frame> › <Element> → <Target>`) so the flow can still be read, and list
  these fallbacks in the report.

**Condition box.** Place it in the gap between the source frame and its targets, level with the
source. One arrow from the source into the box; a Yes arrow and a No arrow out of it to their
frames, each with its label just after the box. The box's text is the question.

**Chained boxes.** Line them up left to right, one gap apart, on the source's row. The answer
that continues to the next question runs straight into the next box (labelled as usual); the
other answer of each box drops to its frame on its own row below. The last box's two answers
end on frames like a single condition.

**Placement.** Arrows run through empty canvas, never across a frame. When the gap is too tight
for a condition box, put it above or below the gap.

**Arranging the frames.** When the frames' order fights the arrows (an arrow would run
backwards, cross a frame, or loop around the canvas), propose a new arrangement instead of
drawing a tangle, and move frames only after the designer confirms it:

1. Propose it in chat in one or two lines ("left to right: Home → Product Detail → Checkout;
   the No branch on a row below") and ask with the question tool: *arrange as proposed*,
   *draw without moving*, or *I'll arrange them myself*.
2. On yes, arrange only the frames in this flow:
   - left to right in arrow order, the source of each arrow to the left of its target;
   - a condition's Yes target on the row of its source, its No target on the row below;
   - an even gap between frames (at least 120px, wider before a condition box), tops aligned
     on each row;
   - the whole flow starts where its leftmost frame was, so it stays in the same area;
   - frames outside the flow don't move; if the new layout would overlap them, shift the flow
     into clear space instead.
3. Record every moved frame's old position (`name: x, y → x, y`) in the report, so it can be
   moved back.

Moving is position only (`x`, `y`): never resize a frame or change what's inside it.

**Names.** `Arrow · <From> → <To>`, `Arrow · <From> › <Element> → <To>`, `Condition · <Short
Question>`, `Label · Yes` / `Label · No`.

Already-drawn arrows: add only the missing ones; don't redraw or restyle existing arrows unless
asked.

## 4. Verify and report

One read-only script and one screenshot of the area:

- every row of the table has its arrow;
- both ends of every arrow are attached (`endpointNodeId` on start and end);
- every condition box has one Yes and one No arrow, each labelled;
- in a chain, every box but the first has exactly one incoming arrow, from the previous box;
- no arrow label still carries the template's text.

**Crossings need eyes, not just boxes.** A bounding-box overlap test between connectors and
frames gives many false alarms (an elbow's box covers empty corners) and misses nothing only by
luck. Use it to shortlist, then confirm visually:

1. One screenshot of the whole area.
2. Then one screenshot per frame that any arrow passes near, with `contentsOnly: false` so the
   arrows on top show, and look for a line running across the frame's content.
3. A real crossing: move the arrow's route (change a magnet: `TOP`/`BOTTOM` instead of
   `LEFT`/`RIGHT`) or, with the arrangement already approved, move the frame out of the
   corridor; then re-shoot only that frame. An arrow running down through a frame placed right
   under its own source is the usual cause.

Fix what fails, then report in bullets: arrows and condition boxes drawn, endpoints that fell
back to an outer instance, anything that fell back to vector arrows, frames moved (old → new
position), and rows left out and why.

## Don'ts

- No moving frames without the designer's yes to a proposed arrangement; never resize or edit
  a frame's content; no new screens; no new components.
- No edit at all in a file or page the designer said to only read.
- No floating arrow end, no condition without both branches, no unlabelled branch.
- No Thai in layer names.
