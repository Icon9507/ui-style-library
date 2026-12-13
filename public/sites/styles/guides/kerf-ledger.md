---
version: alpha
name: Kerf Ledger
description: "A workshop-manual iOS style: flat concrete-grey canvas, square-cornered white cards with no shadow, heavy condensed headlines like stencilled crate lettering, neutral SF Pro for everything else, and black one-weight line drawings of furniture that each sit on a single block of safety orange. Orange is the only colour; charcoal does the selecting."
colors:
  primary: "#141414"
  accent: "#E8590C"
  light:
    canvas: "#E6E6E4"
    surface: "#FFFFFF"
    well: "#F3F3F1"
    segment: "#D5D7D5"
    hairline: "#D4D4D0"
    ink: "#141414"
    charcoal: "#2E2E2E"
    secondary: "#787874"
    tertiary: "#8C8C88"
    orange: "#E8590C"
  dark:
    canvas: "#161616"
    surface: "#222221"
    well: "#2C2C2A"
    segment: "#333332"
    hairline: "#3A3A38"
    ink: "#F2F2EE"
    charcoal: "#E4E4E0"
    secondary: "#A0A09B"
    tertiary: "#6E6E6A"
    orange: "#FF6B1A"
typography:
  display: { fontFamily: SF Pro Condensed, fontSize: 46px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 58px, fontWeight: 900, lineHeight: 1.0 }
  screen-title: { fontFamily: SF Pro Condensed, fontSize: 32px, fontWeight: 900, lineHeight: 1.05 }
  wordmark: { fontFamily: SF Pro Condensed, fontSize: 24px, fontWeight: 900, letterSpacing: 0.4px }
  section: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 600, lineHeight: 1.15 }
  card-title: { fontFamily: SF Pro, fontSize: 18.5px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  button: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  stamp: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, letterSpacing: 0.7px }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  card: 0px
  control: 2px
  arrow-dot: 9999px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 10px
  photo-inset: 4px
  section-gap: 30px
  button-height: 50px
  chip-height: 36px
  tab-height: 58px
---

# Design System: Kerf Ledger (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Kerf Ledger looks like the printed manual that ships with a good hand tool. The canvas is a flat concrete grey (`#E6E6E4`) and everything on it is a **square-cornered white sheet** — no shadow, no border, no radius. Depth comes only from white-on-grey contrast and tight 10pt gutters, so a screen reads as sheets of paper laid on a workbench.

The signature is the **orange-block line drawing**. Every piece of furniture is drawn in a single 1.3pt black line with white fills, front elevation only, standing on a ground line. Behind each drawing sits exactly one flat safety-orange shape (`#E8590C`) — a rectangle or a disc — deliberately misregistered so it pokes out from behind the object like a spot-colour plate in a two-ink print. No gradients, no photos, no perspective.

Lettering has two voices. **Condensed black SF Pro** shouts what a shop sign would: wordmark, screen title, hero line, numerals. **Regular-width SF Pro** handles sections, card titles and copy. Selection is charcoal (`#2E2E2E`), not colour.

**Key Characteristics:**
- Concrete-grey canvas `#E6E6E4`; pure white cards with 0pt radius, no shadow, no stroke
- Black line illustrations (1.3–1.6pt) with one flat orange block or disc behind each
- Condensed weight-900 headlines and numerals; regular-width SF Pro for everything else
- One accent: safety orange `#E8590C`; selection states are charcoal `#2E2E2E` or white
- Rectangular controls at 2pt radius: orange button, chips, segmented control, icon squares
- Flat white tab bar with a top hairline; active tab uses the filled glyph and semibold label

## 2. Color Palette & Roles

### Ink & greys
- **Ink** `#141414`: headlines, card titles, illustration strokes, tab glyphs.
- **Charcoal** `#2E2E2E`: selected chip fill, stamp fill, default chart bars.
- **Secondary** `#787874`: descriptions, clock meta, units, unselected sub-tabs.
- **Tertiary** `#8C8C88`: plan numbers, axis notes, inactive step numerals.

### Surfaces
- **Canvas** `#E6E6E4` — the only screen background.
- **Surface** `#FFFFFF` — cards, tab bar, sticky action bar, selected segment.
- **Well** `#F3F3F1` — illustration panels, unselected chips, arrow dots, bar tracks.
- **Segment** `#D5D7D5` — the trough of the segmented control.
- **Hairline** `#D4D4D0` (0.5pt) — table row rules, tab bar top edge, sub-tab baseline.

### Accent discipline
- **Safety orange** `#E8590C`: the block behind every drawing, the primary button, the active sub-tab label + 14×3pt underline, the peak bar, the leading species bar, the current step numeral.
- At most one orange *data* mark per chart. Never orange body text, never orange card fills, never tints of orange.
- No green/red semantics: a positive delta is orange with an up-right arrow; everything else is grey.

Contrast: Ink on Canvas 14.6:1; Secondary on Surface 4.6:1; white on Orange 3.6:1 (button labels only, ≥16.5pt semibold).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Condensed | 46pt | 900 | 0 | Cover headline, two lines |
| Figure | SF Pro Condensed | 58 / 34 / 26pt | 900 | 0 | Hero stat, tile stats, step numerals |
| Screen title | SF Pro Condensed | 32–38pt | 900 | 0 | "Workshop", plan name on detail |
| Section | SF Pro | 23pt | 600 | 0 | "Beginner Builds", "Inspiration" |
| Card title | SF Pro | 18.5 / 15.5pt | 600 | 0 | Featured and grid cards |
| Body | SF Pro | 15.5pt | 400 | 0 | Descriptions in secondary |
| Button | SF Pro | 16.5pt | 600 | 0 | Orange button label |
| Stamp | SF Pro | 10.5–11pt | 600 | +0.7 | Caps labels on charcoal or white |

Principles: condensed is for nouns and numbers, never sentences longer than two lines. Dimensions and counts use `.monospacedDigit()` and real fraction glyphs (¾, 1⁄16). Sentence case everywhere except stamps and the wordmark.

## 4. Component & Surface Craft

- **Sheet card**: white rectangle, 0pt radius, 16pt padding, no shadow. Cards stack at 10pt gaps.
- **Plan card (featured)**: 300pt wide. A 214pt `#F3F3F1` illustration well inset 4pt on all sides, a white level stamp top-left; below, two-line title, clock meta, and a 38pt play ring (1.5pt hairline stroke) at the right.
- **Orange button**: full width, 50pt tall, 2pt radius, white semibold label with optional trailing arrow. Secondary action is a plain ink text link below it.
- **Chips**: 36pt tall, 2pt radius, 13pt side padding; selected charcoal with white label, others `#F3F3F1` with ink label.
- **Segmented control**: `#D5D7D5` trough, 3pt padding, white selected segment at 2pt radius, no shadow.
- **Sub-tabs**: three equal text columns over a hairline; active is orange with a 14×3pt orange bar.
- **Tab bar**: opaque white, top hairline, three items, 20pt glyph over 11.5pt label, all ink; active = filled glyph + semibold.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; carousels bleed to the right edge and start at the margin.
- Card padding 16pt (12–14pt for compact tiles); gap between sibling cards 10pt.
- Section heading sits 26–30pt below the previous block and 14pt above its content.
- Dense by design: a screen should show at least three sheets without scrolling.

## 6. Data, Media & Interactive States

- **Illustration grammar**: orange block first, then ground line, then parts back-to-front as white-filled outlined rectangles. Lines 1.3pt in cards, 1.6pt in heroes, 1.1pt in 60pt thumbnails. Growth rings are concentric circles clipped to a board.
- **Bar chart**: 22pt square-ended bars, charcoal; the peak day is orange with an orange value label; zero days are a 2pt hairline stub. Values above, weekday initials below, no gridlines or axes.
- **Horizontal bars**: 10pt tall on a `#F3F3F1` track; the leader is orange, the rest charcoal; values right-aligned in monospaced digits.
- **Cut list**: 40pt rows separated by top hairlines; a 22pt lettered tag (first one orange), part name, `×qty` in secondary, dimensions right-aligned.
- **Pressed**: cards dim to `#F7F7F5`; the orange button darkens to `#C94C08`. No scale, no bounce.

## 7. Do's & Don'ts

**Do**
- Keep every card corner square and every control at 2pt.
- Give each drawing exactly one orange shape, offset so it shows on one side.
- Let charcoal and white carry selection; save orange for the one thing to press or notice.

**Don't**
- Don't add shadows, gradients, blur materials or rounded "bubbly" cards.
- Don't use photos, 3D renders or coloured SF Symbols; drawings are one line weight, two inks.
- Don't introduce a second accent or tinted orange backgrounds.
- Don't use system `List`/`Form` grouped styles or large navigation bars.
