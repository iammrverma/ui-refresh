# Editorial

Typography leads. Serif display headings, a strong type scale, lots of
whitespace, hairline rules instead of boxes, restrained colour. Feels
considered and premium. Suits content sites, portfolios, reports, high-end
consumer products.

Avoid for dense data entry; it can be adapted (smaller scale) for dashboards
that are mostly reading.

## Variables

| Token | Value |
|-------|-------|
| Border width | 1px hairlines; cards mostly unboxed |
| Radius | 0–2px |
| Shadow | none |
| Heading type | serif display (`ui-serif`, `Georgia`, `"Iowan Old Style"`), 500–600, tight leading (1.1), sizes on a 1.333 scale |
| Body type | system sans 16–17px, line-height 1.6 |
| Labels | small sans, uppercase, +0.08em tracking |
| Spacing | 1.5× section spacing; narrow reading measure (≤ 72ch) |
| Button height | 44px, rectangular |

Use only fonts the system already has, or one the repo already ships; don't
add a new font to the project without the user's yes.

## Colour roles

- Off-white or paper page (`#FAF8F4`-like) and near-black ink in light; deep
  charcoal and warm off-white in dark.
- Primary used sparingly: one accent for links, the main action and highlights.
- Status colours muted but still 4.5:1 as text.

## Pieces

- **Primary button:** solid ink (or primary), square corners, uppercase label
  with tracking. Hover inverts (outline).
- **Secondary:** 1px ink border, transparent.
- **Ghost / links:** underline with offset 3px, thickness 1px, thicker on hover.
- **Cards:** no box; a top hairline rule, a small uppercase kicker, a serif title.
- **Inputs:** bottom border only (1px `border-input`, 2px on focus) or a full
  hairline box in forms with many fields.
- **Tabs:** text tabs with an underline for the selected one.
- **Tables:** hairline rows, serif numbers optional, generous header.
- Motion: subtle fades, 200ms; none under reduced motion.
