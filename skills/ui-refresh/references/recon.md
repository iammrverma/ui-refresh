# Reading the repo

Goal: know enough to rebuild 2–3 screens faithfully and to say exactly which
files the foundation will touch. Read excerpts; don't read every screen.

## 1. Find the apps

A repo can hold several UIs (web, mobile, admin, docs site). List them from:

- `package.json` files (root and workspaces): `react`, `next`, `vite`,
  `react-native`, `expo`, `vue`, `svelte`, `@angular/core`.
- Other stacks: `pubspec.yaml` (Flutter), `*.xcodeproj` / `Package.swift`
  (SwiftUI), `build.gradle` with Compose, `Gemfile` with Rails views,
  `templates/` with Django or Jinja.

Ask which apps to include only if there is more than one and the request did
not say.

## 2. Styling system, per app

| Look for | Means |
|----------|-------|
| `tailwind.config.*`, or `@import "tailwindcss"` / `@theme` in CSS | Tailwind (v3 config file, v4 CSS-first) |
| `components.json` with `"style"` | shadcn/ui: shared pieces in `components/ui/` |
| `@radix-ui/*`, `@headlessui/*`, `react-aria` | Unstyled primitives, styled locally |
| `@mui/*`, `@chakra-ui/*`, `antd`, `@mantine/*` | Theme object: restyle through the theme, not per component |
| `styled-components`, `@emotion/*` | Theme provider + styled pieces |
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
  count arbitrary values and one-off structural classes:

```bash
# Run from the app folder. Adjust the two exclusions to the token file and shared folder.
PAT='#[0-9a-fA-F]{3,8}\b|rgba?\(|bg-(white|black)|text-(white|black)|shadow-(sm|md|lg|xl|\[)|rounded-\[|border-[234]\b|\[(#|var\()'
git grep -nE "$PAT" -- 'src/**/*.tsx' 'src/**/*.jsx' 'src/**/*.vue' 'src/**/*.svelte' \
  ':!src/index.css' ':!src/components/ui/**' ':!**/__tests__/**' ':!**/*.test.*' | wc -l
# Without git (quote the globs in zsh):
grep -rnE "$PAT" src --include='*.tsx' --include='*.jsx' --exclude-dir=ui --exclude-dir=__tests__ \
  --exclude='index.css' --exclude='*.test.*' | wc -l
```

  Also grep for the repo's own style utilities and custom colour names (for
  example `chunky`, `bg-brand-*`, accent token names) once you know them from
  the token file, with the same exclusions. Report the count and the number of
  files. In an app that already has a custom look, many hits are that look
  itself: they still mark screen work if the user picks a different style. Dozens of hits
  across many screens mean real screen work in the rollout, not a reskin.

- **Current look:** say plainly which of the four styles the app is closest to
  today (chunky tactile, soft calm, flat sharp, editorial, or "none / default
  library look"). This decides how the preview is labelled.
- **Shared tokens across apps:** note when two apps (say web and mobile)
  mirror the same palette or a shared package holds the tokens. Restyling one
  of them alone splits the brand. If the user has not said which apps are in
  scope, ask; if they have, keep their scope and flag the split in the summary.

## 3. Brand

- Primary brand colour(s) from tokens, logo files, `manifest.json`,
  `app.json` splash colours, favicon.
- Logo files and where they are used (`img` tags, `require()` of PNGs).

## 4. Pick the preview screens

Choose 2–3 that between them use most shared pieces:

- a **form** (inputs, selects, toggles, primary and secondary buttons): prefer
  the richest real form (a create or settings screen) over sign-in when
  sign-in has only two fields,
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

From `package.json` scripts and CI config: `test`, `typecheck`, `lint`,
`build`, end-to-end specs. Now, run typecheck, lint and unit tests (write
"none" for any the app doesn't have), and record the result. Build and
end-to-end specs belong to the final check; run them now too only if they
take under about two minutes. Never run, at recon or later, a check that
resets or writes to a database, starts external services or needs
credentials, unless the user says to; list it as skipped and why. Output that
git ignores (`dist/`, caches) does not count as changing the repo. Note
tests that query by text, role, class name or test ID: they constrain what the
restyle may change.

Also note project instructions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`)
that affect UI work, such as "read the framework docs first" or "no new
dependencies".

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
Constraints: tests query by role/label; CLAUDE.md says no new dependencies
```
