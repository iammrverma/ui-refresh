# The preview page

Build one self-contained HTML file: inline CSS and JS, no network, no
dependencies. Write it to a temporary folder outside the repo (the session
scratchpad, or a `ui-refresh-preview` folder in the system temp folder),
never into the repo.

Its job is to show the app's own 2–3 screens in each of the four styles side
by side, so the user picks by looking. Build it fresh each run from this spec.
Keep the structure below exactly, so the result is the same from run to run.

## Page layout

1. **Toolbar**: sticky at the top, white, 1px bottom border, wraps on narrow
   windows. Title "Pick a style", then these controls in this order:

   | Control | Kind | Values | Default |
   |---------|------|--------|---------|
   | Compare | segmented | Styles · Palettes · One | Styles |
   | Style | select (hidden in Styles view) | the four styles | chunky |
   | Palette | round swatches (primary / accent-1 split diagonally) | every palette | current |
   | Mode | segmented | Light · Dark · Both | Light |
   | Screen | select | each screen's name | first |
   | Width | segmented | Phone (375px) · Desktop (760px) | Desktop |
   | Roundness | range 0–1.6, step 0.1 | multiplies every radius | 1 |
   | Density | segmented | Compact 0.8 · Regular 1 · Roomy 1.2 | 1 |

   At the right: an output showing "No pick yet" or "Style · Palette", and a
   **Copy pick** button. It copies
   `ui-refresh pick: style=<id> (<name>), palette=<id> (<name>), roundness=<n>, density=<n>`,
   and falls back to a `prompt()` when the clipboard is blocked.

2. **Stage**: frames side by side in one horizontally scrolling row (Styles
   and Palettes views), or wrapping rows (One view). Each frame is the chosen
   width. Styles view shows one frame per style in the current palette.
   Palettes view shows one frame per palette in the current style. One view
   shows the current style and palette only. "Both" mode doubles each frame
   into light and dark.

3. **Hint line** under the stage: press buttons and cards to feel each style;
   the ratio in each frame is the weakest contrast in that palette (targets
   4.5 for text, 3 for edges); "Pick this" marks a choice; Copy pick copies it.

Page chrome uses its own neutral colours (`#e9ebef` page, white bars, `#1b1f24`
ink, system font 14px). It never takes the palette's colours.

## A frame

- **Head row**: the style name (or the palette name in Palettes view), with
  " (your app today)" when this is the current style with the current palette;
  the mode; the weakest contrast ratio, in red with the failing pair's name
  when it is below target, plus "+N more" when several fail. Hovering the
  ratio shows every pair as a tooltip. Last, a "Pick this" / "Picked" button.
  A picked frame gets a 3px dark outline.
- **Body**: a root element with `data-style` and `data-theme`, carrying the
  palette's CSS variables, `--rk` (roundness) and `--dk` (density). It holds a
  clone of the current screen. Give every cloned `id` a random suffix and
  update the matching `for` attributes, so labels still work in every frame.
- Clicks inside a frame make tabs, chips and nav items behave: the selected
  tab moves, chips toggle `aria-pressed`, and the clicked nav item gets
  `aria-current="page"`.
- The root is a size container. Below 560px wide, the app layout stacks: the
  nav becomes a horizontal scrolling row above the main area.

## State

Keep `{ view, style, palette, theme, screen, width, rk, dk, pick }` in
`localStorage` under a key that includes the page's path. Wrap storage in
try/catch: it is unavailable in some previews, and the page must still work.
Re-render everything on each change. After each render set the global
`__uiRefreshPick` on the window to `null` or to
`{ style, styleName, palette, paletteName, roundness, density, colors: { light, dark } }`,
where `colors` holds the fully resolved palette for each mode.

## Screens

Put each screen in a `<template>` as `<section class="r-screen" data-name="…">`.
Rebuild each from the real code: the same layout, labels, headings and button
text, with made-up data shaped like the app's data. Use only the classes
below. Inline styles are allowed for layout and size (widths, grid columns,
alignment, gaps), never for colour or type. If a piece can't be expressed
(a custom chart, a bespoke widget), approximate it and tell the user.

| Group | Classes |
|-------|---------|
| Layout | `r-app` (nav + main side by side), `r-nav`, `r-nav-section` (heading in the nav), `r-nav-item` with `aria-current="page"`, `r-brand`, `r-main`, `r-header`, `r-stack`, `r-row`, `r-grid`, `r-spacer`, `r-divider` |
| Text | `r-h1`, `r-h2`, `r-h3`, `r-text`, `r-muted`, `r-caption`, `r-kicker`, `r-link`, `r-num`, `r-mono`, `r-strong`, `r-sr-only` |
| Buttons | `r-btn` + `r-btn--primary` / `--secondary` / `--ghost` / `--danger`; sizes `--sm` / `--lg`; `--block`; the `disabled` attribute |
| Surfaces | `r-card`, `r-card--press` (tappable), `r-hero` (a band in primary; as the first child of a card it becomes the card's top band), `r-panel` + `r-panel-title`, `r-notice` + `--info` / `--success` / `--warning` / `--danger` |
| Forms | `r-field` > `r-label` + (`r-input` / `r-select` / a textarea with `r-input`) + `r-hint` (`r-hint--danger`); `r-input--sm`; `r-input-group` (input with a leading `r-icon` and/or trailing `r-btn`); `r-check`; `r-switch` (checkbox with `role="switch"`) |
| Choice | `r-tabs` > `r-tab` with `aria-selected`; `r-chips` > `r-chip` buttons with `aria-pressed` |
| Data | `r-table` inside `r-table-wrap`; `r-badge` + `--success` / `--warning` / `--danger` / `--info` / `--neutral` (+ `r-badge--dot`); `r-pill`; `r-stat` > `r-stat-value` + `r-stat-label` (`r-stat--alert`); `r-avatar` (`--lg`); `r-progress` > `span` with a width |
| Art | `r-icon` (16px inline svg, `currentColor`); `r-icon-chip` + `--1` / `--2` / `--3` / `--primary` / `--sm`; `r-art` (the app's own mascot or illustration as inline svg using the palette variables) |
| Empty | `r-empty` > (`r-empty-art` or `r-art`) + `r-h3` + `r-muted` |

## Shared CSS (every style)

Write the shared rules once, all driven by variables, so a style only sets
variables and a few overrides.

- Spacing unit `--sp` = 8px × `--dk`. Every radius = its token × `--rk`.
- Root: page background, foreground text, body font, 14px / 1.5, min-height
  480px.
- `r-app` grid: 172px nav + 1fr main. The nav uses the card colour with a
  right border in `line`. Nav items are muted text; hover and current get
  `primary-soft`, and current is bold in `accent-text`.
- Headings use the head font and weight; sizes come from `--h1/--h2/--h3`,
  defaulting to 26/19/16px.
- Buttons: height `--btn-h`, border `--bw` solid, inline-flex, nowrap.
  Primary is filled with `primary` and `primary-fg` text; danger uses `danger`
  text. Small is −8px tall, large +8px. Disabled is 50% opacity, with no
  shadow and no transform.
- Focus: a 3px `focus` outline, offset 2px, on every interactive piece.
- Cards: card colour, card radius, 2 × `--sp` padding. Table wrap: card colour,
  radius, overflow auto. Rows are 13px, separated by `line`, and never get
  taller in any style.
- Inputs: height `--btn-h`, a `border-input` edge, input radius. Switch: a
  38×22 pill that fills with primary when on.
- Badges, notices and the alert stat tint their status colour onto the card
  (about 12–16% mix) and use the status colour as text or edge.
- Avatar, icon chip and empty-state art sit on the accent colours with `ink`
  text. The empty art is a 64px circle with two small `ink` eyes.
- Under `prefers-reduced-motion`, remove every transform.

## Per-style rules

Read the style's file in `references/styles` for its tokens. In the preview each style is a
`[data-style="<id>"]` block that sets the variables and the overrides below.

| id | Name | Key preview rules |
|----|------|-------------------|
| `chunky` | Chunky tactile | Rounded heading face 800, 2px borders, radii 12/14/10, `--btn-h` 40. Buttons, cards, table wraps, the selected tab, the selected chip and the current nav item get a 2px `lip` border and a hard `0 4px 0 lip` shadow (3px on small pieces). Primary uses `primary-edge` / `primary-lip`. On press, move down by the lip depth and drop the shadow. Ghost stays flat. Tabs sit in a `muted-surface` track. |
| `soft` | Soft calm | 600 headings, −0.01em tracking, 1px borders, radii 999/20/14, `--btn-h` 44. Cards and the primary button get the soft shadow (a tinted blur in light, a dark blur in dark). Secondary buttons are `primary-soft` with `accent-text`. Hover lifts 1px; press scales to .98. Inputs are filled with `muted-surface`. Tabs are a pill track with a white selected pill. No nav border. |
| `flat` | Flat sharp | 600 headings, sizes 20/16/14, 1px borders, radii 4 (badges 2), `--btn-h` 32, spacing × 0.85, tabular numbers. Cards and table wraps get a 1px `line` border and no shadow. Tabs are underline tabs with a 2px primary bar. Table headers are uppercase 11px on `muted-surface`, with zebra rows. Labels are uppercase 12px and muted. The current nav item gets a 3px inset primary bar. |
| `editorial` | Editorial | Serif headings (`"Iowan Old Style"`, Palatino, `ui-serif`, Georgia), sizes 34/24/18, body 15px / 1.6, radius 0, `--btn-h` 44, roomier screen padding. Buttons are uppercase and tracked with an ink border; primary is solid ink, inverting on hover; ghost is underlined. Cards are unboxed with a top hairline in `foreground`. Inputs have a bottom border only. Tabs, nav and badges use underlines or outlines instead of fills. |

## Palettes

Hold palettes in a `PALETTES` object `{ id: { name, light, dark, accents: [3], ink } }`.

Required keys per mode: `background`, `card`, `foreground`, `muted`
(secondary text, not a surface), `line`, `borderInput` (3:1 edge), `primary`,
`accentText` (primary-coloured text on cards, often lighter in dark mode).

Optional keys, and how to derive them when they are missing:

| Key | Derivation |
|-----|------------|
| `primaryFg` | white if it reaches 4.5:1 on primary, else `#111111` |
| `primaryLip` | primary mixed 42% toward black |
| `primaryEdge` | `primaryLip` |
| `primarySoft` | card mixed toward primary: 10% light, 22% dark |
| `lip` | light: `line` 4% toward black; dark: background 50% toward black |
| `mutedSurface` | card toward foreground: 4% light, 6% dark |
| `focus` | primary (light), `accentText` (dark) |
| status | light: success `#137a46`, warning `#a05a00`, danger `#c0262d`, info `#1f5fbf`; dark: `#5fd39a`, `#ffb84d`, `#ff8a8a`, `#82b4ff` |
| `accent1Lip` | accent 1 mixed 35% toward black |

Fill `current` from the repo: the app's existing colours, light and dark, in
hex or `rgb()`, with any alpha flattened onto the card colour. Keep the real
values even when they fail contrast: the frame then shows the failure, and you
tell the user it is a problem in the app today. Map extra app tones to the
nearest key and say so.

Preset palettes (light then dark: background, card, foreground, muted, line,
borderInput, primary, accentText; then accents and ink). In dark mode, also set
`primaryEdge` = dark `accentText`, plus the listed `lip`.

| id | Light | Dark | Accents · ink |
|----|-------|------|---------------|
| `ocean` | `#eff6fb #ffffff #0e2433 #4a6273 #c8dce8 #6c8899 #0f6e8c #0c6481` | `#091920 #11272f #e6f4f8 #9bb8c3 #284752 #6b919e #0f6e8c #6fd0ec`, lip `#040c10` | `#ffd166 #ff6f91 #5ad1c6` · `#0e2433` |
| `forest` | `#f2f7f2 #ffffff #14261b #4d6255 #cfe0d3 #6f8a78 #1d7a46 #17693b` | `#0d1912 #15261c #e7f3ea #9bb5a3 #2b4635 #6f9580 #1d7a46 #7fd6a2`, lip `#060d09` | `#f6c945 #ff9671 #7cc7ff` · `#14261b` |
| `ember` | `#fff6f0 #ffffff #2a1a12 #6c5447 #f0d8c8 #9a7a66 #c2410c #b03a0a` | `#1a110c #271a13 #fbeee6 #c2a898 #4a3226 #a0806b #c2410c #ffab7a`, lip `#0e0805` | `#ffd23f #5ec2b7 #b39ddb` · `#2a1a12` |
| `plum` | `#f7f3fc #ffffff #22173a #5f5475 #ded3ee #80729a #6d34b8 #62309f` | `#140e20 #1f1630 #efe8fb #aea2c4 #3a2d55 #8d7fae #7a3fcc #c8a6ff`, lip `#0a0612` | `#ffcf5c #ff8fa3 #7ee0c3` · `#22173a` |
| `graphite` | `#f5f5f4 #ffffff #1c1c1b #5e5e5b #deddda #85847f #26262a #26262a` | `#121212 #1c1c1d #ededec #a3a3a0 #333334 #80807d #ededec #ededec`, primaryFg `#121212`, primaryLip `#8a8a87`, lip `#050505` (no primaryEdge override) | `#f5c542 #ef8b74 #8fc9a7` · `#1c1c1b` |

Remove a preset whose primary or accents are within a shade of `current`.

## Contrast check

Use WCAG relative luminance: channel/255, then linearise (≤ 0.03928 → /12.92,
otherwise ((c+0.055)/1.055)^2.4), then 0.2126 R + 0.7152 G + 0.0722 B. The
ratio is (L1 + 0.05) / (L2 + 0.05). Check these pairs for each palette and
mode, and show the one with the lowest ratio ÷ target:

| Pair | On | Target |
|------|----|--------|
| foreground | card | 4.5 |
| muted | card | 4.5 |
| muted | background | 4.5 |
| primaryFg | primary | 4.5 |
| accentText | card | 4.5 |
| borderInput | card | 3 |
| success, warning, danger | card | 4.5 |
| focus | background | 3 |

## Check before showing it

Open the page in a browser. The toolbar and frames must render, with no
console errors. Switch through every style, light and dark, phone and desktop,
and every screen. Press a button in the chunky frame: it should sink. Set a
pick and read the `__uiRefreshPick` global as JSON. A page of unstyled
text means the CSS is broken: fix it before showing the user.
