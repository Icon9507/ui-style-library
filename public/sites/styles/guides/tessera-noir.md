---
version: alpha
name: Tessera Noir
description: "A pitch-black, photo-first iOS style for a collage editor: true-black canvas, tall rounded collage cards whose frames are divided by 2pt black seams, graphite capsules for every piece of chrome (filter track, floating tab bar, quota banner), heavy white SF Pro titles, and exactly one solid white pill per screen. A pastel holographic gradient — pink, lilac, cyan — appears only as a tiny accent."
colors:
  primary: "#FFFFFF"
  accent: "#B7A6FF"
  dark:
    canvas: "#000000"
    surface: "#1C1D1F"
    raised: "#2B2C2F"
    well: "#141416"
    seam: "#000000"
    hairline: "#FFFFFF14"
    ink: "#FFFFFF"
    text: "#FFFFFF"
    secondary: "#9C9DA3"
    tertiary: "#5F6066"
    holo-pink: "#F6A9D6"
    holo-lilac: "#B7A6FF"
    holo-cyan: "#8DE2F4"
    on-white: "#000000"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.6px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  heading: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  stat: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.4px }
  lede: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.35 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  section: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.2 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
  tag: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
rounded:
  thumb: 7px
  slot: 12px
  collage: 16px
  card: 16px
  hero: 22px
  chip: 9999px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 16px
  seam: 2px
  grid-gap: 10px
  card-padding: 18px
  section-gap: 22px
  chip-height: 34px
  pill-height: 54px
  tab-height: 62px
  tab-item-width: 90px
---

# Design System: Tessera Noir (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Tessera Noir is a darkroom wall. The canvas is **true black** (`#000000`) so that photographs are the only source of colour and the screen edge disappears on OLED. Everything the product owns is either a photograph or a piece of **graphite** (`#1C1D1F`) — there is no third material.

The signature is the **seamed collage card**: a tall rounded rectangle (16pt continuous radius) holding two to six photographs separated by **2pt black seams**. Because the seams are the same black as the canvas, a collage reads as several prints laid edge to edge rather than one image with borders. Cards sit in a two-column staggered grid with a 10pt gutter, bleeding under a floating tab capsule.

Chrome is all **capsules**: a graphite filter track with a lighter graphite selected chip, a floating three-item tab capsule, and a slim quota banner hovering above it. Type is heavy, white and plain — SF Pro Bold titles with tight negative tracking, no serif, no all-caps except the 10pt `PRO` tag. The only colour that is not a photograph is a **pastel holographic gradient** (pink → lilac → cyan) reserved for the brand glyph, the `PRO` tag, the sparkle in the quota banner and today's bar.

**Key Characteristics:**
- True-black canvas `#000000`; graphite surfaces `#1C1D1F`; lighter graphite `#2B2C2F` for selected states
- Collage cards: 16pt radius, 2pt black seams, no border, no shadow
- Two-column staggered grid, 16pt margins, 10pt gutter
- Capsule chrome with a 1pt white-8% hairline: chip track, tab capsule, quota banner
- SF Pro Bold white titles, 32pt, −0.6 tracking
- One solid white pill per screen; holo gradient on at most two small elements

## 2. Color Palette & Roles

### Canvas & graphite
- **Canvas** `#000000` — the only background, also the seam colour.
- **Surface** `#1C1D1F` — settings-style cards, chip track, tab capsule, banner, circular icon buttons.
- **Raised** `#2B2C2F` — selected chip, delta capsule, progress tracks, future bars.
- **Hairline** white 8% (1pt) — capsule outlines and in-card row separators. Dashed white 22% marks an empty slot.

### Text
- **Text** `#FFFFFF` — titles, row labels, selected tab, figures.
- **Secondary** `#9C9DA3` — section labels, captions, unselected tabs, descriptions.
- **Tertiary** `#5F6066` — counters, date ranges, footnotes, inactive bar values.
- **On-white** `#000000` — label on the white pill and on the holo `PRO` tag.

### Accent discipline
- **Holo gradient** `#F6A9D6 → #B7A6FF → #8DE2F4`, top-leading to bottom-trailing. Allowed on: brand glyph tile, `PRO` tag, banner sparkle, today's bar. Never on text blocks, never as a button fill, never as a background wash.
- **White pill** is the action colour. There is no blue, green or red in the system; deltas are white on Raised.
- Photographs carry all saturation. Captions over photos sit on a black 0→62% bottom gradient, never on a solid plate.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 50pt | 700 | −1.6 | Cover product name only |
| Figure | SF Pro | 54pt | 700 | −1.5 | Weekly hero number |
| Title | SF Pro | 32pt | 700 | −0.6 | Screen title, one per screen |
| Heading | SF Pro | 28pt | 700 | −0.5 | Layout name on detail |
| Pill | SF Pro | 17pt | 600 | 0 | White pill label |
| Row | SF Pro | 16.5pt | 500 | 0 | List rows, ranked layouts |
| Chip | SF Pro | 15.5pt | 500 / 600 selected | 0 | Filter and ratio chips |
| Section | SF Pro | 14pt | 500 | 0 | Sentence-case group labels, inset 18pt |
| Tab | SF Pro | 11pt | 500 / 600 selected | 0 | Tab capsule labels |

Principles: one bold title per screen; weight, not colour, creates hierarchy. Sentence case throughout. All counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Collage card**: frames laid out in weighted rows, 2pt seams both axes, clipped to a 16pt continuous radius (14pt on the cover wall, 22pt for the detail hero). Optional caption: 14pt semibold name + 11.5pt meta at 12pt inset over the bottom scrim (black 0 → 66% → 86%, so captions stay legible over bright frames). `PRO` tag top-right, 10pt inset, 19pt tall holo capsule.
- **Chip track**: graphite capsule with 4pt inner padding; chips 34pt tall with 16pt horizontal padding; selected chip is a Raised capsule with semibold label. Scrolls horizontally past the right edge; in ratio pickers the chips share width equally.
- **Tab capsule**: floating, centred, 270 × 62pt, graphite 96% + hairline + shadow `black 60% / r20 / y8`. Three 90pt items; selected uses the filled SF Symbol and white, others outline glyphs in Secondary.
- **Quota banner**: full-width (16pt side margins) × 52pt opaque graphite capsule, 10pt above the tab capsule, sitting on a near-solid black bottom scrim so list rows never show through: holo sparkle, title + single-line meta, 32pt white `Get Pro` capsule inset 8pt from the trailing edge.
- **White pill**: full capsule, 54pt tall, white fill, black 17pt semibold label. Pressed: 0.97 scale, 85% opacity.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (20–22pt for text-led screens such as cover and detail).
- Title sits 34pt below the safe area; chip track 12pt below the title; grid 16pt below the track.
- Grid gutter 10pt; stacked graphite cards 10pt apart; section label 22pt above and 8pt below.

## 6. Data, Media & Interactive States

- **Photographs** are the palette. Here they are procedural Canvas scenes finished with fine grain and a 22% bottom vignette so mixed scenes sit together.
- **Week bars**: seven equal columns, 10pt gap, 7pt radius. Past days white 92%, today holo gradient, future days Raised. Value above in 11.5pt semibold, weekday initial below.
- **Ranked rows**: 40 × 52pt mini collage (1pt seams), name + count, 4pt progress capsule (white 90% on Raised) scaled to the top item.
- **Selected**: Raised fill + semibold; never a tint. **Disabled**: 40% opacity.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let seams merge into it.
- Use capsules for all floating chrome and keep the 1pt white-8% hairline on each.
- Limit each screen to one white pill and at most two holo elements.
- Let cards scroll under the tab capsule with a soft black scrim.

**Don't**
- Don't put borders, shadows or coloured strokes around collage cards.
- Don't use system tint blue, or red/green for deltas and states.
- Don't fill buttons with the holo gradient or use it behind text.
- Don't use grey or near-black canvases (`#111`, `#1A1A1A`) — only `#000000`.
