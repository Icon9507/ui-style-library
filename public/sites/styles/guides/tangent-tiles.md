---
version: alpha
name: Tangent Tiles
description: "A playful-but-literate iOS learning style: warm oat canvas, white puzzle cards fanned at a tilt, a medium serif with italic emphasis for every headline, plain SF Pro for explanation, and chunky 'ledge' controls — flat pills and tiles sitting on a darker slab of their own colour. One vivid green means go; a dashed green outline means 'you are here'."
colors:
  primary: "#0E0E0D"
  accent: "#25C45A"
  light:
    canvas: "#F4F2EE"
    surface: "#FFFFFF"
    well: "#ECE9E3"
    hairline: "#E2DFD8"
    ledge: "#D6D2CA"
    ink: "#0E0E0D"
    text: "#2A2927"
    secondary: "#73706A"
    tertiary: "#A8A49D"
    green: "#25C45A"
    green-edge: "#16983F"
    green-wash: "#E2F7E8"
    tile-yellow: "#FFCE3A"
    plot-blue: "#3D6BF2"
    night: "#1D1F2E"
  dark:
    canvas: "#141412"
    surface: "#1F1E1C"
    well: "#2A2926"
    hairline: "#34322E"
    ledge: "#0A0A09"
    ink: "#F4F2EE"
    text: "#E0DDD6"
    secondary: "#A09C95"
    tertiary: "#6E6B65"
    green: "#2FD166"
    green-edge: "#178F3D"
    green-wash: "#173622"
    tile-yellow: "#FFCE3A"
    plot-blue: "#6C8FF7"
    night: "#0F1019"
typography:
  display: { fontFamily: New York, fontSize: 31px, fontWeight: 500, lineHeight: 1.12, letterSpacing: -0.6px }
  figure: { fontFamily: New York, fontSize: 58px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -1.5px }
  question: { fontFamily: New York, fontSize: 27px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.5px }
  card-title: { fontFamily: New York, fontSize: 25px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.4px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  tile: 17px
  choice: 18px
  card: 28px
  pill: 9999px
  bar: 8px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 14px
  section-gap: 28px
  pill-height: 54px
  ledge-depth: 4px
  fan-step: 117px
  fan-tilt: 7.5deg
---

# Design System: Tangent Tiles (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Tangent Tiles looks like a well-made maths workbook that happens to be a toy. The canvas is a warm oat off-white (`#F4F2EE`); everything interactive is a clean white object on top of it. There are no gradients, no glass, no glow — depth comes from one device only: **the ledge**. Every pressable thing (pill, lesson tile, answer choice, round icon button) is a flat shape sitting on a 3–4pt slab of a darker tone of itself, like a keycap seen straight on. It makes the UI feel pressable without a single blurred shadow.

The cover opens with **a fan of five tilted puzzle cards** bleeding off both edges — an area model in yellow tiles, a scatter plot beside a jar of pink marbles, a dark grid of violet gems, a blue sine wave. They are tiny real problems, and their saturated textbook colours appear *only* inside illustrations.

Voice is split by typeface. **Headlines, questions and maths are serif** (New York, medium), with one or two *italic* words carrying the emphasis. **Explanation and chrome are SF Pro**, mostly in two warm greys. Vivid green (`#25C45A`) is reserved for "go" and "done"; a **dashed green outline** marks the current thing — the lesson you are on, today in the week row, the tutor's glyph.

**Key Characteristics:**
- Warm oat canvas `#F4F2EE`; white cards with 28pt continuous radius and a barely-there shadow (`black 5% / r14 / y6`)
- Ledge controls: flat fill + darker slab offset 4pt down (green on `#16983F`, white on `#D6D2CA`)
- Serif display with italic emphasis words; centred on the cover, left-aligned elsewhere
- Fan of five 128×176 mini cards, each rotated 7.5° more than its neighbour and stepped 117pt, edges cropped by the screen
- Dashed green stroke (2.5pt, round caps) as the single "current / in progress" signal

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0E0E0D`: serif headlines, key numerals, selected tab, non-highlighted chart bars, the black commit pill.
- **Secondary** `#73706A`: row metadata, units, white-pill labels.
- **Tertiary** `#A8A49D`: cover lede, eyebrows, dates, unselected tabs, locked items.

### Surfaces
- **Canvas** `#F4F2EE` — the only page background.
- **Surface** `#FFFFFF` — cards, white pills, tiles, tab bar.
- **Well** `#ECE9E3` — unfilled progress segments, locked tiles, empty bars, letter badges.
- **Ledge** `#D6D2CA` — the slab under every white control. **Hairline** `#E2DFD8` — tab bar top rule and unselected choice borders.

### Go green
- **Green** `#25C45A`: primary pill, completed lesson tiles, filled progress, today's bar, selected choice border and badge.
- **Green edge** `#16983F`: the slab under green controls; also green text on light (eyebrows, deltas) because it passes contrast.
- **Green wash** `#E2F7E8`: selected choice fill, delta capsules, code chips.

### Diagram colours (content only)
Tile yellow `#FFCE3A` with wash `#FFF1C2` and amber `#F4A72C`; plot blue `#3D6BF2`; marble pink `#F04FB0`; gem violet `#7B5CF5`. One colour per subject — Algebra yellow, Logic violet, Probability pink, Python blue. Never used for buttons, text or backgrounds of chrome.

Contrast: Ink on Canvas 17.3:1; Secondary on Surface 4.9:1; Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 31pt | 500 | −0.6 | Cover headline, screen titles (30pt) |
| Figure | New York | 58pt | 400 | −1.5 | Streak numeral; 32pt for stat tiles |
| Question | New York | 27pt | 500 | −0.5 | The puzzle prompt |
| Card Title | New York | 25pt | 500 | −0.4 | Current lesson; 22pt for section heads |
| Eyebrow | SF Pro | 11.5pt | 700 | +0.8 | Uppercase course / puzzle counter |
| Row Title | SF Pro | 17pt | 600 | 0 | Lesson names |
| Pill | SF Pro | 17pt | 600 | 0 | Button labels |
| Meta | SF Pro | 13.5pt | 400 | 0 | Row details, captions |

Principles: anything mathematical is serif, variables italic. At most two italic words per headline. Uppercase only on the eyebrow; counters use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Ledge pill**: full capsule, 54pt tall plus a 4pt slab. Green = `#25C45A` on `#16983F`, white label. White = `#FFFFFF` on `#D6D2CA`, secondary label. Black commit pill = `#0E0E0D`, no slab, white label. Pressed: face translates down by the slab depth.
- **Lesson tile**: 52×50 rounded square (17pt) on a 4pt slab. Done = green face, white check. Current = white face, green play glyph, wrapped by a 66pt dashed green rounded square. Locked = well face, tertiary lock.
- **Hero lesson card**: white, 28pt radius, 14pt padding; an 18pt-radius pale-yellow panel holds the diagram and a partially filled expression with a dashed blank; then eyebrow, serif title, 12-segment bar, green pill.
- **Choice tile**: 56pt, 18pt radius, 1.5pt hairline border, 26pt letter badge, serif expression. Selected: green-wash fill, green border and slab, green badge, trailing check.
- **Tab bar**: flat white with a 1pt hairline top rule, four filled SF Symbols in a fixed 24pt-high slot (so labels share one baseline), Ink selected / Tertiary idle. No capsule, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 20pt (14pt when the card contains an inset panel); card gap 14pt; section gap 28pt.
- Cover is a single centred column: wordmark, fan, laurel badge, headline, lede, two stacked pills, sign-in line. The fan is 250pt tall and deliberately overflows horizontally.

## 6. Data, Media & Interactive States

- **Week row**: seven 34pt circles. Done = solid green + white check; today = dashed green ring with a small rotated green tile; future = well fill.
- **Bar chart**: 26pt bars, 8pt radius, Ink fill; today's bar green with a green-edge value label; days without data are 10pt well stubs. A dashed tertiary line marks the daily goal; value labels sit on a Surface knockout so the line never strikes through a numeral. No axes, no gridlines.
- **Correct / incorrect**: correct keeps the green selected state and the commit pill turns green; incorrect swaps wash, border and slab to amber `#F4A72C` tones — never red.

## 7. Do's & Don'ts

**Do**
- Give every tappable surface a ledge; keep non-interactive cards flat with only the soft shadow.
- Set maths, questions and headlines in serif, and italicise variables and the one word that matters.
- Use the dashed green outline exactly once per screen to say "you are here".

**Don't**
- Don't use blurred drop shadows, gradients or materials to create depth — the slab does it.
- Don't put diagram colours on buttons, tabs or text.
- Don't use red for errors or streak loss; this product never scolds.
