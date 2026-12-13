---
version: alpha
name: Wallstroke Clay
description: "A drafting-table iOS style: pure white canvas ruled with faint graph paper, floor plans drawn as thick square-capped black wall strokes over pale grey room fills, off-white hairline cards with generous radii, bold centred SF Pro headlines, and a single fired-clay accent that fills stage pills (Scan › Plan › Design), dimension rules and the one primary button."
colors:
  primary: "#0B0B0B"
  accent: "#BD5B3A"
  light:
    canvas: "#FFFFFF"
    grid: "#ECEDEA"
    surface: "#F6F7F5"
    hairline: "#E5E7E2"
    room-fill: "#E5E6E2"
    ink: "#0B0B0B"
    secondary: "#6F716D"
    tertiary: "#A4A6A1"
    clay: "#BD5B3A"
    clay-soft: "#D29079"
    clay-tint: "#F7E8E1"
    idle: "#EFEFED"
    idle-ink: "#8A8C88"
    neutral-segment: "#C9CBC6"
  dark:
    canvas: "#121211"
    grid: "#1E1F1D"
    surface: "#1B1C1A"
    hairline: "#2C2E2A"
    room-fill: "#262724"
    ink: "#F4F4F1"
    secondary: "#A0A29D"
    tertiary: "#6B6D68"
    clay: "#D36F4C"
    clay-soft: "#8F5540"
    clay-tint: "#3A231B"
    idle: "#262724"
    idle-ink: "#8D8F8A"
    neutral-segment: "#4A4C47"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -1.0px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.4px }
  card-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  plan-label: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  thumb: 14px
  button: 20px
  row-card: 22px
  card: 26px
  pill: 9999px
  tab-capsule: 9999px
  wall: 0px
spacing:
  margin: 20px
  button-inset: 32px
  card-padding: 18px
  card-gap: 14px
  row-gap: 10px
  grid-step: 23px
  wall-stroke: 4px
  button-height: 60px
  pill-height: 32px
  tab-height: 70px
---

# Design System: Wallstroke Clay (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Roomline**, a room-scanning and floor-plan app.

## 1. Visual Theme & Atmosphere

Wallstroke Clay looks like a sheet of graph paper on a drafting table with one clay pencil lying on it. The canvas is pure white. On the welcome screen it is ruled edge to edge with a 23pt grid of very faint lines (`#ECEDEA`); on working screens the grid retires and off-white cards (`#F6F7F5`) with a 1pt hairline take over.

The signature is **the wall stroke**: every floor plan is a pale grey floor (`#E5E6E2`) bounded by 4pt pure-black lines with square caps and mitred corners, interrupted by door gaps whose swing is a thin grey quarter arc.

The only colour is **fired clay** (`#BD5B3A`). It marks progress and commitment: filled stage pills in the `Scan › Plan › Design` chain, dimension rules with tick ends, the single primary button, the centre scan button.

**Key Characteristics:**
- White canvas; cover screen ruled with a 23pt `#ECEDEA` graph-paper grid, 1pt lines
- Floor plans: 4pt black square-cap walls, `#E5E6E2` floor, thin `#A4A6A1` door arcs, grey room labels with dimensions beneath
- Off-white cards `#F6F7F5`, 1pt `#E5E7E2` hairline, 26pt continuous radius, zero shadow
- One accent: clay `#BD5B3A` for done stages, dimension rules, the primary CTA
- Stage chain: three capsules joined by grey chevrons; done = clay with white label, pending = `#EFEFED` with grey label
- Floating white tab capsule with a 54pt clay scan button in the centre

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0B0B0B`: walls, titles, figures, button labels on cards, first cost segment.
- **Secondary** `#6F716D`: subtitles, room names inside plans, meta lines.
- **Tertiary** `#A4A6A1`: door arcs, chevrons between pills, timestamps, unselected tabs.
- **Idle** `#EFEFED` / **Idle ink** `#8A8C88`: pending pills, unselected filters, icon wells.

### Surfaces
- **Canvas** `#FFFFFF`: every screen background, thumbnail wells, the tab capsule.
- **Grid** `#ECEDEA`: graph-paper lines; cover only.
- **Surface** `#F6F7F5`: cards and secondary buttons. **Hairline** `#E5E7E2` at 1pt.
- **Room fill** `#E5E6E2`: floor area of plans; also the 1pt track behind bars.

### Accent discipline
- **Clay** `#BD5B3A`: completed stage pills, selected filter, dimension rules and their labels, primary CTA, tab-bar scan button.
- **Clay tint** `#F7E8E1` with clay text: a soft status capsule (in-progress stage, savings delta).
- Clay never colours walls, body text or card backgrounds. In charts it may take exactly one segment.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 38pt | 700 | −1.0 | Product name on cover |
| Title | SF Pro | 30pt | 700 | −0.6 | Centred screen headline |
| Figure | SF Pro | 46pt | 700 | −1.4 | Hero number, monospaced digits |
| Card Title | SF Pro | 20pt | 700 | −0.3 | Featured project name |
| Button | SF Pro | 18pt | 600 / 500 | 0 | Primary / secondary buttons |
| Section | SF Pro | 17pt | 600 | 0 | Card headings ("Rooms", "Area by room") |
| Pill | SF Pro | 16pt (12pt compact) | 600 | 0 | Stage and filter capsules |
| Body / Meta | SF Pro | 15 / 13.5pt | 400 | 0 | Subtitles, details |
| Plan Label | SF Pro | 13pt + 11pt | 600 / 400 | 0 | Room name over its dimensions |

Principles: one family, weight does the work. Titles are centred; card content is left-aligned. Sentence case; no all-caps. Every number uses `.monospacedDigit()`. Feet and inches use real primes (`19′ × 14′`, `12′ 6″`).

## 4. Component & Surface Craft

- **Plan canvas**: drawn in `Canvas`. Floor fill first, then door leaf + quarter arc (stroke = 30% of wall width), then walls on top so gaps stay crisp. Wall width 4–4.5pt on cards, 2.5pt in 62pt thumbnails. Labels sit at each room's centre. Door swings open into the larger room so an arc never crosses a room label.
- **Dimension rule**: 1.2pt clay line with 10pt perpendicular end ticks; label centred on the line over a patch of the background colour. Sits 16pt outside the wall it measures; the vertical label is rotated −90°.
- **Paper card**: `#F6F7F5`, 26pt radius (22pt for rows), 1pt hairline, 12–18pt padding. No shadow.
- **Stage chain**: 32pt capsules (24pt compact), 15pt horizontal padding, 10pt gaps, 12pt chevron between. Fill left to right as stages complete. Pills never truncate: in a card the compact chain sits on its own row beneath the title and meta line.
- **Primary button**: clay, white 18pt semibold label with a leading SF Symbol, 60pt tall, 20pt radius. Secondary buttons use the paper-card treatment with ink labels.
- **Tab capsule**: white, hairline, the system's only shadow (`black 8% / r22 / y10`), 70pt tall, 44pt side margins; two labelled tabs around a 54pt clay circle with a white `viewfinder`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; full-width buttons inset 32pt so they read narrower than cards.
- Card gap 14pt, list-row gap 10pt; card padding 18pt (16pt when a plan fills the card).
- Scroll content ends with 120pt bottom inset under the tab capsule; a pinned CTA sits on a white strip via bottom safe-area inset.

## 6. Data, Media & Interactive States

- **Wall bars**: each bar is a 4pt black line with 4×14pt end posts on a 1pt `#E5E6E2` track — a wall segment seen in plan. Length is proportional to the largest value; the number sits right-aligned in semibold ink.
- **Split strip**: 10pt-tall square-ended strip, 4pt gaps, segments in ink / clay / `#C9CBC6`. The legend repeats each colour as a 14×4pt dash, with share in tertiary and amount in semibold ink.
- **Status capsule in rows**: Scan = idle grey, Plan = clay tint, Design = solid clay.
- **Disabled CTA**: clay-soft `#D29079` fill, white label at 85% opacity. **Pressed**: scale 0.98, no colour change.

## 7. Do's & Don'ts

**Do**
- Draw walls with square caps and let them overlap at corners — joints must look solid.
- Keep clay for progress, measurement and the single primary action per screen.
- Reuse the wall stroke for charts so data and drawings feel like one hand.

**Don't**
- Don't shadow cards or round the ends of walls and bars.
- Don't introduce a second hue — no blue links, no green success, no red errors.
- Don't lay the graph-paper grid behind dense content; it belongs to the cover and empty states.
- Don't use system `List`/`Form` grouping, large navigation bars or thin outlined buttons.
