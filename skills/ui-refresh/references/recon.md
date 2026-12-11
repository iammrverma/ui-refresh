# Reading the repo

Goal: know enough to rebuild 2–3 screens faithfully and to say exactly which
files the foundation will touch. Read excerpts; don't read every screen.

## 1. Find the apps

A repo can hold several UIs (web, mobile, admin, docs site). List them from:

- JavaScript project files (at the root and in each sub-project) that name
  React, Next, Vite, React Native, Expo, Vue, Svelte or Angular.
- Other stacks: a Flutter project file, an Xcode project (SwiftUI), an
  Android project with Compose, Rails views, or `templates/` with Django or
  Jinja.

Ask which apps to include only if there is more than one and the request did
not say.

## 2. Styling system, per app

| Look for | Means |
|----------|-------|
| A Tailwind config file, or Tailwind brought into CSS with a theme block | Tailwind (v3 config file, v4 CSS-first) |
| A shadcn/ui config file with a style set | shadcn/ui: shared pieces in `components/ui/` |
| Radix UI, Headless UI, React Aria | Unstyled primitives, styled locally |
| MUI, Chakra UI, Ant Design, Mantine | Theme object: restyle through the theme, not per component |
| styled-components, Emotion | Theme provider + styled pieces |
| `*.module.css`, `*.scss` | CSS modules / Sass variables |
| `StyleSheet.create`, `constants/theme.ts`, `nativewind`, `tamagui` | React Native styling |
| `ThemeData`, `ColorScheme` | Flutter theme |

Then find:

- **Tokens:** where colours, radius, spacing and fonts are defined (CSS
  variables, theme file, Tailwind theme). Note light and dark values.
- **Dark mode:** class on `<html>` (`.dark`), `prefers-color-scheme` media
  query, `useColorScheme()`, a theme provider prop.
- **Shared pieces:** the folder of buttons, cards, inputs, dialogs. List each
  with its file.
- **Hand styling:** count style written inside screens rather than in tokens
  or shared pieces. Exclude the token file(s) and the shared-components folder,
  or the count measures the wrong thing. Raw colours are only half of it; also
  count arbitrary values and one-off structural classes. Search the screen
  files (`.tsx`, `.jsx`, `.vue`, `.svelte`) in the app's source folder for
  this pattern and count the matching lines, leaving out the token file, the
  shared-components folder (such as `components/ui/`) and test files:

  `#[0-9a-fA-F]{3,8}\b|rgba?\(|bg-(white|black)|text-(white|black)|shadow-(sm|md|lg|xl|\[)|rounded-\[|border-[234]\b|\[(#|var\()`

  Also search for the repo's own style utilities and custom colour names (for
  example `chunky`, `bg-brand-*`, accent token names) once you know them from
  the token file, with the same exclusions. Report the count and the number of
  files. In an app that already has a custom look, many hits are that look
  itself: they still mark screen work if the user picks a different style. Dozens of hits
  across many screens mean real screen work in the rollout, not a reskin.

- **Current look:** say plainly which of the four styles the app is closest to
  today (chunky tactile, soft calm, flat sharp, editorial, or "none / default
  library look"). This decides how the preview is labelled.
- **Shared tokens across apps:** note when two apps (say web and mobile)
  mirror the same palette or a shared folder holds the tokens. Restyling one
  of them alone splits the brand. If the user has not said which apps are in
  scope, ask; if they have, keep their scope and flag the split in the summary.

## 3. Brand

- Primary brand colour(s) from tokens, logo files, the web app's theme
  colour, the mobile app's splash colours, favicon.
- Logo files and where they are used (`img` tags, images referenced in code).

## 4. Pick the preview screens

Choose 2–3 that between them use most shared pieces:

- a **form** (inputs, selects, toggles, primary and secondary buttons): prefer
  the richest real form (a create or edit screen) over a two-field entry
  form,
- a **list or table** (rows, badges, filters, empty state),
- a **home or dashboard** (cards, stats, navigation).

A recognisable screen the user sees every day beats an obscure complete one;
when in doubt, take the one users see most and mention the alternative.

When screens differ by role, rebuild each one as the role that uses it most,
and say which role in the summary. Put at least one screen inside the app's
shell (`r-app` with its nav), so the user sees navigation in each style; the
others can be content only.

Copy that belongs to the app (labels, headings, placeholders, empty-state
text) is kept as written. Values that would come from data (names, emails,
IDs, amounts) are invented.

Read each one's component and the shared pieces it uses, enough to copy its
layout, labels, headings and button text.

## 5. Checks

From the project's scripts and continuous integration config: `test`, `typecheck`, `lint`,
`build`, end-to-end specs. Now, run typecheck, lint and unit tests (write
"none" for any the app doesn't have), and record the result. Build and
end-to-end specs belong to the final check; run them now too only if they
take under about two minutes. Never run, at recon or later, a check that
resets or writes to a database, starts external services or needs an
account, unless the user says to; list it as skipped and why. Build output
and other files git ignores do not count as changing the repo. Note
tests that query by text, role, class name or test ID: they constrain what the
restyle may change.

Also note the project's own instructions for assistants and contributors
that affect UI work, such as "read the framework docs first" or "no new
libraries".

## Recon summary shape

```
Apps: web (Vite + React + Tailwind v4, shadcn), mobile (Expo, StyleSheet)
Tokens: web/src/index.css (:root / .dark) · mobile/src/theme.ts
Shared pieces: web/src/components/ui/{button,card,input,...} · mobile/src/components/ui/...
Hand styling: ~140 raw colours and arbitrary values across 38 screen files
Current look: closest to flat sharp (default shadcn)
Shared tokens: web and mobile mirror the same palette (ask whether to restyle both)
Brand: primary #1A5FD0, logo web/src/assets/logo.svg
Preview screens: New customer (richest form), Orders (table + filters), Home (dashboard): the three screens staff use daily
Checks: web test ✓ typecheck ✓ build ✓ · mobile typecheck ✓ lint ✗ (fails before we start: …)
Constraints: tests query by role/label; project instructions say no new libraries
```
