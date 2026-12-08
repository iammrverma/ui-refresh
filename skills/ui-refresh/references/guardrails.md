# Guardrails

These hold for every style. Read them before editing the repo.

## What a restyle never changes

- Visible labels, headings, button text, field names, error messages that
  tests or people rely on. New microcopy goes only where nothing tests it:
  greetings, empty-state captions, loading lines.
- `aria-*`, `role`, `alt` meaning, `data-testid`, `id`s used by tests, form
  field `name`s.
- Routes, navigation structure, permissions, API calls, data shape.
- Dependencies: add none unless the user agrees and you say why. Every style
  here is plain CSS / style props.
- Behaviour: everything a screen did before, it still does.

If a test asserts a class name that the restyle removes, keep the class as well
or ask the user; don't edit the test to pass silently.

## Contrast

Check every pair with a WCAG contrast calculation; the preview page shows
ratios for each palette.

| Pair | Minimum |
|------|---------|
| Body text, labels, button text on their background | 4.5 : 1 |
| Large text (≥ 24px, or ≥ 18.5px bold) | 3 : 1 |
| Edges that show where to click: inputs, checkboxes, toggles, a button against the page when its fill is the only cue | 3 : 1 |
| Focus indicator against its surroundings | 3 : 1 |

Decorative lines (card borders, dividers, chunky lips) may be lower. When an
input edge uses the decorative line colour, add a separate stronger
`border-input` token.

Fix contrast in the tokens, once, for light and dark separately. A brand
colour that works as a fill often fails as text on a dark card: give dark mode
its own accent-text colour.

## Status colours

Success, warning, danger, info keep distinct hues and always come with a label,
icon or letter, never colour alone. Decorative accents are never reused as a
status colour.

## Motion

- Press, hover and enter effects respect `prefers-reduced-motion` (web) and
  the OS reduce-motion setting (mobile): no movement, colour change only.
- Durations: press ≤ 100ms, release ≤ 150ms, entrances ≤ 250ms.
- Disabled pieces don't move and sit flat.

## Focus

Focus stays visible on every interactive piece in every style: a 2–3px ring
with an offset, in a colour that reaches 3:1 against the page. Don't rely on a
shadow change alone.

## Density

Tables, registers, rosters, calendars and grids keep their row height and
column widths. Restyle their container, header and badges; don't add lips,
large radii or padding to rows. At 375px width the new borders and lips must
not cause horizontal scrolling.

## Print

`@media print`: no shadows, lips, gradients or background decoration; black
text on white. Anything printed at a fixed size (cards, labels, receipts) keeps
its size, and machine-read codes (QR, barcodes) stay black on white.

## Tone

Playful microcopy, mascots and jokes stay away from money, rejections,
absences, deletions, locked accounts, legal or medical content and errors the
user must act on. There, wording stays plain.

## Git

Work on a local branch. Commit there; never push, merge or publish. Releasing
is the owner's action.
