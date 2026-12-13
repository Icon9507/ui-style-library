---
version: alpha
name: Needle Vesper
description: "A tattoo-studio-at-night iOS style: near-black charcoal canvas, flat graphite surfaces with no shadows, and off-white paper tiles carrying black hand-inked linework as the only imagery. A compressed, heavy wordmark and compressed numerals give it flash-sheet attitude; neutral SF Pro does everything else. One deep violet fills the selected segment, and the single primary action is always a paper-white capsule with ink-black text."
colors:
  primary: "#F3F0E9"
  accent: "#5A3EA6"
  dark:
    canvas: "#0F0F10"
    surface: "#1B1B1D"
    raised: "#262628"
    hairline: "#303034"
    violet: "#5A3EA6"
    violet-bright: "#9B80F5"
    violet-dim: "#3A2D66"
    paper: "#F3F0E9"
    paper-shade: "#E4E0D6"
    ink: "#141414"
    text: "#FFFFFF"
    secondary: "#A8A8AD"
    tertiary: "#6C6C72"
typography:
  wordmark: { fontFamily: SF Pro Compressed, fontSize: 38px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0.6px }
  figure: { fontFamily: SF Pro Compressed, fontSize: 58px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 600, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  segment: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  prompt: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  button: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  style-card: 12px
  tile: 14px
  field: 16px
  card: 18px
  hero: 20px
  bar: 5px
  capsule: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  grid-gap: 12px
  rail-gap: 8px
  tile-gap: 10px
  section-gap: 22px
  segment-height: 50px
  button-height: 60px
  tab-height: 58px
---

# Design System: Needle Vesper (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Needle Vesper looks like a tattoo studio after closing: the lights are off, and the only bright things in the room are the sheets of flash pinned to the wall. The canvas is a near-black charcoal (`#0F0F10`), surfaces are flat graphite slabs (`#1B1B1D`) one step lighter, and nothing casts a shadow. Against that darkness sit **paper tiles** — warm off-white (`#F3F0E9`) rectangles carrying black linework drawn in a single pen weight: moths, serpents and daggers, dotwork moons, mandalas. The paper is the imagery; there are no photos and no gradients on content.

Attitude comes from one typographic move: the **compressed black wordmark** and the compressed numerals that reuse it. They read like a hand-painted shop sign. Everything else is quiet SF Pro in white and two greys.

Colour is rationed. A deep **violet** (`#5A3EA6`) fills the selected segment and nothing else of that size; its brighter sibling (`#9B80F5`) marks small signals — the wordmark dot, a credit drop, a liked heart, the peak bar. The primary action is never violet: it is a **paper-white capsule with ink-black text**, the same paper as the artwork, so the button feels like part of the flash sheet.

**Key Characteristics:**
- Charcoal canvas `#0F0F10`; flat graphite surfaces `#1B1B1D` / raised `#262628`; zero shadows
- Off-white paper tiles `#F3F0E9` with black `#141414` single-weight linework as the only imagery
- Compressed 900-weight wordmark and numerals; SF Pro for all other text
- Full-capsule segmented control: graphite track, violet `#5A3EA6` selected pill, 5pt inset
- Primary action = paper capsule, 60pt tall, ink label; secondary = graphite circle
- Tall style cards (96 × 172pt) with a black fade and a centred white label; selected = 2.5pt white ring
- Flat docked tab bar with a top hairline; selected tab is white, the rest tertiary grey

## 2. Color Palette & Roles

### Darkness
- **Canvas** `#0F0F10` — the only screen background.
- **Surface** `#1B1B1D` — prompt field, segment track, cards, search capsule, tab bar.
- **Raised** `#262628` — caption plates under feed tiles, inner chips, chart tracks, the secondary round button.
- **Hairline** `#303034` — 1pt field outline, 0.5pt bar dividers and icon-button rings.

### Paper & ink
- **Paper** `#F3F0E9` — artwork tiles, the primary capsule, the selected filter chip.
- **Ink** `#141414` — linework, text on paper, dark tags floating on artwork (86% opacity).

### Violet
- **Violet** `#5A3EA6` — selected segment, PRO corner tag, ordinary chart bars.
- **Violet bright** `#9B80F5` — wordmark dot, credit drop, liked heart, peak bar, stat glyphs, delta text.

### Text
- **Text** `#FFFFFF` for titles and values; **Secondary** `#A8A8AD` for descriptions and placeholders; **Tertiary** `#6C6C72` for counters and unselected tabs.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Wordmark | SF Pro Compressed | 38pt | 900 | Brand line top-left, all caps, +0.6 tracking |
| Figure | SF Pro Compressed | 58pt | 900 | Hero stat numeral |
| Title | SF Pro | 24pt | 600 | Design name on detail |
| Section | SF Pro | 19pt | 600 | "Choose style", centred screen titles |
| Segment | SF Pro | 17pt | 600 / 500 | Selected / unselected segment labels |
| Prompt | SF Pro | 17pt | 400 | Text inside the prompt field, 1.4 line height |
| Button | SF Pro | 19pt | 600 | Primary capsule label |
| Caption | SF Pro | 14.5pt | 500 | Two-line prompt caption under a tile |
| Meta | SF Pro | 13pt | 400 | Authors, counters, spec labels |

Principles: compressed black type is reserved for the wordmark and numerals — never for sentences. Sentence case everywhere except the wordmark and the `PRO` tag. All numbers in sans rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Segmented control**: graphite capsule, 5pt inner padding, 40pt segments; selected segment is a violet capsule with white 600 label. Two or three items, equal width.
- **Prompt field**: 176pt tall, 16pt continuous radius, Surface fill, 1pt Hairline outline, 16pt padding. Bottom row: tertiary character counter left, a Raised "Surprise me" capsule (36pt, wand glyph) right.
- **Style card**: 96 × 172pt paper tile, 12pt radius. A 62pt black fade (0 → 88%) rises from the bottom; a white 13pt 600 label sits 9pt above the edge. Selected card gets a 2.5pt white ring. PRO is a violet corner tag fused into the top-right radius.
- **Feed tile**: paper art (172pt) stacked on a Raised caption plate, one 14pt clip. A dark ink tag names the style top-left; the plate holds a 2-line caption, author, and a violet-bright heart with count. Captions are written to fit two lines whole (about 36 characters) — never truncated mid-word. Stat tiles seat their glyph in a fixed 20pt box so the three numerals share one baseline.
- **Primary capsule**: full width, 60pt (58pt in a docked action bar), Paper fill, Ink label. An optional credit cost sits in a 10% ink capsule beside the label.
- **Tab bar**: docked and flat, Surface fill, 0.5pt top hairline, four items, 20pt filled glyphs.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; horizontal rails bleed to the edge and start at the 20pt margin.
- Wordmark sits 4pt below the safe area; the first control follows 12pt later.
- Section heads sit 22pt below the previous block and 12pt above their content.
- Grid: two columns, 12pt gutter. Tiles in a row: 10pt gap. Rail cards: 8pt gap.
- The primary capsule floats 12pt above the tab bar; on detail it lives in its own docked bar with a hairline.

## 6. Data, Media & Interactive States

- **Linework**: drawn in code with one round-capped stroke weight (~1.15% of the tile's short side), solid ink fills for accents, stippled dots for shading. Never colour inside artwork; stencil mode swaps ink for transfer violet `#4B3A9C`.
- **Weekly bars**: 22pt wide, 5pt radius, max 96pt tall. Ordinary bars Violet; the peak day alone is Violet bright with a white value and label. Values sit above bars, weekday initials below.
- **Share bars**: 8pt capsules on a Raised track, scaled to the largest share; the leading row is Violet bright, the rest Violet. Percentages right-aligned in secondary.
- **Delta**: Violet-bright text with an up-right arrow in a Violet-dim capsule. No red or green anywhere.
- **Selected**: white ring on tiles, violet pill in segments, paper fill on filter chips, white glyph in tabs.

## 7. Do's & Don'ts

**Do**
- Let paper tiles be the brightest thing on every screen; keep chrome dark and flat.
- Use the paper capsule for exactly one primary action per screen.
- Keep violet to the selected segment plus a handful of small signals.
- Use compressed black type for the wordmark and numerals only.

**Don't**
- Don't add shadows, blurs or glass — depth comes from three stepped greys.
- Don't fill buttons with violet or tint artwork with colour.
- Don't use photos or network images; all imagery is black linework on paper.
- Don't use red/green status colours, all-caps eyebrows, or system grouped `List` styling.
