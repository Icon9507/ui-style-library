---
version: alpha
name: Cornflower Orbit
description: "A studio-dark mobility style: ink-navy canvas lit by one soft blue spotlight, a pale capsule-limbed mannequin standing on a shadowed floor, a thin white measurement orbit wrapped around its torso with left/right degree readouts, frosted glass HUD tiles floating beside it, and a single cornflower-blue action slab. Progress is always the same blue-to-cyan-to-mint flow; amber appears only where one side of the body lags."
colors:
  primary: "#5B8DEF"
  accent: "#5FE0A6"
  dark:
    canvas: "#161A22"
    canvas-deep: "#0E1117"
    canvas-lift: "#222834"
    surface: "#1E232D"
    surface-hi: "#2A313E"
    glass: "#FFFFFF1A"
    glass-edge: "#FFFFFF29"
    hairline: "#FFFFFF14"
    text: "#F4F6FA"
    secondary: "#A6AEBD"
    tertiary: "#6B7385"
    blue: "#5B8DEF"
    cyan: "#4FC3E8"
    mint: "#5FE0A6"
    amber: "#F2B866"
    figure-light: "#F7F9FD"
    figure-shade: "#B4BDCE"
    figure-back: "#566076"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 600, lineHeight: 1.14, letterSpacing: -0.3px }
  title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 42px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.3px }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  readout: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  button: 16px
  glass-tile: 18px
  row-card: 22px
  hero-card: 26px
  thumb: 16px
  tab-bar: 24px
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 14px
  row-gap: 10px
  button-height: 56px
  tab-item-height: 52px
  orbit-stroke: 1.5px
  bar-height: 4px
---

# Design System: Cornflower Orbit (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Arcwell**, a fictional mobility-testing and stretching coach.

## 1. Visual Theme & Atmosphere

Cornflower Orbit looks like a photo studio after the lights go down. The canvas is ink navy (`#161A22`), slightly lifted at the top (`#222834`) and sinking to near-black (`#0E1117`) at the bottom, with one soft cornflower spotlight behind the subject. The subject is never a photograph: it is a **pale mannequin built from round-capped capsule strokes**, front limbs near-white, back limbs slate, standing on a blurred floor shadow.

The signature is **the orbit**: a 1.5pt white ellipse wrapped around the mannequin's torso, split in two halves so the back half passes dimly behind the body and the front half crosses bright in front of it. A small glowing knob rides the line; tiny all-caps labels at each end read `LEFT SIDE 72°` and `RIGHT SIDE 64°`. It says "we are measuring you" without a single chart.

Around the figure float **frosted glass HUD tiles** (white 10%, 0.5pt white 16% edge) carrying one metric each: a time bar, a score ring, a target angle. Everything actionable is one **cornflower slab** (`#5B8DEF`, 16pt radius, 56pt tall). Progress always uses the same blue → cyan → mint flow; amber is reserved for asymmetry.

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#161A22`: every screen background. **Canvas Deep** `#0E1117`: gradient floor, CTA dock. **Canvas Lift** `#222834`: gradient ceiling.
- **Surface** `#1E232D`: list rows, stat cards, capsule chips. **Surface Hi** `#2A313E`: thumbnail wells, hero card gradient start.
- **Glass** white 10% + **Glass Edge** white 16%: anything floating over the stage.
- **Hairline** white 8% (0.5pt): card borders and row separators.

### Text
- **Text** `#F4F6FA`: headlines, values, selected tab. **Secondary** `#A6AEBD`: body and meta. **Tertiary** `#6B7385`: eyebrows, axis letters, unselected tabs.

### Signal
- **Cornflower** `#5B8DEF`: the primary button, Start pill, spotlight glow, flow start.
- **Cyan** `#4FC3E8`: flow midpoint, pre-workout tag.
- **Mint** `#5FE0A6`: flow end, measured-angle arc, positive deltas, completed days, eyebrow dot.
- **Amber** `#F2B866`: the lagging side's value and bar, the streak flame. Nothing else.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 29pt | 600 | −0.3 | Cover headline, centred, 2 lines |
| Title | SF Pro Rounded | 27–28pt | 600 | −0.3 | Screen and pose titles |
| Figure | SF Pro Rounded | 42pt | 700 | −1.0 | Score inside the ring; `%` at 17pt |
| Card Title | SF Pro Rounded | 25pt | 600 | −0.3 | Today's routine |
| Row Title | SF Pro Rounded | 16pt | 600 | 0 | Routine rows, cue titles |
| Readout | SF Pro Rounded | 17–22pt | 700 | 0 | Degrees, minutes |
| Button | SF Pro Rounded | 17pt | 600 | 0 | Primary slab |
| Body | SF Pro | 16pt | 400 | 0 | Cover copy, line spacing +4 |
| Meta | SF Pro | 12.5–13.5pt | 400–600 | 0 | Focus areas, notes |
| Eyebrow | SF Pro | 9.5–11pt | 700 | +0.8–1.0 | All-caps labels, side names |
| Tab | SF Pro | 10.5pt | 600 | 0 | Tab labels |

Principles: rounded for anything you read at a glance, plain SF for anything you read in a sentence. All-caps is allowed only at ≤11pt with positive tracking. Numerals in comparison rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Mannequin**: drawn in `Canvas` from normalised joints (head, shoulder, hip, two arms, two legs). Draw order: back leg, back arm, torso, front leg, head, front arm. The measured joint gets a 3%-radius mint ring with a canvas-deep core.
- **Orbit**: two trimmed ellipses (0–0.5 front, 0.5–1 back) sandwiching the figure; width ≈ 106% of the figure, height ≈ 17% of its width.
- **Angle wedge**: mint 16% fill, 2.5pt mint arc, dashed guide rays (3 on / 5 off), degree label at 1.55× radius.
- **Glass tile**: 12–14pt padding, one metric, label 11–12pt semibold; ring tile is 104pt wide with a 58pt ring.
- **Primary slab**: full width minus margins, 56pt, 16pt continuous radius, shadow `#5B8DEF 35% / r18 / y8`.
- **Today card**: 236pt tall, 26pt radius, diagonal `#2C3546 → #1B202A` gradient, blue radial behind a 150pt figure in the upper right (kept clear of the bottom row), text column on the left, Start pill plus two glass meta pills on the bottom row.
- **Routine row**: titles stay short enough for one line without truncation; 22pt radius Surface card, 68pt thumbnail well (16pt radius) holding a 58pt mannequin, tag eyebrow with a 5pt dot, minutes stacked on the right.
- **Tab bar**: floating 24pt-radius slab `#232935`, 6pt inner padding, four 52pt items with glyphs in a fixed 22pt box so labels share a baseline; selected item sits on a white 10% rounded rect with white glyph and label.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 18pt; card gap 14pt; row gap 10pt.
- Cover: wordmark row → 410pt stage → headline → body (34pt side inset) → page-dot capsule → slab → text link. The stage always occupies the upper half.
- Feed: eyebrow date + greeting, week strip, one hero card, one chip row, then rows. Only one hero card per screen.
- Detail: 266pt stage, then eyebrow, title, paired side tiles, numbered cues; the slab docks over a 28pt fade into Canvas Deep.
- Bottom content inset ≥ 120pt on tabbed screens.

## 6. Data, Media & Interactive States

- **Score ring**: 11pt stroke (5pt in tiles), round cap, angular flow gradient starting at 12 o'clock, track white 12%.
- **Flow bar**: 4pt capsule, track white 14%, flow fill, 3pt white tick 8pt taller than the bar at the head.
- **Symmetry butterfly**: area name centred in an 84pt column, 6pt bars growing outward left and right, values at the far edges; when the gap exceeds 8 points the weaker bar and number turn amber.
- **Week strip**: 34pt circles; done = mint 16% fill with a mint check, today = partial flow ring around the date, future = hairline outline.
- **Deltas**: mint with an up-right arrow; regressions use Secondary text, never red.

## 7. Do's & Don'ts

**Do**
- Keep one mannequin and one orbit as the hero of any stage; let glass tiles orbit it, not cover it.
- Use the flow gradient for every measure of progress so bars and rings read as one family.
- Pair left and right values whenever a joint is shown, and flag the weaker side in amber.
- Let the cornflower slab be the only filled button on screen.

**Don't**
- Don't use pure black or neutral grey backgrounds; the canvas is always blue-tinted ink.
- Don't add red, or use amber for decoration.
- Don't thicken the orbit beyond 1.5pt or give it a gradient; it is a measuring line.
- Don't use system `List`, grouped forms, or a standard navigation bar.
