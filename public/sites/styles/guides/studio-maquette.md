---
version: alpha
name: Studio Maquette
description: "A light studio-sweep iOS style: a white pool of light fading to cool grey, one matte toy sculpture per screen that physically is the data, and a towering ultra-condensed black numeral with a caps stack hung beside it. The interface itself is flat — charcoal and white r30 tiles, monospaced caps rows on hairline leaders, black capsule controls. Only two object hues exist: one signal-red sphere for the thing today is about, and sky blue for measurement."
colors:
  primary: "#141414"
  accent: "#FF1A30"
  light:
    sweep-center: "#FFFFFF"
    sweep-edge: "#C9C9CB"
    wall: "#DADADC"
    tile-dark: "#363636"
    tile-light: "#FFFFFF"
    ink: "#141414"
    secondary: "#6A6A6C"
    tertiary: "#9E9EA1"
    hairline: "#B4B4B7"
    on-dark-ink: "#FFFFFF"
    on-dark-secondary: "#A2A2A4"
    on-dark-tertiary: "#767678"
    control: "#202020"
    object-black: "#2B2B2B"
    track: "#E4E4E6"
    signal-red: "#FF1A30"
    measure-blue: "#0AB4F5"
  dark:
    sweep-center: "#262626"
    sweep-edge: "#181818"
    wall: "#181818"
    tile-dark: "#363636"
    tile-light: "#FFFFFF"
    ink: "#F2F2F2"
    secondary: "#A2A2A4"
    tertiary: "#767678"
    hairline: "#4A4A4C"
    on-dark-ink: "#FFFFFF"
    on-dark-secondary: "#A2A2A4"
    on-dark-tertiary: "#767678"
    control: "#F2F2F2"
    object-black: "#2B2B2B"
    track: "#2E2E30"
    signal-red: "#FF1A30"
    measure-blue: "#0AB4F5"
typography:
  tower: { fontFamily: SF Pro Compressed, fontSize: 120px, fontWeight: 900, lineHeight: 0.86, letterSpacing: -2px }
  tower-tile: { fontFamily: SF Pro Compressed, fontSize: 72px, fontWeight: 900, lineHeight: 0.88, letterSpacing: -1px }
  tower-small: { fontFamily: SF Pro Compressed, fontSize: 46px, fontWeight: 900, lineHeight: 0.9, letterSpacing: -0.5px }
  caps-stack: { fontFamily: SF Pro Compressed, fontSize: 36px, fontWeight: 700, lineHeight: 0.92, letterSpacing: 0px }
  caps-stack-tile: { fontFamily: SF Pro Compressed, fontSize: 30px, fontWeight: 700, lineHeight: 0.92, letterSpacing: 0px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1px }
  stage-word: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1px }
  row: { fontFamily: SF Mono, fontSize: 13px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.2px }
  button: { fontFamily: SF Mono, fontSize: 13px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.4px }
  eyebrow: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.2px }
  axis: { fontFamily: SF Mono, fontSize: 9px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.2px }
rounded:
  tile: 30px
  segment-bar: 14px
  cell: 8px
  capsule: 9999px
  knob: 9999px
  icon-button: 9999px
  tag: 9999px
spacing:
  margin: 32px
  tile-gap: 12px
  tile-padding: 16px
  row-height: 28px
  section-gap: 28px
  button-height: 54px
  icon-button: 36px
  bottom-inset: 34px
---

# Design System: Studio Maquette (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A product-photography studio. Every screen is a seamless sweep: white light `#FFFFFF` pooled behind the object, falling off radially to `#C9C9CB` at the corners — no horizon, no wall line. On it stands **one maquette**: a matte toy sculpture lit from the upper left that *is* the data — stack height is volume, the red ball marks today, hanging blue capsules count units.

Beside it the UI reads like a spec sheet: a **tower numeral** in ultra-condensed black states the one quantity, a two-line condensed caps stack hangs to its right, and everything else is mono caps on hairline leaders and black capsule controls. Board screens swap the sweep for a flat wall `#DADADC` tiled with charcoal `#363636` and white r30 tiles. Light is the primary mode; dark uses backdrop `#181818` with identical tiles.

**Key Characteristics:**
- Radial sweep `#FFFFFF → #C9C9CB`, no horizon; tile screens on flat `#DADADC`
- One sculpture group per screen; wide soft shadow + tight contact shadow
- One tower numeral per screen/tile (84–140pt sweep, 46–92pt tile) with caps stack
- Titles: bold grotesk 30pt, tracking −1, optional 3-bar glyph after
- Mono caps labels/rows/axes 9–13pt, +1.2; data rows 28pt with hairline leader
- Tiles `#363636` / `#FFFFFF`, r30, 12pt gaps; no stroke, gradient or shadow
- Selected row/day/week = black capsule, white type
- One red sphere; blue only measures; no third hue

## 2. Color Palette & Roles

### Ink
- On sweep/white: **Ink** `#141414` (numerals, titles, values) · **Secondary** `#6A6A6C` (eyebrows, row labels) · **Tertiary** `#9E9EA1` (upcoming rows, ticks) · **Hairline** `#B4B4B7` (1pt leaders, baselines).
- On charcoal: `#FFFFFF` · `#A2A2A4` (tile eyebrows) · `#767678` (captions).

### Surfaces
- **Sweep** radial, white centre at ≈40% height behind the object. **Wall** `#DADADC`.
- **Tiles** `#363636` and `#FFFFFF`, mixed freely. **Control** `#202020`: buttons, picked capsules, knobs.
- **Track** `#E4E4E6`: remaining bar segments, set cells. **Object black** `#2B2B2B`: sculpture only.

### Accent discipline
- **Signal red** `#FF1A30`: one matte sphere per screen. Never text, button or chart series.
- **Measure blue** `#0AB4F5`: area fill, live bar segment, count capsules, 9pt status dot, platform top. Never text.

Contrast: Ink/white 18.1:1; Secondary/white 5.4:1, /wall 4.0:1 (≥11pt only); white/charcoal 11.9:1; `#A2A2A4`/charcoal 4.9:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Tower | SF Pro Compressed | 120pt (84–140) | 900 | −2 | One quantity per sweep screen; timer 84pt |
| Tower Tile | SF Pro Compressed | 72pt (46–92) | 900 | −1 | Tile hero figure or word |
| Caps Stack | SF Pro Compressed | 36pt (30–44) | 700 | 0 | Two lines beside a tower |
| Caps Stack Tile | SF Pro Compressed | 30pt | 700 | 0 | Caps stack in tiles |
| Title | SF Pro | 30pt | 700 | −1 | Screen title, sentence case |
| Stage Word | SF Pro (extruded) | 44pt | 900 | −1 | Optional tilted grey 3D word (object) |
| Row / Button | SF Mono | 13pt | 500 / 600 | +1.2 / +1.4 | Rows, capsule labels |
| Eyebrow | SF Mono | 11pt | 500 | +1.2 | Dates, counters, tile labels |
| Axis | SF Mono | 9pt | 500 | +1.2 | Ticks, captions |

Three voices only; caps-stack bottom aligns to the tower baseline. Mono is always uppercase. Chinese: PingFang SC Semibold for titles and caps-stack words (tracking 0, line height 1.1); mono labels fall back to PingFang SC Medium 12pt; numerals stay Latin.

## 4. Component & Surface Craft

- **Hero block**: eyebrow row (date left, counter right) 24pt below status bar; tower 14pt below; caps stack 12pt right with mono eyebrow above.
- **Maquette**: rendered asset, matte; shadows black 18% r40 y24 + black 35% r6 y2. Size encodes data.
- **Tile**: r30 continuous, 16pt padding; half width `(402−48−12)/2` or full; 160–200pt tall. Eyebrow top-left, figure 6pt below, object in the free corner.
- **Segment bar**: 26pt, r14, touching segments — past `#1E1E1E` white figure, live blue ink figure + `•`, remaining track. Captions 6pt below.
- **Set cells**: equal 26pt cells, r8, track fill, 2pt dark dividers.
- **Data row**: 28pt; label · 1pt leader (8pt gaps) · value right. **Picked**: black capsule, white mono, no leader.
- **Primary button**: 54pt black capsule, label left 24pt inset, glyph right. Compact: 48pt, hugs content.
- **Icon button**: 36pt black circle, white chevron, top-left.
- **Navigation**: no tab bar, no nav bar; bottom belongs to the primary action or a toggle.
- **Toggle**: ink label · 40×22pt track with 18pt black knob · tertiary off label.

## 5. Layout, Spacing & Rhythm

- Margins 32pt on sweep screens, 24pt on tile walls; tile gap 12pt.
- Title 18pt below status bar; mono subtitle 8pt below; content 20pt below.
- Section gap 28pt between maquette, rows and action; rows at 28pt pitch, 2pt apart.
- Primary button 34pt above home indicator; multiples of 4.

## 6. Data, Media & Interactive States

- **Stack chart**: one disc stack per day, height = value; rest = flat white disc; red sphere on today. Mono day letter + 9pt value (`REST`); selected day = 22pt black circle.
- **Area chart**: one solid blue area, no stroke or gradient; mono ticks on right axis; current week as black capsule tag with 1pt drop line.
- **Scrubber**: 3pt ink track, 18pt black knob.
- **Count capsules**: 6×22pt blue, one per unit done, with mono `N OF M` beside.
- **Set states**: done = ink + `DONE`; current = black capsule; upcoming = tertiary.
- **Pressed**: scale 0.97, fill `#3A3A3A` / `#F0F0F0`, 120ms; no glow.
- **Empty**: empty plinth, tower `0`, action stays.

## 7. Do's & Don'ts

**Do**
- Let one sculpture carry the data and size it truthfully.
- State one quantity per screen with one tower and its caps stack.
- Keep labels, rows and axes in mono caps, +1.2.
- Mark selection only as a black capsule with white type.
- Mix charcoal and white tiles on the flat grey wall.

**Don't**
- Never put gloss, glass or blur on the interface.
- Never add a third hue, use red on text or buttons, or show two red spheres.
- Never outline or shadow tiles.
- Never use rounded friendly display type.
- Never use photographs, or a horizon or wall behind the objects.
- Don't add tab bars, nav bars or grouped list styles.
