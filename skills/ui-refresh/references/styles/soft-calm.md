# Soft calm

Rounded, airy, quiet. Soft layered shadows, tinted surfaces, pill buttons.
Feels friendly and unhurried. Suits wellbeing, consumer finance, booking,
anything where users may be anxious.

Avoid for dense data tools where every row counts.

## Variables

| Token | Value |
|-------|-------|
| Border width | 0 on cards (1px tinted line on inputs) |
| Radius | buttons 999px, cards 20px, inputs 14px |
| Shadow | `0 1px 2px rgb(0 0 0 / .05), 0 8px 24px -6px rgb(<primary> / .18)` |
| Shadow (dark) | `0 1px 0 rgb(255 255 255 / .04) inset, 0 8px 24px rgb(0 0 0 / .35)` |
| Heading type | system face, 600, slight negative tracking (-0.01em) |
| Spacing | 1.25× the current spacing on cards and sections |
| Button height | 44px default |

## Colour roles

- Page: a very light tint of primary (light), deep desaturated primary (dark).
- Surfaces: white / one step lighter than the page in dark.
- `primary-soft`: primary at about 12% on the surface, for selected states and
  secondary buttons.
- Accents muted (pastel); status colours stay saturated enough for contrast.

## Pieces

- **Primary button:** solid primary, pill, soft shadow. Hover lifts
  (`translateY(-1px)`, stronger shadow); active `scale(.98)`.
- **Secondary:** `primary-soft` fill, primary text, no shadow.
- **Cards:** no border, soft shadow, 20px radius, generous padding.
- **Inputs:** tinted fill, 1px `border-input`, focus ring 3px of primary at 35%.
- **Tabs / segmented:** pill track with a white sliding pill for the selected item.
- **Tables:** no outer border; header row on a tint; rows separated by space
  or a hairline, keeping their height.
- **Disabled:** 45% opacity, no shadow.
- Motion: 150–200ms ease-out; reduced motion removes lift and scale.
