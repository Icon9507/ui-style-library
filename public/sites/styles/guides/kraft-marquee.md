---
version: alpha
name: Kraft Marquee
description: "A crafty, flat-and-friendly iOS style for a lettering studio: cool mist-grey canvas, a spaced-caps wordmark, flat teal square tiles, one kraft-tan 'new project' tile, and a putty tab bar with square-ish selection wells. The chrome stays quiet so the content can shout — every thumbnail is a 'built' sign (neon tube, plush, cut paper, sand, marquee bulbs) drawn locally. Teal is for doing, a blue-to-magenta spectrum is for insight."
colors:
  primary: "#3FBDB1"
  accent: "#B72BB0"
  light:
    canvas: "#F1F3F2"
    surface: "#FFFFFF"
    bar: "#E5E5DC"
    bar-well: "#D6D6CB"
    track: "#E2E4E3"
    hairline: "#D9DCDA"
    ink: "#2A2A2C"
    text: "#4A4A4D"
    secondary: "#77777B"
    tertiary: "#A9ABAD"
    teal: "#3FBDB1"
    teal-deep: "#1F9A8E"
    teal-ink: "#1C4F4A"
    teal-well: "#C9E3DC"
    kraft: "#C8AE8D"
    magenta: "#B72BB0"
    magenta-well: "#E3CDE0"
    azure: "#2E86B8"
    violet: "#8E7FD6"
  dark:
    canvas: "#151717"
    surface: "#1F2222"
    bar: "#262825"
    bar-well: "#35372F"
    track: "#2E3131"
    hairline: "#343838"
    ink: "#F1F3F2"
    text: "#D6D8D7"
    secondary: "#9A9C9E"
    tertiary: "#6A6D6F"
    teal: "#45C8BB"
    teal-deep: "#5AD6C9"
    teal-ink: "#0D2C29"
    teal-well: "#1E3F3A"
    kraft: "#A78F70"
    magenta: "#D45ACD"
    magenta-well: "#40243E"
    azure: "#5AA9D6"
    violet: "#A99BE6"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 4.6px }
  display-serif: { fontFamily: New York, fontSize: 50px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  display-spectrum: { fontFamily: New York, fontSize: 66px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2.5px }
  figure: { fontFamily: New York, fontSize: 34px, fontWeight: 400, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 600, lineHeight: 1.2 }
  lead: { fontFamily: SF Pro Rounded, fontSize: 18.5px, fontWeight: 600, lineHeight: 1.25 }
  caps: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 1.1px }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 9px
  swatch: 7px
  tab-well: 6px
  sheet: 26px
  bar-end: 5px
  pill: 9999px
spacing:
  margin: 20px
  tile-size: 94px
  tile-gap: 9px
  grid-gap: 12px
  section-gap: 24px
  head-to-content: 12px
  topbar-height: 44px
  tab-well: 74px
---

# Design System: Kraft Marquee (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Kraft Marquee is a craft table for words. The canvas is a cool mist grey (`#F1F3F2`) that never competes with content; on it sit flat, shadowless blocks of colour that feel like cut card: **teal square tiles** for starting something, a single **kraft-tan tile** for "New project", and a **putty tab bar** (`#E5E5DC`) with square-ish selection wells instead of a floating capsule.

The posters are the emotional centre: lettering that looks *built, not typed* — neon tube on plaster, plush pink letters, red cut paper with a hard shadow, italics in sand, a bulb-framed marquee — all rendered locally with gradients, stacked shadows and Canvas speckle, so the chrome can stay flat.

Type has three voices: a **spaced-caps wordmark**, **rounded sans** for everything functional, and a **serif display** used once per screen — white paper-cut letters with a hard grey edge, or a heavy lowercase `pulse` filled with a blue-to-magenta spectrum.

**Key Characteristics:**
- Mist-grey canvas `#F1F3F2`; flat tiles with 9pt continuous radius and **no shadow, no border**
- Teal `#3FBDB1` tiles with dark-teal ink `#1C4F4A` caps labels and dashed white format outlines
- One kraft tile `#C8AE8D`: ultralight white plus + black spaced caps
- Wordmark: 13pt rounded semibold, 4.6pt tracking, left; outlined 26pt `···` circle right
- Glossy teal capsule pill with 1.5pt white rim — the only object in the chrome with a shadow
- Putty tab bar, edge to edge, 74×54 selection well with 6pt radius; two tabs keep their own tint (magenta, deep teal)

## 2. Color Palette & Roles

### Neutrals
- **Canvas** `#F1F3F2` — the only page background.
- **Surface** `#FFFFFF` — the rounded sheet on the Pulse screen, slider knobs.
- **Bar** `#E5E5DC` / **Bar well** `#D6D6CB` — tab bar and editor tool bar; warm against the cool canvas on purpose.
- **Ink** `#2A2A2C` — figures, row titles, tab glyphs. **Text** `#4A4A4D` — section heads, wordmark, caps labels.
- **Secondary** `#77777B`, **Tertiary** `#A9ABAD` — meta, axis labels, date ranges.

### Action — teal family
- **Teal** `#3FBDB1`: format tiles, bars, slider fill, pill gradient (`#56CDBF → #3FBDB1`).
- **Deep teal** `#1F9A8E`: `STEP n` eyebrow + instruction line, selected swatch ring, readouts, positive deltas.
- **Teal ink** `#1C4F4A`: any text or glyph sitting on a teal tile. **Teal well** `#C9E3DC`: selected state for teal tabs/tools.

### Insight — spectrum family
- **Spectrum** `#2E86B8 → #8E7FD6 → #D49BD8 → #B72BB0`, left to right: display word only.
- **Azure** `#2E86B8`: the one-sentence headline under it. **Magenta** `#B72BB0`: sub-section titles on the sheet, the peak bar, the Pulse tab.

### Material
- **Kraft** `#C8AE8D`: the New-project tile. Never used for text or dividers.

Contrast: Ink on Canvas 13.0:1; Text on Canvas 8.0:1. Deep teal on Canvas is 3.3:1 — bold ≥12.5pt only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 13pt | 600 | +4.6 | Product name / project name in the top bar, all caps |
| Display serif | New York | 50pt | 900 + 400 italic | 0 | White paper-cut title, roman word + italic word |
| Display spectrum | New York | 66pt | 900 | −2.5 | Lowercase gradient word on the insight screen |
| Figure | New York italic | 34pt | 400 | 0 | Stat numerals |
| Section | SF Pro Rounded | 21pt | 600 | 0 | Sentence-case shelf heads |
| Lead | SF Pro Rounded | 18.5pt | 400/600 | 0 | Subtitle, step instruction, insight sentence |
| Caps | SF Pro Rounded | 10–11.5pt | 700 | +1.1 to +2.2 | Tile labels, filters, toggles, stat labels |
| Tab | SF Pro Rounded | 11pt | 600 | 0 | Tab and tool labels |

Principles: caps are for labels on coloured blocks and tiny controls; headings stay sentence case. Serif appears once per screen. Numerals in rows and readouts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Top bar**: 44pt, 20pt margins. Wordmark left; optional pill; 26pt circle with 1.5pt Text-colour stroke and `ellipsis` glyph.
- **Pill**: 30pt tall capsule, teal vertical gradient, 1.5pt white rim, shadow `teal-ink 35% / r2.5 / y2`, `sparkles` + 13pt bold caps tracked +2.6.
- **Format tile**: 94×94, teal, 9pt radius. Centre: dashed white outline (1.6pt, dash 4/3.2) drawn in the format's aspect ratio, two-line caps label overlapping it; 11pt `plus` bottom-right. The custom tile swaps the outline for a pencil glyph.
- **Kraft tile**: 124×124, 30pt ultralight white plus, `NEW PROJECT` 11.5pt caps tracked +2.2 in near-black.
- **Poster tile**: square (grid) or 4:5 (artboard), 9pt radius, no border. Optional overlays: black-34% capsule tag (20pt, 9.5pt caps) bottom-left; 22pt teal sparkle badge top-right for premium styles.
- **Sheet**: white, 26pt top corners, full bleed, 20pt inner margins; sub-heads in magenta 16pt.
- **Tab / tool bar**: putty, flush to the bottom, soft upward shadow `black 7% / r10 / y−4`. Items 21pt filled glyph + 11pt label. Selected = 6pt-radius well in the item's tint family.
- **Slider**: 5pt track, teal fill, 20pt white knob with 2pt deep-teal ring; caps label left (66pt column), bold readout right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt everywhere; horizontal shelves bleed off the right edge to imply scroll.
- Section gap 24pt; head-to-content 12pt; tile gap 9pt in shelves, 12pt in the two-column grid.

## 6. Data, Media & Interactive States

- **Bars**: 7 columns, 10pt gaps, 5pt radius, max 88pt tall, flat teal. The peak day alone uses a magenta→violet vertical gradient with its value and weekday label in magenta. Values sit above bars in 11pt bold; three 0.5pt hairline gridlines behind.
- **Stat trio**: serif italic 34pt numeral + 11pt bold deep-teal delta, caps label beneath; columns split by 0.5×44pt hairlines.
- **Share rows**: 40pt poster thumbnail, title, count, bold percentage, and a 6pt capsule meter (canvas track, teal fill) normalised to the top row.
- **Selected**: tinted well or 2pt ring — never a fill change on the content itself.

## 7. Do's & Don'ts

**Do**
- Keep chrome flat and let poster tiles own all texture, glow and saturation.
- Use teal for anything the user taps to create, and the spectrum only for reflection/insight.
- Label coloured tiles in tracked rounded caps with the tile's dark ink.

**Don't**
- Don't add shadows or borders to tiles; only the pill and bars' container cast one.
- Don't use the serif for body copy or more than one title per screen.
- Don't introduce a second kraft element — it marks "new" and nothing else.
