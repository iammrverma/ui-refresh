# Tokens and pieces per stack

Put the style in tokens and shared pieces. Screens should only reference
tokens and shared components afterwards.

Token names used below (rename to match the repo's existing names; keep
existing names working):

`background, card, foreground, muted-foreground, line, border-input, lip,
primary, primary-foreground, primary-lip, primary-edge, primary-soft,
accent-text, success, warning, danger, info, radius, border-w, lip-depth`

## Tailwind v4 (CSS-first)

```css
:root {
  --background: #f4f8ff; --card: #ffffff; --foreground: #10243a;
  --line: #c9d9ec; --border-input: #6f88a3; --lip: #c9d9ec;
  --primary: #1a5fd0; --primary-foreground: #ffffff; --primary-lip: #0d3577;
  --radius: 12px;
}
.dark {
  --background: #0b1626; --card: #13243b; --foreground: #eaf2ff;
  --line: #2a4566; --border-input: #6d8bb0; --lip: #050c16;
  --accent-text: #8cc0ff; --primary-edge: #8cc0ff;
}
@theme inline {
  --color-background: var(--background);
  --color-card: var(--card);
  --color-primary: var(--primary);
  --color-primary-lip: var(--primary-lip);
  --color-lip: var(--lip);
  --color-border-input: var(--border-input);
  --radius-lg: var(--radius);
}
```

Style utilities go in `@utility` blocks (see the style files). Shared pieces
built with `cva` (shadcn) get the style in their variant strings: change the
base and each variant, keep variant names.

## Tailwind v3

Same CSS variables in `:root` / `.dark` inside `@layer base`; map them in
`tailwind.config` → `theme.extend.colors` (`lip: 'var(--lip)'`) and
`boxShadow` (`chunky: '0 4px 0 var(--lip)'`). Use `plugin(({ addUtilities }))`
for `chunky-press`.

## Plain CSS, CSS modules, Sass

Variables in `:root` and the dark selector the app already uses. Pieces in
the shared component stylesheets. Sass variables that are compiled away can't
switch theme at runtime: move theme colours to CSS variables, keep Sass for
static values.

## Component-library themes (MUI, Chakra, Mantine, Ant)

Change the theme object: palette, `shape.borderRadius`, typography, and
component overrides (`components.MuiButton.styleOverrides`,
`theme.components.Button.baseStyle`, …). The press effect goes in the
override's `&:active`. Don't fork the library's components.

## styled-components / Emotion

Extend the theme object (light and dark), then update the shared styled pieces.
Build the lip and press in a shared `css` helper that reads the theme: a hard
box shadow `0 <lip depth>px 0 <lip colour>` with no blur; on `:active`, move
down by the lip depth and drop the shadow; under
`prefers-reduced-motion: reduce`, keep the colour change and drop the move.

## React Native (StyleSheet, Expo)

Tokens in the theme constants file, as `Colors.light` / `Colors.dark` with the
same keys, plus structural constants (`Radius`, `BorderWidth`, `Lip`).

Hard lip without blur, on both platforms:

```ts
export function lipShadow(color: string, depth = Lip) {
  if (Platform.OS === 'ios') {
    return { shadowColor: color, shadowOffset: { width: 0, height: depth }, shadowOpacity: 1, shadowRadius: 0 };
  }
  // Android elevation always blurs; draw the lip as a bottom border instead.
  if (Platform.OS === 'android') {
    return { borderBottomWidth: BorderWidth + depth, borderBottomColor: color };
  }
  return { boxShadow: '0 ' + depth + 'px 0 ' + color };
}
```

(Recent React Native versions support the `boxShadow` style prop on all
platforms; prefer it when the repo's version does.)

Press sink, honouring reduced motion (react-native-reanimated if the repo has
it; otherwise `Animated` from react-native and `AccessibilityInfo.isReduceMotionEnabled`):

```tsx
export function usePressSink(depth = Lip) {
  const reduced = useReducedMotion();
  const y = useSharedValue(0);
  const style = useAnimatedStyle(() => ({ transform: [{ translateY: y.value }] }));
  return {
    style,
    onPressIn: () => { if (!reduced) y.value = withTiming(depth, { duration: 70 }); },
    onPressOut: () => { y.value = withTiming(0, { duration: 110 }); },
  };
}
```

A shared `ChunkyPressable` wraps `Pressable` with the border, the lip (removed
while held or disabled), `marginBottom: depth` so layout doesn't jump, and the
sink style. Buttons, tappable cards, chips and segmented controls use it.

Soft and flat styles in React Native: soft uses `shadowRadius` 12–16 with low
opacity and `elevation` 3–4; flat uses `StyleSheet.hairlineWidth` borders and
no shadow.

## Flutter

`ThemeData` with `ColorScheme.fromSeed` adjusted by hand for both brightness
values; component themes (`FilledButtonThemeData`, `CardTheme`,
`InputDecorationTheme`). A chunky piece is a `Container` with a bottom
`BoxShadow(offset: Offset(0, depth), blurRadius: 0)` and an
`AnimatedSlide`/`Transform.translate` on press.

## Dark mode

Use the mechanism the app already has. If there is none and the user wants
dark mode, add it through the same token layer (a `.dark` class or
`prefers-color-scheme`) and say so as a separate change.
