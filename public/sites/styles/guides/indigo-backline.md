---
version: alpha
name: Indigo Backline
description: "A rehearsal-room dark iOS style for a music-lesson product: charcoal canvas, a staggered three-column wall of small-radius 'studio still' tiles drawn in muted stage colours, a friendly rounded geometric display face in white, and one electric indigo slab button with barely rounded corners. Violet is the only interface accent; amber, mint and coral appear only inside artwork and data."
colors:
  primary: "#4219E6"
  accent: "#9B85FF"
  dark:
    canvas: "#121214"
    surface: "#1B1B1F"
    raised: "#26262C"
    hairline: "#2E2E35"
    ink: "#FFFFFF"
    text: "#E4E4EA"
    secondary: "#A3A3AE"
    tertiary: "#6A6A76"
    indigo: "#4219E6"
    violet: "#9B85FF"
    data-amber: "#F2B544"
    data-mint: "#5FD6B8"
    data-coral: "#F0705A"
    data-sky: "#6FB6FF"
    tile-teal: "#1F6F6B"
    tile-clay: "#9A4A32"
    tile-mustard: "#A8741C"
    tile-indigo: "#3A2AA8"
    tile-plum: "#6B2A5E"
    tile-slate: "#34485E"
    tile-olive: "#56682E"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 37px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 52px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.2px }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  lede: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  chip: 5px
  tile: 6px
  button: 8px
  card: 12px
  bar: 4px
  progress: 9999px
spacing:
  margin: 20px
  tile-gap: 10px
  card-padding: 18px
  card-gap: 10px
  section-gap: 28px
  button-height: 56px
  row-thumb: 72px
  tab-height: 58px
---

# Design System: Indigo Backline (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Indigo Backline feels like a rehearsal room with the house lights down. The canvas is a flat charcoal (`#121214`) that never turns blue or pure black, and everything on it is either **artwork** or **type**. Artwork arrives as a wall of **studio-still tiles**: small-radius rectangles in muted stage colours (teal, clay, mustard, plum, slate), each holding one drawn instrument fragment — a tilted fretboard, a run of piano keys, a chord box, a record, amp knobs, a waveform. Type is a friendly rounded geometric face in pure white, set large and tight.

The signature move is **the mosaic wall**: three columns of tiles with a 10pt gap, each column starting at a different vertical offset and bleeding off the top and both sides of the screen, then dissolving into the canvas through a tall charcoal gradient. Out of that darkness rises the wordless mark, a two-line headline and a single **electric indigo slab** (`#4219E6`) — full width, 56pt tall, only 8pt of corner radius. The near-square corners are deliberate: this system is tiles and slabs, not pills and bubbles.

**Key Characteristics:**
- Flat charcoal canvas `#121214`; cards `#1B1B1F` with 0.5pt `#2E2E35` hairline, no shadows anywhere
- Staggered three-column tile mosaic, 10pt gaps, 6pt tile radius, column offsets −8 / 0 / −22pt, edge bleed
- Tiles are Canvas-drawn instrument fragments on a tinted diagonal gradient with a soft top-left spotlight
- SF Pro Rounded 600 for every headline, title, figure and button; SF Pro for copy and metadata
- One indigo slab button per screen: 56pt tall, 8pt radius, white rounded label
- Small, squared geometry throughout: 5pt chips, 6pt tiles/thumbs, 8pt buttons, 12pt cards — no capsules except progress tracks

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#FFFFFF`: headlines, figures, row titles, selected tab.
- **Text** `#E4E4EA`: lede copy, skill labels.
- **Secondary** `#A3A3AE`: metadata, units, unselected segments.
- **Tertiary** `#6A6A76`: axis labels, future days, unselected tabs, string names.
- **Indigo** `#4219E6`: primary button fill, completed checks, past bars, played tab chips, selected tempo.
- **Violet** `#9B85FF`: eyebrows, progress fill, today's bar, playhead, "up next" outline, tab indicator.

### Surfaces
- **Canvas** `#121214` — the only background, including the tab bar and bottom action dock.
- **Surface** `#1B1B1F` — cards, streak chip, segmented container.
- **Raised** `#26262C` — progress tracks, empty bars, unselected tempo chips, secondary square button.
- **Hairline** `#2E2E35` (0.5pt) — card outlines, row separators, tab staff lines, dock top edge.

### Artwork & data
- **Tile tints** (backgrounds only): teal `#1F6F6B`, clay `#9A4A32`, mustard `#A8741C`, indigo `#3A2AA8`, plum `#6B2A5E`, slate `#34485E`, olive `#56682E`. Applied as an 85% → 25% diagonal gradient over `#17171B`.
- **Pops** (inside tiles and charts): amber `#F2B544`, mint `#5FD6B8`, coral `#F0705A`, sky `#6FB6FF`. One pop per tile, one hue per data series.

Contrast: Ink on Canvas 18.6:1; Secondary on Surface 6.6:1; white on Indigo 7.5:1; Violet on Canvas 6.4:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 37pt | 600 | −0.6 | Cover headline, two lines |
| Title | SF Pro Rounded | 31 / 30pt | 600 | −0.5 | Screen title, lesson title |
| Figure | SF Pro Rounded | 52pt | 600 | −1.2 | Hero stat; unit at 22pt Secondary |
| Section | SF Pro Rounded | 20pt | 600 | 0 | Group heads, sentence case |
| Row Title | SF Pro Rounded | 16.5pt | 600 | 0 | Session rows, steps |
| Button | SF Pro Rounded | 16pt | 600 | 0 | Slab and text buttons |
| Lede | SF Pro | 16.5pt | 400 | 0 | Cover supporting copy, +4 line spacing |
| Body / Meta | SF Pro | 15 / 13.5pt | 500 / 400 | 0 | Labels, row details |
| Eyebrow | SF Pro | 13pt | 600 | 0 | Violet pathway line above titles |
| Tab | SF Pro | 11pt | 500 | 0 | Tab bar labels |

Principles: rounded speaks, plain explains. Sentence case everywhere; no uppercase tracking. All numerals use `.monospacedDigit()`. Fret numbers and string names may use rounded bold / monospaced at 10.5–12pt.

## 4. Component & Surface Craft

- **Studio tile**: 6pt continuous radius. Layers: `#17171B` base → tint gradient (top-leading 85% to bottom-trailing 25%) → white 16% radial spotlight at (25%, 15%) → Canvas drawing → black 0–35% bottom shade. Instruments are cropped and rotated (fretboard −24°, keys −12°) so they feel like camera framing, not icons.
- **Indigo slab**: full width, 56pt, 8pt radius, `#4219E6`, white label, optional 14pt bold glyph left of the label. Pressed: 92% brightness. One per screen.
- **Card**: Surface, 12pt radius, 0.5pt hairline, 12–18pt padding. Media inside a card keeps the 6pt tile radius.
- **Session row**: 72pt square tile thumb, 14pt gap, violet tag line / rounded title / meta, trailing 26pt indigo check disc or 24pt tertiary ring. Separators start at the text edge.
- **Week strip**: seven equal 40pt-tall cells, 6pt radius. Done = indigo with white check; today = Raised with 1.5pt violet stroke; future = hairline outline with tertiary date.
- **Tab bar**: flat Canvas with a top hairline; four glyph + label items (glyphs in a fixed 24pt-tall box so labels share one baseline); selected item is white with a 22×3pt violet bar sitting on the hairline.
- **Brand mark**: three stacked white rounded bars of rising width with one violet dot — an amp stack / level meter. No wordmark.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 10pt (same as the tile gap, so cards read as part of the mosaic); section gap 28–30pt.
- Cover: mosaic occupies the top 600pt, sits under a 110pt Canvas scrim (60% → 0) behind the status bar, and fades over its last 230pt (solid Canvas by the brand mark); the text block is bottom-anchored — mark, 22pt, headline, 14pt, lede, 30pt, slab, 24pt, text button.
- Feed: date eyebrow + title, 22pt, week strip, 22pt, continue card, then sections.
- Detail: 330pt hero tile bleeding under the status bar, fading to Canvas; title block overlaps the fade.

## 6. Data, Media & Interactive States

- **Bars**: seven columns, 10pt gutter, 4pt top radius. Past days Indigo, today Violet, zero days a 4pt Raised stub. Value label above each bar in 11pt (today in Ink). A 1pt tertiary goal line crosses the chart.
- **Line**: 2.5pt amber stroke, round joins, amber 22% → 0% fill beneath, hollow end point (Surface fill, amber ring). Only start and end dates on the axis.
- **Skill meters**: 6pt tall, 3pt radius, Raised track; one data hue per skill, value in Secondary at right.
- **Progress**: 5pt capsule, Raised track, Violet fill, percentage beside it.
- **Tablature**: six hairline strings, tertiary bar lines; notes are 18pt-tall rounded-square chips (Raised, turning Indigo once played); a 2pt Violet playhead with an indigo 16% wash behind it.
- **States**: done = indigo fill + check; current = violet stroke; upcoming = hairline + tertiary text. Disabled slab = Raised with Tertiary label.

## 7. Do's & Don'ts

**Do**
- Stagger the mosaic columns and let tiles bleed off the edges; a tidy aligned grid kills the mood.
- Keep corners small and consistent: 5 / 6 / 8 / 12pt.
- Give each tile exactly one tint and one pop colour.
- Fade artwork into the canvas with a long gradient before placing text over it.

**Don't**
- Don't use capsule buttons, glass blur, or drop shadows — depth comes from the fade and the hairline.
- Don't put amber, mint or coral on buttons, tabs or body text.
- Don't place more than one indigo slab on a screen.
- Don't use all-caps eyebrows or thin weights; the rounded face is always 600.
- Don't use photos or network images; every tile is drawn locally.
