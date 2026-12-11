# Chunky tactile

Pieces look like physical keys: a solid edge, a hard lip underneath with no
blur, and they sink into the lip when pressed. Cheerful, confident, a little
playful. Suits consumer apps, internal tools that want warmth, onboarding.

Avoid when the user wants calm, luxury or very high density everywhere.

## Variables

| Token | Value |
|-------|-------|
| Border width | 2px |
| Radius | buttons 12px, cards 14px, inputs 10px, chips 999px |
| Lip depth | 4px (buttons, cards), 3px (small pieces: chips, tabs) |
| Shadow | `0 <lip> 0 <lip colour>`: no blur, no spread |
| Heading type | rounded system face (`ui-rounded`, `SF Pro Rounded`), 800 weight |
| Body type | system face, 400/500; buttons 700 |
| Button height | 40px default, 32px small, 48px large |

## Colour roles

- `lip`: a darker shade of the line colour (light) or near-black (dark).
- `primary-lip`: primary darkened about 40%.
- `primary-edge`: in dark mode a light tint of primary as a 2px border, so the
  button shape reaches 3:1 against a dark card.
- 2–3 loud accents (sun, coral, lime style) for decoration, with dark text on
  them. Never used as status colours.

## Pieces

- **Primary / outline / destructive buttons:** border + lip. On `:active`
  `translateY(<lip>)` and the shadow goes to none. Hover brightens slightly.
- **Soft / ghost buttons:** flat, 1px press.
- **Cards:** border + lip. Only clickable cards sink when pressed.
- **Inputs:** 2px border in `border-input`, no lip. Focus: 3px ring.
- **Tabs, segmented controls, toggles, chips:** the selected item gets the lip;
  the others are flat.
- **Tables:** chunky container only; rows flat with 1px dividers.
- **Dialogs:** chunky card with a bigger lip (6px).
- **Disabled:** flat, no lip, 50% opacity.
- **Empty states:** room for a small original character or illustration.

## Web snippet (Tailwind v4)

```css
@utility chunky {
  border: 2px solid var(--lip);
  box-shadow: 0 4px 0 var(--lip);
}
@utility chunky-press {
  transition: transform 70ms, box-shadow 70ms;
  &:active { transform: translateY(4px); box-shadow: 0 0 0 var(--lip); }
  @media (prefers-reduced-motion: reduce) { &:active { transform: none; } }
}
@media print { .chunky { box-shadow: none; } }
```

React Native: see the pressable recipe in the stacks reference.
