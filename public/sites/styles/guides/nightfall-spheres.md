---
version: alpha
name: Nightfall Spheres
description: "An evening-calm iOS style: pure ink-black canvas, warm serif headlines, and one signature data form — soft top-to-bottom gradient spheres that overlap like a Venn and are sized by how often a feeling happened. Tools live on deep-navy 30pt tiles drawn as fields of tiny white particle dots. Everything else is quiet white and grey type."
colors:
  sphere:
    bright: { top: "#F7B52C", mid: "#FFD54A", bottom: "#FFE07A" }
    easy: { top: "#4FD68C", mid: "#6FE3A0", bottom: "#95EDB5" }
    heavy: { top: "#3D6BE0", mid: "#4B7BEC", bottom: "#82A6F5" }
    charged: { top: "#E24E47", mid: "#F0645A", bottom: "#F7897A" }
  dark:
    canvas: "#000000"
    raised: "#141416"
    hairline: "#2A2A2E"
    tile-top: "#173063"
    tile: "#0E1A3A"
    tile-deep: "#0A1430"
    ink: "#FFFFFF"
    text: "#E6E6EA"
    secondary: "#9A9AA2"
    tertiary: "#5F5F68"
    particle: "#F2ECF7"
    particle-warm: "#E8C9DD"
    on-sphere: "#141414"
  light:
    canvas: "#F7F5F1"
    raised: "#ECE9E3"
    hairline: "#DEDAD3"
    tile-top: "#2A4B8F"
    tile: "#1A2D5C"
    tile-deep: "#132349"
    ink: "#111114"
    text: "#2B2B30"
    secondary: "#6E6E76"
    tertiary: "#A2A2AA"
    particle: "#F2ECF7"
    particle-warm: "#E8C9DD"
    on-sphere: "#141414"
typography:
  page-title: { fontFamily: New York (serif), fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.4px }
  question: { fontFamily: New York (serif), fontSize: 31px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.3px }
  timer: { fontFamily: New York (serif), fontSize: 46px, fontWeight: 400, lineHeight: 1.0 }
  section-head: { fontFamily: New York (serif), fontSize: 23px, fontWeight: 700, lineHeight: 1.2 }
  tile-title: { fontFamily: New York (serif), fontSize: 19px, fontWeight: 700, lineHeight: 1.1 }
  stat-numeral: { fontFamily: New York (serif), fontSize: 34px, fontWeight: 400, lineHeight: 1.0 }
  italic-sub: { fontFamily: New York (serif), fontSize: 16px, fontWeight: 400, fontStyle: italic, lineHeight: 1.3 }
  row-label: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.2 }
  sphere-value: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.1 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tab-label: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  pinned-slot: 22px
  tile: 30px
  full: 9999px
spacing:
  gutter: 10px
  feed-margin: 18px
  summary-margin: 22px
  row-height: 44px
  section-gap: 24px
---

# Design System: Nightfall Spheres (iOS)

All dimensions are iOS points (1px = 1pt). Reference device: a 402pt-wide iPhone 17 Pro. This file describes the *style*; the screens named here (check in, tools, patterns, session) are examples — carry the treatment to any product about states, moods, habits or proportions.

## 1. Visual Theme & Atmosphere

Nightfall Spheres is what a bedroom feels like after the lights go off: a **pure black canvas** (`#000000`) with a few soft, glowing, coloured bodies floating on it. There are no bars, no headers, no grouped lists. Headlines are set in a **warm bold serif** (New York, `design: .serif`) so the app talks like a letter, not a dashboard; all small supporting text is plain SF Pro in grey.

The one signature is the **sphere**: a circle filled with a vertical gradient from a deeper top to a lighter, almost pastel bottom (Bright `#F7B52C → #FFE07A`). Spheres carry meaning in two ways — **colour = which kind of feeling** (four quadrants: Bright, Easy, Heavy, Charged) and **area = how often**. Several spheres overlap like a loose Venn diagram, the most frequent one on top, each labelled in its body with a near-black percentage. It is *never* a ring, donut or pie.

The second motif is the **particle tile**: a deep-navy (`#173063 → #0E1A3A`) 30pt-radius tile on which a tool is illustrated purely as a field of tiny white and blush dots — concentric rings, a square grid, a rotating Fibonacci sphere, a half-lit ellipse, a wave. Particles are the *only* illustration style; no photos, no icons-as-art.

Colour is spent only on emotion. Chrome is white, grey and black.

**Key Characteristics:**
- Pure black canvas edge to edge; one raised tone `#141416` only for capsule stat pills
- Serif bold headlines (31–36pt) left-aligned on index pages, centred only for the one question on the check-in page
- Gradient spheres in four emotion colours; area proportional to frequency; overlapping, labelled inside
- Deep-navy particle tiles with a translucent white bookmark puck in the top-trailing corner
- Bottom tab bar on black with a fade; the active glyph is filled with the four-emotion gradient, label white semibold
- Underline segmented tabs (1.5pt white bar under the active label over a 1pt hairline) — never a pill thumb
- One white capsule primary button per screen at most

## 2. Color Palette & Roles

### Emotion spheres (content colour — the only chromatic colour in the system)
| Quadrant | Meaning | Top | Mid (dots, bars) | Bottom |
|---|---|---|---|---|
| Bright | high energy · pleasant | `#F7B52C` | `#FFD54A` | `#FFE07A` |
| Easy | low energy · pleasant | `#4FD68C` | `#6FE3A0` | `#95EDB5` |
| Heavy | low energy · unpleasant | `#3D6BE0` | `#4B7BEC` | `#82A6F5` |
| Charged | high energy · unpleasant | `#E24E47` | `#F0645A` | `#F7897A` |

Gradient is always linear, top → bottom. Text on a sphere is On-Sphere `#141414`. Mini spheres (14–22pt) work as legend dots and calendar marks.

### Surfaces (dark — primary)
- **Canvas** `#000000`: every screen, behind status bar and tab bar.
- **Raised** `#141416`: capsule stat pills only.
- **Tile** `#173063 → #0E1A3A` (top → bottom): tool tiles and pinned slots. Session backdrop is a radial glow of `#0E1A3A` fading to `#000000`.
- **Hairline** `#2A2A2E`: under segmented tabs and between ranked rows.

### Text
- **Ink** `#FFFFFF`: serif headlines, active tab label, values
- **Text** `#E6E6EA`: row labels, top-bar glyphs
- **Secondary** `#9A9AA2`: italic subtitles, meta lines, inactive tabs
- **Tertiary** `#5F5F68`: counts, axis hints ("more energy"), day letters

### Light mode
Canvas becomes warm paper `#F7F5F1`, ink `#111114`, secondary `#6E6E76`. Spheres and navy tiles keep their values (tiles step up to `#2A4B8F → #1A2D5C` so they don't read as holes). Particles stay light on navy in both modes.

## 3. Typography Rules

| Role | Font | Size | Weight | Colour | Notes |
|---|---|---|---|---|---|
| Page title | Serif | 36 | 700 | Ink | "Tools", "This month" + 17pt chevron.down |
| Question | Serif | 31 | 700 | Ink | Centred, 2 lines, tight leading (−2) |
| Timer | Serif | 46 | 400 | Ink | Tabular digits |
| Stat numeral | Serif | 34 | 400 | Ink 90% | Inside capsule pills |
| Section head | Serif | 22–24 | 700 | Ink | Left, with meta trailing on the baseline |
| Tile title | Serif | 19 | 700 | Ink | Centred, 2 lines |
| Italic subtitle | Serif italic | 16 | 400 | Secondary | One line under a page title or step label |
| Row label | SF Pro | 17 | 400 | Text | Ranked rows |
| Sphere value | SF Pro | 14–17 | 600 | On-Sphere | "44%", tabular, name 11pt below at 70% |
| Meta | SF Pro | 12–13 | 400 | Secondary / Tertiary | Dates, counts, durations |
| Tab label | SF Pro | 12 | 400 / 600 | Grey / Ink | |

Principles: serif speaks, sans informs. Never set body paragraphs in serif bold; never set headlines in sans. Sentence case; the only caps are single-letter weekday marks.

## 4. Component Stylings

### Emotion Sphere
- `Circle().fill(LinearGradient(top, bottom, .top → .bottom))`; no stroke, no shadow, no glow
- In a Venn: diameter = 330 × √share; spheres overlap by 10–25% of the smaller diameter; largest share drawn last (on top)
- Label centred: percent 17pt semibold + quadrant name 11pt, both `#141414`

### Quadrant Picker (check-in)
- Four 156pt spheres on a 2×2 offset of ±58pt so all four overlap at the centre; top row = more energy, right column = pleasant
- Unselected spheres 50% opacity; the selected one 100% and scaled 1.06, drawn on top; 250ms ease-out
- Quadrant name in the outer corner of each sphere, 13pt semibold on-sphere
- Centre: 66pt white circle with a 26pt light `plus` — the check-in action; soft black shadow radius 10 is the only shadow in the system
- Tertiary axis hints "more energy" / "less energy" above and below

### Capsule Stat Pill
- 68pt tall, full capsule, Raised `#141416`; serif 34 regular numeral, then 14pt two-line grey label ("day / streak"); two per row with 10pt gap

### Particle Tile
- 30pt continuous radius, gradient navy, ~236pt tall in a 2-col grid with 10pt gutters and 10pt outer margin
- Particle art 118pt tall, 26pt from the top; dots 0.9–2.2pt radius, `#F2ECF7` with every 4th–5th dot blush `#E8C9DD`, opacity 0.25–0.95 for depth
- Serif title centred under the art; 12pt meta at 60% white ("4 min · Focus")
- Bookmark puck: 36pt circle, white 10% fill, 15pt `bookmark` / `bookmark.fill` in white, 12pt inset top-trailing

### Pinned Slots
- 70pt rounded squares (22pt radius) in a horizontal row; filled = a mini particle tile; empty = dotted 1.3pt stroke (dash 1.5/3.5) at 35% white with a light `plus`

### Underline Tabs
- 14pt labels, 18–22pt apart; active semibold Ink with a 1.5pt Ink bar below; inactive Secondary; 1pt hairline under the whole row

### Primary Button
- White capsule, 56pt tall, 17pt semibold `#141414` label; companion 56pt circular secondary at white 12%

### Tab Bar
- Four slots (Check in, Tools, Circle, Patterns), 23pt glyphs + 12pt label; black fade background (clear → 92% → 100%) so content dissolves under it
- Active glyph filled with a diagonal gradient through Charged → Bright → Easy → Heavy mids; this is the only place chrome borrows emotion colour

## 5. Layout Principles
- Margins: 18pt on the tools feed, 22pt on summary/patterns and the session screen, 10–12pt for tile grids and stat pills
- Section rhythm: 24pt above a serif section head, 12pt below
- Ranked rows 44pt with hairline below; time-of-day dot strips 32pt with 15pt spheres 6pt apart
- Session screen is centred: header (back · two-line title · bookmark) → serif step label + italic hint → 320pt breathing particle sphere → serif timer → 8-segment progress (3pt capsules) → three-step rhythm (current bold) → bottom actions
- Content scrolls under the fading tab bar; leave 110pt of clear space at the end of a scroll

## 6. Depth & Elevation
Flat. Depth comes from the gradient inside spheres, the darker-at-bottom navy tiles, and particle opacity falloff. One shadow only: the white check-in puck (black 35%, radius 10, y 4). No blur, no glass, no strokes on cards.

### Motion
- Breathing sphere: scale 0.68–1.0 of radius on an 8s sine (inhale/exhale), slow rotation 0.25 rad/s, 30fps
- Quadrant select: 250ms ease-out scale + opacity
- Bookmark toggles outline ↔ filled, no bounce

## 7. Do's and Don'ts

### Do
- Keep the canvas pure black and let spheres be the only colour
- Size spheres by area (√share), overlap them, and label inside
- Use serif for every headline and numeral that speaks to the person
- Draw tool artwork only as particle fields on navy
- Use underline tabs and capsule pills for secondary structure

### Don't
- Don't draw rings, donuts, pies or gauges for emotion data
- Don't add purple/violet gradients, neon glows or glassy chrome
- Don't fill headers or tab bars with colour
- Don't use photos or illustrated icons on tiles
- Don't put more than one white capsule button on a screen
- Don't use emotion colours for chrome other than the active tab glyph

## 8. Responsive Behavior
| Device | Width | Changes |
|---|---|---|
| iPhone SE / mini | 375 | Question 28pt; quadrant spheres 140pt (offset 52); Venn base 300 |
| iPhone 17 / 17 Pro | 393–402 | Reference |
| Pro Max | 440 | Venn base 360; tiles 250pt tall |
| iPad | 768+ | Tool grid 3–4 columns, max 720 wide; Venn and session centred in a 560 column |

Dynamic Type scales serif headings and row labels; sphere labels, timer and tab labels stay fixed. Hit targets ≥44pt; the bookmark puck sits inside a 44pt hit area.

## 9. Agent Prompt Guide

### Quick Color Reference
- Canvas `#000000` · Raised `#141416` · Hairline `#2A2A2E`
- Tile `#173063 → #0E1A3A` · Particles `#F2ECF7` / `#E8C9DD`
- Ink `#FFFFFF` · Text `#E6E6EA` · Secondary `#9A9AA2` · Tertiary `#5F5F68`
- Bright `#F7B52C→#FFE07A` · Easy `#4FD68C→#95EDB5` · Heavy `#3D6BE0→#82A6F5` · Charged `#E24E47→#F7897A`

### Example Component Prompts
- "Build a Nightfall Spheres stats block: on `#000000`, a serif 24pt bold head 'How your month felt', 13pt grey subline, then a 358×372 ZStack placing four gradient circles with diameter 330×√share (44/29/17/10%), overlapping, largest on top, each with a centred `#141414` semibold percent and 11pt name."
- "Create a particle tool tile: 30pt continuous rounded rect with a `#173063→#0E1A3A` vertical gradient, a Canvas drawing a Fibonacci sphere of 260 dots (0.9–2pt, white/blush, opacity by depth), a centred serif 19pt bold two-line title, 12pt meta at 60% white, and a 36pt white-10% bookmark puck top-trailing."
- "Build a check-in picker: serif 31pt centred question, four 156pt gradient spheres offset ±58pt into a 2×2 overlapping cluster, unselected at 50% opacity, centre 66pt white circle with a light plus, then two `#141416` capsule pills with serif numerals."
