---
version: alpha
name: Long Fetch
description: "A night-watch surf-forecast style: blue-black slate canvas, heavy white grotesk headlines, one seafoam-mint action colour, and scientific colour reserved for the data itself — rainbow wind-field maps with white flow streaks, a polar energy spectrum on an abyss-indigo panel, and swell periods colour-coded from lime to violet."
colors:
  primary: "#6ED6BC"
  accent: "#B274FF"
  dark:
    canvas: "#131A21"
    surface: "#1A232C"
    raised: "#222D38"
    abyss: "#0C1130"
    hairline: "#2C3945"
    ink: "#EDF1F3"
    secondary: "#9BA9B4"
    tertiary: "#61707C"
    mint: "#6ED6BC"
    mint-ink: "#0D1B1C"
    period-lime: "#B4E33D"
    period-amber: "#FFC53D"
    period-orange: "#FF7F3F"
    period-magenta: "#EC4FCB"
    period-violet: "#B274FF"
typography:
  display: { fontFamily: SF Pro, fontSize: 35px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1.0px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.6px }
  card-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  lede: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
rounded:
  row: 10px
  day: 13px
  button: 16px
  tile: 16px
  card: 18px
  panel: 22px
  map-inner: 22px
  map-frame: 30px
  tab-bar: 24px
  chip: 9999px
spacing:
  margin: 20px
  cover-margin: 24px
  panel-padding: 16px
  map-frame-padding: 8px
  card-gap: 10px
  section-gap: 26px
  row-height: 36px
  button-height: 56px
  tab-height: 64px
---

# Design System: Long Fetch (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Long Fetch looks like a forecaster's desk at four in the morning. The canvas is a blue-black slate (`#131A21`) that never goes to pure black, so the instruments on it can glow. Chrome is deliberately quiet — one step lighter for surfaces (`#1A232C`), a 1pt cool hairline (`#2C3945`), white-grey type — and then the data arrives in full scientific colour.

The signature move is **the wind-field map**: a procedurally painted speed field running blue → teal → green → yellow → orange → red → magenta, blurred soft, with hundreds of short white flow streaks curling around a storm eye and thin dark coastlines on top. It always sits inside a matte frame: an inner 22pt-radius image inset 8pt within a 30pt-radius surface card, like a slide in a mount.

The second motif is **period colour**. A swell's period in seconds is never plain text: 8s lime, 11s amber, 14s orange, 16s magenta, 18s+ violet. The same five colours tint table tags, sparklines, legend dots and scatter points, so the eye learns "purple means powerful" without a key.

Everything actionable is **seafoam mint** (`#6ED6BC`) with near-black label text: the one big button, the selected day, the live marker, the slider. Mint is also the lede voice — a single semibold line under each headline.

**Key Characteristics:**
- Slate canvas `#131A21`; surfaces `#1A232C` with 1pt `#2C3945` hairline, no visible shadow on cards
- Bold SF Pro headlines (700, −0.9 to −1.0 tracking) in ink `#EDF1F3`, two short lines, full stop at the end
- Mint CTA: 56pt tall, 16pt radius, dark label, soft mint glow `22% / r18 / y8`
- Rainbow wind field with white streaks, framed in a double-radius mount
- Period tags in a five-step lime→violet scale; direction as a rotated solid arrow

## 2. Color Palette & Roles

### Chrome
- **Canvas** `#131A21` — every screen background.
- **Surface** `#1A232C` — cards, tiles, chips, circular icon buttons, tab bar, map mounts.
- **Abyss** `#0C1130` — instrument panels only (swell table, spectrum). Signals "this is raw model data".
- **Hairline** `#2C3945` — 1pt borders, slider track, inactive pager dots and rating pips.
- **Ink** `#EDF1F3` / **Secondary** `#9BA9B4` / **Tertiary** `#61707C` — headline and values / supporting copy / labels, units, inactive tabs.

### Action
- **Mint** `#6ED6BC` — primary button fill, selected day cell, "Today" badge, slider fill and knob, active tab, lede copy, live dot.
- **Mint-ink** `#0D1B1C` — the only text colour allowed on mint.

### Data
- **Period scale**: lime `#B4E33D` (<9s), amber `#FFC53D` (9–12s), orange `#FF7F3F` (12–15s), magenta `#EC4FCB` (15–17.5s), violet `#B274FF` (≥17.5s).
- **Speed ramp** (maps, spectrum, wind bars): `#29389E → #2485BD → #33B880 → #BDD63D → #FAC22E → #F56B29 → #E02938 → #DB33A8`. Continuous; never used for UI chrome.
- Row highlight for "now": white 7% on abyss.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 35pt | 700 | −1.0 | Cover headline, two lines |
| Title | SF Pro | 30–32pt | 700 | −0.9 | Screen titles |
| Figure | SF Pro | 24pt | 700 | −0.6 | Stat tile values, monospaced digits |
| Lede | SF Pro | 16pt | 600 | 0 | Mint line under headlines |
| Eyebrow | SF Pro | 13pt | 600 | 0 | Location / timestamp above titles, mint |
| Period | SF Pro | 12pt | 700 | 0 | `17s` tags in period colour |
| Scale | SF Pro | 11.5pt | 700 | +1.1 | Slider ends, upper-case centre label |

Principles: weight does the hierarchy, not size — almost everything is 600–700. Sentence case; the only capitals are the slider's centre label. All numerals `.monospacedDigit()`. Units (`ft`, `kt`, `s`) are two sizes smaller and tertiary.

## 4. Component & Surface Craft

- **Map mount**: surface card, 30pt radius, 8pt padding, hairline; inner map 22pt radius. Floating badges sit 12pt inside: 28pt capsules of canvas at 82% with 11.5pt bold labels.
- **Mint button**: full width, 56pt, 16pt continuous radius, optional trailing SF Symbol in heavy weight.
- **Instrument panel**: abyss fill, 22pt radius, hairline. Header = mint "Today" badge (20pt capsule) + bold title + info glyph. Rows 36pt with 10pt-radius highlight; footer holds model run and an outlined mint pill.
- **Spot card**: surface, 18pt radius, 16/14 padding. Left: name, distance, five 12×4pt rating pips + a short note (two words, never truncated). Middle: 58×34 sparkline in the spot's period colour with a white peak dot. Right: range in bold with arrow and period.
- **Stat tile**: surface, 16pt radius; tertiary label, 24pt bold value + unit, secondary footnote. One tile per row may take a period colour.
- **Tab bar**: floating surface slab, 24pt radius, 64pt tall, 20pt side margins, shadow `black 45% / r22 / y10`; active item mint, others tertiary. A canvas scrim (clear → canvas over the top 28pt, solid through the home-indicator area) sits behind it so scrolled content never peeks out below the slab.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt on the cover). Panel padding 16pt; card gap 10pt; section gap 26pt.
- Screen pattern: mint eyebrow → bold title → hero instrument → supporting tiles/cards.
- Onboarding pattern: centred wordmark → mounted map → left-aligned headline, mint lede, italic line → pager → CTA pinned to the bottom.

## 6. Data, Media & Interactive States

- **Wind field**: 7pt colour cells from the speed ramp blurred at 9pt; 500–600 streaks, each a 7-step integration along the flow, white at 16–50% by local speed; coastlines as 1.1pt near-black strokes with 16% black fill; storm eye = 14pt white ring + 4pt dot.
- **Polar spectrum**: indigo radial disc, rings at 5/10/15/20s, 16 spokes, 72 rim ticks, N/E/S/W labels. Energy is stacked ellipses stepping up the ramp, blurred 5pt, placed by bearing (angle) and period (radius). White dot at centre = your spot.
- **Swell trains**: scatter of dots, x = day, y = period, size = height, colour = period; dashed white-8% gridlines; dashed mint "now" line.
- **Time slider**: 4pt track, mint fill, 18pt mint knob with 3pt canvas ring and mint glow.

## 7. Do's & Don'ts

**Do**
- Let colour mean something: rainbow for speed and energy, lime→violet for period, mint for action.
- Mount every map in the double-radius frame with its two floating badges.
- Keep headlines to two short bold lines and follow with one mint lede.
- Use the abyss panel when a card holds a table or a plot.

**Don't**
- Don't use mint for data or ramp colours for buttons.
- Don't use pure black backgrounds or drop shadows on cards; the hairline separates.
- Don't write a period without its colour or a bearing without its arrow.
- Don't place more than one mint button on a screen.
