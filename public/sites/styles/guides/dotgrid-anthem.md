---
version: alpha
name: Dotgrid Anthem
description: "A monochrome, stage-dark iOS style for independent music distribution: near-black canvas, a hex-packed dot-matrix world map whose cities glow as white orbs, heavy grotesque headlines, tracked all-caps labels, and paired square-shouldered buttons — outlined on the left, solid paper-white on the right. Colour exists only inside artwork; the interface itself is black, grey and white."
colors:
  primary: "#F7F7F4"
  accent: "#FFFFFF"
  dark:
    canvas: "#0A0A0B"
    surface: "#161618"
    raised: "#222225"
    hairline: "#FFFFFF1A"
    outline: "#FFFFFF47"
    ink: "#F5F5F2"
    secondary: "#A8A8AB"
    tertiary: "#6E6E73"
    dot: "#858587"
    dot-ghost: "#FFFFFF12"
    paper: "#F7F7F4"
    on-paper: "#0D0D0F"
typography:
  figure: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.6px }
  hero-title: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -1.2px }
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.7px }
  screen-title: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  metric: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.3px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.9px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.7px }
  tab: { fontFamily: SF Pro, fontSize: 9.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.0px }
rounded:
  tile: 4px
  tag: 6px
  button: 7px
  inset-row: 9px
  card: 16px
  dot: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  tile-gap: 10px
  button-gap: 14px
  section-gap: 28px
  button-height: 54px
  map-pitch: 12.4px
  tab-height: 60px
---

# Design System: Dotgrid Anthem (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Dotgrid Anthem looks like the lighting desk at the back of a venue: the room is black, and the only things that shine are the things that matter. The canvas is a near-black `#0A0A0B` with a faint cool cast — never pure `#000000`, never navy. On it sit charcoal cards (`#161618`) that are barely lighter than the room, each holding one inset row a step brighter (`#222225`) to mark what is currently "number one".

The signature move is **the dotgrid**. Geography, time and progress are all drawn with the same vocabulary: small grey discs on a hex-packed lattice. The world map is a field of `#858587` dots where each streaming city is replaced by a pure-white orb with a soft radial halo, sized by volume. The daily chart is the same lattice stood on end — columns of dots over a ghost grid — and store delivery is a two-row strip of 38 dots, filled or hollow. Nothing in the data layer is a line or a solid bar taller than 8pt.

Type is a heavy neutral grotesque (SF Pro 700) set tight for headlines, countered by **wide-tracked all-caps eyebrows** (+1.7) that label everything like a mixing console. Actions come as a pair of square-shouldered rectangles: outlined on the left, solid paper-white with black caps on the right.

**Key Characteristics:**
- Near-black canvas `#0A0A0B`; charcoal cards `#161618`, 16pt radius, 1pt white-5% edge, no shadows
- Hex-packed dot-matrix map: dots `#858587`, radius = 0.36 × pitch, row pitch = 0.866 × column pitch
- City orbs: solid white disc (3–13pt radius) + radial halo white 42% → 0% at 3.2× radius
- Monochrome interface — white is the only accent; hue lives only inside artwork
- All-caps eyebrows, 11.5pt bold, +1.7 tracking, on every card header and section
- Button pair: outlined (1pt white 28%) + solid paper `#F7F7F4`, 54pt tall, 7pt radius, heavy caps
- Artwork tiles with 4pt corners, name top-left over a black scrim, white brand tag bottom-right

## 2. Color Palette & Roles

### Ink
- **Ink** `#F5F5F2`: headlines, figures, active row text, active tab.
- **Secondary** `#A8A8AB`: body copy, inactive ranked rows, default eyebrows.
- **Tertiary** `#6E6E73`: axis labels, deltas, inactive tabs, "see all" links.

### Surfaces
- **Canvas** `#0A0A0B`: the only background; also the fade colour under maps and hero art.
- **Surface** `#161618`: cards, segmented-control track.
- **Raised** `#222225`: the highlighted inset row inside a card.
- **Hairline** white 10% (1pt): card-header rules, row separators, tab bar top edge.
- **Outline** white 28% (1pt): outlined buttons and square icon buttons.

### Light as accent
- **Paper** `#F7F7F4` with **On-paper** `#0D0D0F` text: the primary button, selected segment, status chip (`LIVE`), delta chip and brand tags.
- **Dot** `#858587`: map land, past chart columns, secondary split segments. Future/partial columns drop to 55%.
- **Dot-ghost** white 7%: the empty lattice behind chart columns.
- **Pure white** `#FFFFFF`: city orbs, the selected chart column, filled delivery dots — reserved for "live signal".

Never use green/red for deltas; a rise is an up-right arrow on a paper chip, everything else is tertiary grey.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 50pt | 700 | −1.6 | Headline stat, monospaced digits |
| Hero Title | SF Pro | 40pt | 700 | −1.2 | Release name over artwork |
| Display | SF Pro | 31pt | 700 | −0.7 | Onboarding headline, 2 lines |
| Metric | SF Pro | 20pt | 700 | −0.3 | Trio stats |
| Body | SF Pro | 16.5pt | 400 | 0 | Onboarding copy, secondary colour |
| Button | SF Pro | 14pt | 800 | +0.9 | All caps |
| Eyebrow | SF Pro | 10–12pt | 700 | +1.7 | All caps labels |
| Tab | SF Pro | 9.5pt | 700 | +1.0 | All caps tab labels |

Principles: two voices only — heavy tight sentence-case for content, tracked caps for labels. No serif, no italic, no thin weights. All numerals use `.monospacedDigit()` and right-align in ranked rows.

## 4. Component & Surface Craft

- **Ranked card**: surface card, 16pt radius. Header row (28pt h / 17pt v padding) with two eyebrows in Ink — label left, unit right — then a full-width 1pt hairline. Rows sit in a 12pt inset; rank 1 is 46pt tall on Raised with 9pt radius, others 34pt, transparent, Secondary.
- **Buttons**: 54pt tall, 7pt continuous radius, heavy caps. Outlined = black 35% fill + 1pt white 28% stroke. Solid = Paper fill, On-paper label. Always as a left/right pair with a 14pt gap; a compact 40pt version lives inside cards.
- **Artwork tile**: 4pt radius, 168pt tall in a 2-column grid with 10pt gutters. Top scrim black 64% → 0% over the upper half; name in white 15.5pt bold at 12/11pt inset with a 9.5pt caps fee line. Brand tag: Paper rectangle 40pt tall, min 84pt wide, flush to the bottom-right, only its top-left corner rounded (6pt).
- **Tab bar**: flat Canvas with a hairline top edge; 5 items; active item Ink with a 26×2pt white tick above the glyph; inactive Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 18pt; section gap 28pt; eyebrow-to-content gap 14pt.
- Cover: the map owns the top 500pt and bleeds off both sides; the ranked card overlaps its faded bottom; headline 26pt under the card; pager 26pt; button pair pinned 10pt above the home indicator.
- Screen heads are a stacked eyebrow + 29pt title, left-aligned, with one control on the right.

## 6. Data, Media & Interactive States

- **Dot map**: column pitch 12.4pt on the cover (4.8° longitude per column), 6pt in cards (6° per column). Odd rows shift half a pitch. Land is drawn dot by dot; water is simply absent. City orbs are drawn last, above the lattice.
- **Dot bars**: one column per day, pitch = width ÷ count, dot radius 0.34 × pitch. Empty cells show dot-ghost; filled cells Dot; the selected day is pure white with a halo on its top dot and a white 11.5pt bold callout above.
- **Delivery strip**: 2 × 19 dots; delivered = solid white, pending = 1.5pt Dot ring.
- **Split bar**: 8pt tall, 3pt gaps, 3pt outer radius; segments white / Dot / Dot 45%, mirrored by 8pt legend dots in the rows below.
- **Pressed**: solid button drops to 88% opacity; outlined button fills white 8%. **Disabled**: Raised fill, Tertiary label. **Selected** is always Paper or Raised, never a tint.

## 7. Do's & Don'ts

**Do**
- Draw geography, time series and progress with dots on a shared lattice.
- Reserve pure white for live signal: orbs, the selected column, delivered dots, the primary button.
- Label every card and section with a tracked all-caps eyebrow.

**Don't**
- Don't introduce a brand hue, gradient button or coloured delta — the interface is greyscale.
- Don't use pure `#000000` backgrounds, drop shadows, or glass blur on cards.
- Don't use capsule buttons or large-radius tiles; softness belongs to the dots, not the chrome.
- Don't draw line charts or solid bar charts taller than 8pt.
