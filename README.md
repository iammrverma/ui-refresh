# ui-refresh

A Claude Code plugin that restyles an existing app's UI.

It reads your codebase, rebuilds two or three of **your own screens** in a
local preview page, and shows them side by side in four styles:

- **Chunky tactile**: solid edges, a hard lip under buttons and cards that sinks when you press.
- **Soft calm**: rounded, airy, soft shadows, pill buttons.
- **Flat sharp**: hairlines, small radii, dense, no shadows.
- **Editorial**: serif headings, big type, whitespace, hairline rules.

Each style comes with several palettes (including your current brand colours),
light and dark mode, phone and desktop width, roundness and density controls,
and a contrast check on every palette. You pick by looking, then the skill
applies the pick: tokens and shared components first, screenshots for your
approval, then every screen, then a full check.

![The preview page comparing one app's dashboard in all four styles](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/compare-styles-light.png)

![35-second demo: /ui-refresh reads the repo, builds the preview, a style is picked, and it rolls out on a local branch](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/ui-refresh-demo.webp)

The demo above: `/ui-refresh` reads the repo, builds the preview, you pick a
style, and it rolls out on a local branch.

| Chunky tactile | Soft calm |
|---|---|
| ![Chunky tactile, Ember palette](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/style-chunky.png) | ![Soft calm, Ocean palette](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/style-soft.png) |
| **Flat sharp** | **Editorial** |
| ![Flat sharp, Graphite palette, dark](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/style-flat.png) | ![Editorial, Forest palette](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/style-editorial.png) |

<details>
<summary>More screenshots: dark mode, palettes, picking</summary>

![All four styles in dark mode](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/compare-styles-dark.png)
![Chunky tactile in each palette](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/palettes-chunky.png)
![A style and palette picked, ready to copy back to Claude](https://raw.githubusercontent.com/iammrverma/ui-refresh/media/screenshots/picked.png)

</details>

The screens shown belong to a made-up invoicing app used for the demo.

Works with Tailwind (v3 and v4), shadcn/ui, plain CSS and CSS modules,
styled-components / Emotion, MUI / Chakra / Mantine themes, React Native
(including Expo) and Flutter.

## Install

From the [iammrverma marketplace](https://github.com/iammrverma/skills), which lists all my plugins:

```
/plugin marketplace add iammrverma/skills
/plugin install ui-refresh@iammrverma
```

Or straight from this repo:

```
/plugin marketplace add iammrverma/ui-refresh
/plugin install ui-refresh@ui-refresh
```

To try it from a local clone:

```
/plugin marketplace add /path/to/ui-refresh
/plugin install ui-refresh@ui-refresh
```

## Use

In the repo you want to restyle:

```
/ui-refresh
```

or just ask: "refresh the UI of this app", "make it feel chunky and tactile",
"show me some style options for this dashboard".

## What it will and won't do

- The preview page is written to a temporary folder, never into your repo.
- Nothing in the repo changes until you have picked a style and approved the
  foundation screenshots.
- Work happens on a local branch `ui-refresh/<style>`. It commits there and
  never pushes, merges or publishes.
- Labels, headings, `aria-*`, roles and test IDs stay as they are; dense tables
  keep their row height; contrast, focus, reduced motion and print are checked.
- No new dependencies unless you agree to one.

## Layout

```
.claude-plugin/        plugin and marketplace manifests
skills/ui-refresh/
  SKILL.md             the workflow
  references/          recon, guardrails, rollout, per-stack recipes, one file per style,
                       and preview.md: the spec Claude builds the side-by-side preview from
```

The README's screenshots and demo animation live on the `media` branch, so
the plugin itself ships only what it needs.

## Adding a style

1. Add `references/styles/<id>.md` with its variables, colour roles and pieces.
2. In `references/preview.md`, add a row to the per-style rules table saying
   how the style treats the `r-*` classes in the preview.

## License

MIT
