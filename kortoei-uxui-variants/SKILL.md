---
name: kortoei-uxui-variants
description: Use when a UX/UI designer wants Claude and Figma to explore several different design directions for ONE specific component they name — "ขอ 5 แบบของ tooltip", "explore variants for the booking card", "ลองคิด style ของปุ่มนี้หลาย ๆ แบบ", "give me 8 takes on this legend". Draws side-by-side explorations on the Figma canvas in the product's CI, as plain frames, never as components until the designer picks one to become the main component. Also when invoked as /kortoei-uxui-variants <component> [count].
argument-hint: "<component, or a Figma link to it> [number of styles, default 5]"
---

# Explore design variants for one component

Output: N clearly different design directions for the component the designer named, drawn
side by side on the Figma canvas in the product's CI, each with a one-line rationale, and a
short comparison in chat so the designer can pick. Nothing becomes a component until the
designer says which direction is the main one.

Arguments: `$ARGUMENTS`

- **The component**: a name ("tooltip", "booking block", "สถานะการจอง legend") or a Figma link
  to the existing one. Name only, and the file has more than one match: ask which.
- **The count**: a number anywhere in the arguments (`8`, `x8`, `8 styles`, `8 แบบ`). None: **5**.
  Keep it between 2 and 12; above 12, say the canvas gets hard to compare and ask before going on.

Talk in the designer's language. Canvas labels follow the file's language; Thai UI copy stays
Thai, with an English gloss where the file does that.

## Before anything: load the Figma skills

Load `figma:figma-use` before the first `use_figma` call, and `figma:figma-generate-design`
before the first one that draws. Call `create_session` with the file key first and reuse its
`sessionId` on every Figma call.

## 1. The CI comes first

No CI, no variants. Every direction must be built from the product's own corporate identity,
so the designer compares ideas, not palettes. Find it, in this order:

1. **The file's design system**: local and library variables (colours, radii, spacing), text
   styles and effect styles (`search_design_system` with `entity: "variable"` and `"style"`,
   plus `getLocalVariableCollectionsAsync`), and the page that holds the components (often
   *Design System*).
2. **The codebase**, when the file has none: the CSS tokens (`:root` custom properties, the
   Tailwind theme) and the font family the product actually renders.
3. **The designer**, when neither has it: ask for the brand colours, the font, the corner radius
   and one screen that shows the look. Stop until they answer. Never invent a CI.

Write the CI you will use as a short list in chat (primary, neutrals, success/warning/danger,
font and sizes, radius, shadow) with where each came from. A file that has two CIs (an old and a
new design, say): ask which one these variants are for.

## 2. Understand the component

Read what exists before inventing: the current component or screen (`get_metadata`,
`get_screenshot`), where it is used, its states, and its content, including the longest real
text (Thai text runs long). Say in two or three lines what the component has to do and the
constraints that every variant must respect (size budget, where it sits, touch target, states).

**Read the Figma comments on it.** `get_comments` with the component's (or its screen's)
`nodeId`, and the file's unresolved threads on its page (`pageId`). List each open point in one
line in chat; every direction must answer them, and the label of a direction that answers one
says which.

**Check the copy and states against the code.** When the component shows product data (a status,
a label, a count), find where the code defines it: the enum or `CHECK` in the schema docs, the
label map in the handler, the template. Compare it with the Figma component:

- a state the code has and the design lacks (a status nobody drew);
- a state the design has that the code can't produce, or that comes from somewhere else (a
  derived state, a different table);
- wording that differs (the design says one thing, the app another).

Show the mismatches as a short table in chat before drawing. Use the app's wording in the
variants unless the designer says otherwise, and never change the code here.

**The edge cases every direction must pass.** Decide them now, from the content and the code:
the longest real Thai text, several states at once (overlap, a cluster, a mix), the empty state,
phone width (375px), and touch screens where hover doesn't exist (what a tap does instead).
Every direction's frame shows each of them, not only its default.

## 3. Plan the directions

Write N directions in chat, one line each: a short name and the idea. They must differ in
**structure or emphasis**, not just colour: layout, density, hierarchy, shape, icon vs text,
placement, how it shows state. Two that only swap a colour count as one. Cover the range, from
the most conservative (closest to what exists) to the boldest that still fits the CI. Mark which
one you would recommend and why, in one line.

Draw them straight after: the designer redirects on the canvas, which is faster than in chat.

## 4. Draw on the canvas — frames, not components

- Create **one section** named `<Component> · Explorations (<date>)` on the page the designer
  named, or the component's own page; put it in clear space and never move, edit or delete
  existing frames.
- Inside it, one frame per direction, in a row (or a grid above 6), each with:
  - a label on top: number, direction name, one-line rationale;
  - the component in its **default state**, with real content;
  - its other states and every edge case from step 2 beside it.
- **Frame, section and layer names are in English only**, Title Case with ` · ` as the
  separator: `Tooltip · Explorations (2026-12-03)`, `03 · Inline Chip`, `State · Long Thai
  Text`. Thai belongs in the text layers' content, never in a name.
- **Plain frames, auto-layout, CI values only.** Bind fills, strokes, radii and spacing to the
  CI's variables and apply its text and effect styles; use existing design-system instances
  inside (icons, buttons). Do **not** call `createComponent`, `combineAsVariants` or add
  component properties for the explorations themselves.
- Take one screenshot of the whole section after drawing, fix what is clipped or overlapping,
  and stop.

## 5. Let the designer choose

In chat: a table, one row per direction (name, what it's good at, its cost or risk, which open
comments it answers), your recommendation first, and the section's link. Then ask, with the
question tool, which direction to keep, offering *none yet* as an answer.

**Then offer a mix, every time.** Once they pick, ask whether to bring in what works from the
others: name the one or two strongest parts of the runners-up ("4's status dots", "2's
compact height") as options, plus *keep it as it is*. A mix is drawn as one more frame in the
same section (`0N · Mix · <Base> + <Part>`) and confirmed by the designer before step 6.

## 6. Only when the designer picks: make it the component

When, and only when, the designer says a direction is the one to use:

1. Load `figma:figma-generate-library`.
2. Build it as a component (or component set with its states as variants) on the design-system
   page, next to its category, named the way that page names things, with text and boolean
   properties for what changes and a description: what it's for, where it's used, and its
   rules (max width, touch behaviour, a11y).
3. Replace the drawn instance of it wherever this session placed one with an instance of the new
   component.
4. Leave the exploration section as it is: it records what was considered. Delete it only when
   the designer asks.

## Don'ts

- No component before the designer chooses one.
- No colour, font or radius outside the CI.
- No change to existing frames, components or styles while exploring.
- Not more variants than asked, and none that differ only in colour.
- No Thai in frame, section or layer names.
- No code change: a mismatch with the code is reported, not fixed.
