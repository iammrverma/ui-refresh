# Flat sharp

Crisp, precise, dense. Hairline borders, small radii, no shadows, strong focus.
Feels like a professional tool. Suits admin panels, developer tools, data-heavy
dashboards, back-office software.

Avoid when the user wants warmth or personality.

## Variables

| Token | Value |
|-------|-------|
| Border width | 1px everywhere |
| Radius | 4px (buttons, inputs, cards), 2px (badges) |
| Shadow | none; dialogs and menus get `0 8px 24px rgb(0 0 0 / .12)` only |
| Heading type | system face, 600, normal tracking; small caps-style labels: 11–12px, 600, uppercase, +0.04em |
| Numbers | `font-variant-numeric: tabular-nums` |
| Spacing | 0.85× the current spacing; compact row heights stay as they are |
| Button height | 32px default, 28px small |

## Colour roles

- Neutral greys carry most of the UI; primary is used for the main action,
  links, selection and focus only.
- `line`: a light grey that is visible (about 1.5:1); `border-input` reaches 3:1.
- Status colours as small solid badges or a 3px left bar on rows.

## Pieces

- **Primary button:** solid primary, 4px radius, no shadow. Active: darken 8%.
- **Secondary:** 1px border, neutral text, white fill.
- **Ghost:** text only, hover background.
- **Cards / panels:** 1px border, no shadow, header row separated by a line.
- **Inputs:** 1px border, focus: 2px primary outline, no glow.
- **Tabs:** underline tabs, 2px primary bar under the selected one.
- **Tables:** zebra or hairline rows, sticky header with uppercase labels.
- **Disabled:** grey fill, grey text, no opacity tricks.
- Motion: colour-only transitions, 100ms.
