---
version: alpha
name: Plum Viewfinder
description: "A dusk-toned film camera style for iOS: the whole chrome is one diagonal gradient from deep plum to warm umber, like a lacquered camera body under a sodium lamp. Controls are frosted white-glass capsules and circles with a faint rim; the one selected thing on each screen is a solid white pill with black text. Photos are the only saturated colour, and film looks are previewed as round thumbnails — the chosen one wears a thick white ring and doubles as the shutter."
colors:
  primary: "#FFFFFF"
  accent: "#FFB37A"
  dark:
    canvas-top: "#2C1529"
    canvas-plum: "#47223F"
    canvas-mauve: "#5E3550"
    canvas-umber: "#7A5548"
    viewfinder: "#0B0710"
    glass: "rgba(255,255,255,0.10)"
    glass-strong: "rgba(255,255,255,0.18)"
    glass-card: "rgba(255,255,255,0.08)"
    rim: "rgba(255,255,255,0.13)"
    scrim: "rgba(0,0,0,0.34)"
    ink: "#FFFFFF"
    ink-on-white: "#000000"
    secondary: "rgba(255,255,255,0.66)"
    tertiary: "rgba(255,255,255,0.40)"
    track: "rgba(255,255,255,0.14)"
    apricot: "#FFB37A"
    apricot-wash: "rgba(255,179,122,0.16)"
  light:
    canvas-top: "#F3E6EC"
    canvas-plum: "#EAD6E0"
    canvas-mauve: "#E6CFD3"
    canvas-umber: "#EBD8C8"
    viewfinder: "#0B0710"
    glass: "rgba(71,34,63,0.08)"
    glass-strong: "rgba(71,34,63,0.16)"
    glass-card: "rgba(255,255,255,0.55)"
    rim: "rgba(71,34,63,0.12)"
    scrim: "rgba(0,0,0,0.34)"
    ink: "#2C1529"
    ink-on-white: "#FFFFFF"
    secondary: "rgba(44,21,41,0.66)"
    tertiary: "rgba(44,21,41,0.40)"
    track: "rgba(44,21,41,0.14)"
    apricot: "#C8662A"
    apricot-wash: "rgba(200,102,42,0.14)"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.35 }
  readout: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  chip: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  stamp: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
  micro: { fontFamily: SF Pro, fontSize: 9.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
rounded:
  tile: 18px
  card: 26px
  photo: 30px
  pill: 9999px
  circle: 9999px
spacing:
  margin: 16px
  pill-gap: 8px
  tile-gap: 6px
  card-padding: 18px
  card-gap: 12px
  control-size: 42px
  pill-height: 34px
  shutter-ring: 82px
  thumb: 50px
---

# Design System: Plum Viewfinder (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Duskroll**, a film-look camera that shoots in 36-frame "rolls".

## 1. Visual Theme & Atmosphere

Plum Viewfinder looks like a camera body, not an app. The chrome is a single uninterrupted **diagonal gradient** — near-black plum (`#2C1529`) top-left, through aubergine (`#47223F`) and dusty mauve (`#5E3550`), to a warm umber (`#7A5548`) bottom-right — with two soft radial glows so it feels lit, not flat. No bars, no dividers, no opaque panels.

On top of it sit **white-glass controls**: circles and capsules filled with white at 10% and rimmed with a 1pt white line at 13%. The loud object is the **white pill** — solid `#FFFFFF`, black semibold text — marking the single active choice.

The camera picture is hard-edged and full-bleed, like a viewfinder window; elsewhere photos take 18pt and 30pt radii. Photos carry all the saturation, with light leak, vignette and grain baked in.

**Key Characteristics:**
- One plum→umber diagonal gradient behind every screen; never a flat fill, never a nav bar
- Frosted glass controls: white 10% fill + 1pt white 13% rim, 42pt circles and capsules
- Exactly one solid white pill per cluster marks the selection; text flips to black
- Round look thumbnails (50pt); the selected look grows to 68pt inside an 82pt white ring and acts as the shutter
- Segmented capsule (glass track, 18% white thumb) for Photo/Video and Roll/Insights
- Apricot `#FFB37A` is the single accent: focus brackets, look dot, positive delta, golden-hour ring

## 2. Color Palette & Roles

### Chrome
- **Canvas gradient** `#2C1529 → #47223F → #5E3550 → #7A5548`, top-leading to bottom-trailing.
- **Glass** white 10% — buttons, unselected pills, EXIF chips, segmented track.
- **Glass card** white 8% + rim — insight and tune cards.

### Ink
- **Ink** `#FFFFFF`: titles, figures, icons, selected-pill fill.
- **Secondary** white 66%: subtitles, unit captions, slider values.
- **Tertiary** white 40%: axis labels, counts, column heads.

### Accent discipline
- **Apricot** `#FFB37A` appears in at most three small places per screen: focus brackets and look dot on camera; delta chip and one ring on insights. Never a button fill, never body text.
- Data marks are white at stepped opacity (22% / 42% / 50% / 100%), not coloured.

Contrast: white on canvas 15.9:1 (plum) to 6.1:1 (umber). Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 700 | −0.6 | Screen title ("Roll 37", "Insights") |
| Figure | SF Pro | 52pt | 700 | −1.5 | Hero metric, monospaced digits |
| Title | SF Pro | 22pt | 700 | −0.3 | Photo caption on detail |
| Section | SF Pro | 19pt | 700 | 0 | Day headers; card titles at 17pt |
| Pill | SF Pro | 15pt | 600 | 0 | Look pills, segments, row names |
| Body | SF Pro | 14pt | 500 | 0 | Subtitles, places, captions |
| Readout | SF Pro | 13pt | 600 | 0 | ISO / shutter / EV values, monospaced |
| Stamp | SF Pro | 11pt | 700 | +1.2 | Uppercase look stamp on a photo |

Principles: heavy and compact, like engraved camera markings. Uppercase only for the look stamp and readout labels. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Glass circle**: 42pt (36–40pt in dense rows), SF Symbol at 40% of diameter, semibold, white.
- **Look pill**: 34pt tall capsule, 15pt horizontal padding, 8pt gap. Selected = white fill, black text, no rim.
- **Look thumbnail**: 50pt circular photo crop. Selected: white 3.5pt ring with a 3.5pt gap. On camera the centre thumbnail is the shutter: 68pt image inside an 82pt, 4pt ring, with neighbours at 90% opacity.
- **Segmented capsule**: glass track with 3pt inset; segments 32pt tall, 17pt padding; selected segment white 18%, unselected label at 66%.
- **Photo tile**: 18pt continuous radius, 6pt gaps, optional look label (22pt scrim capsule, bottom-left) and status glyph (24pt scrim circle, top-right).
- **Glass card**: 26pt radius, white 8% fill, 1pt rim, 16–18pt padding. No shadow.
- **Tune slider**: 4pt track (white 14%), white fill, 20pt white knob with `black 30% / r4 / y2` shadow.
- **Bottom dock**: segmented capsule between two 40pt glass circles, over a fade to `#4A2A40`.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; photos on the camera run edge to edge with square corners.
- Camera stack, top to bottom: control row (42pt) → viewfinder (flexible) → look pills (+16pt) → shutter row (84pt, +12pt) → mode row (+10pt).
- Roll: title block → pill row (+16pt) → day sections (+20pt, 10pt between header and mosaic). Mosaic = a 236pt hero beside two 120×115pt tiles, then 3-up and 4-up rows.
- Detail: the 30pt-radius photo takes all leftover height.

## 6. Data, Media & Interactive States

- **Daily bars**: 30 capsule bars, 4pt gap, 84pt max height, 6pt minimum. Weekdays white 22%, weekends 42%, best day solid white. Axis is three tertiary labels only.
- **Rings**: 6pt stroke, round cap, white 14% track, 50pt diameter with a glyph centred; apricot for golden hour, white for keep rate.
- **Ranked bars**: 8pt track (white 10%); leader solid white, others 50%.
- **Viewfinder overlay**: 0.5pt thirds grid at white 14%; apricot corner brackets (84pt, 1.5pt round stroke); scrim stamps top; ISO / S / EV / WB readouts on a 42pt scrim plate (14pt radius) and zoom dots bottom, active zoom in apricot.
- **Imagery**: every photo gets a screen-blended light leak from the top-right, a 50% black edge vignette, and 1pt grain.
- **Pressed**: glass rises to 18%; white pills scale 0.97.

## 7. Do's & Don'ts

**Do**
- Let the gradient show through every control; glass, not paint.
- Keep one white pill per cluster so the selection is readable at a glance.
- Preview looks with real imagery in circles — the thumbnail is the swatch.

**Don't**
- Don't put opaque cards, system bars or grouped `List` backgrounds over the canvas.
- Don't colour buttons; action is white, state is glass.
- Don't use apricot for more than three small marks on a screen.
