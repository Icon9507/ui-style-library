---
version: alpha
name: Interval Ember
description: "A pitch-black, instrument-like camera style for hands-free burst shooting. A flat, square-ended ember-orange countdown bar runs edge to edge above the viewfinder; a red stop square sits inside a dashed white progress ring wrapped in a deep oxblood halo; settings read as a sentence of thin outlined capsules joined by arrows. Signal yellow marks whatever is selected or tappable. Nothing is rounded that measures time."
colors:
  primary: "#FF8A00"
  accent: "#FFD60A"
  dark:
    canvas: "#000000"
    surface: "#141414"
    raised: "#1F1F21"
    hairline: "#333333"
    hairline-soft: "#1F1F1F"
    ink: "#F5F5F2"
    secondary: "#A6A6A2"
    tertiary: "#6B6B68"
    ember: "#FF8A00"
    signal: "#FFD60A"
    record: "#FF1E0A"
    halo: "#7E1712"
    halo-deep: "#3F0C09"
typography:
  countdown: { fontFamily: SF Pro, fontSize: 132px, fontWeight: 200, lineHeight: 1.0, letterSpacing: 0px }
  headline: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  nav: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  tag: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.0 }
  readout: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 2.2px }
rounded:
  bar: 0px
  grid-cell: 0px
  thumb: 6px
  stop-square: 7px
  tag: 8px
  panel: 12px
  card: 20px
  chip: 9999px
  button: 9999px
spacing:
  margin: 16px
  chip-margin: 20px
  card-padding: 18px
  card-gap: 12px
  grid-gap: 2px
  countdown-bar: 24px
  chip-height: 34px
  button-height: 52px
  shutter-ring: 84px
  shutter-halo: 156px
---

# Design System: Interval Ember (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is **Tenframe**, a self-timer burst camera: prop the phone, walk into frame, get ten shots, keep the good ones.

## 1. Visual Theme & Atmosphere

Interval Ember looks like the back of a camera in a dark room. The canvas is true black (`#000000`) — not charcoal — so the photograph is the only lit thing on screen and the controls feel etched into the bezel rather than floating on it.

Three marks carry the identity. The **ember bar**: a flat 24pt strip of orange (`#FF8A00`) pinned to the left edge above the viewfinder, square-ended, no track — a countdown readable from across a room. The **halo shutter**: a red stop square inside a white ring, solid for frames taken and dashed for frames to come, in a 156pt oxblood halo that overlaps its neighbours. The **sequence sentence**: `WAIT → 2s ⇄ 10`, outlined capsules joined by arrows so timer logic reads like a line of type.

Colour is strictly functional. Ember means time and "kept". Signal yellow (`#FFD60A`) means selected or tappable. Record red means the camera is live. Everything else is white at reduced opacity.

**Key Characteristics:**
- True black canvas `#000000`; cards are `#141414` with a 1pt white-10% outline, never a shadow
- Square-ended ember bar, 24pt tall, flush left, no rounded caps and no background track
- Halo shutter: 156pt oxblood radial halo, 84pt ring (5pt stroke, solid = done, dashed 1.5/3.6 = remaining), 42pt red square with 7pt radius
- Outlined capsule chips, 34pt tall, 1pt white-20% stroke, no fill, joined by 11pt arrow glyphs
- Signal yellow for the selected zoom stop, nav actions, active filter, and the one primary button
- Edge-to-edge photo grid with 2pt black gutters and zero corner radius

## 2. Color Palette & Roles

### Signal colours
- **Ember** `#FF8A00`: countdown bar, review-progress strip, kept share in every chart, the "best of burst" outline and tag. Only ever a flat fill.
- **Signal** `#FFD60A`: selected zoom stop, back/nav text, active filter chip fill (black label), keeper badge, primary export button, today's weekday label.
- **Record** `#FF1E0A`: the stop square and the unsaved-frames count badge. Never used for errors or deltas.
- **Halo** `#7E1712` → `#3F0C09`: radial gradient behind the shutter only.

### Neutrals
- **Canvas** `#000000` — every screen background and the grid gutters.
- **Surface** `#141414` — cards, filter panel, tip banner.
- **Ink** `#F5F5F2` — titles, values, chip labels (at 86%).
- **Secondary** `#A6A6A2` — captions, legends, arrow connectors.
- **Hairline** white 20% (chips, outlined buttons) / white 10% (card borders, row dividers).

### Discipline
Ember and Signal never touch: a component is either "time/kept" or "selected/tappable", not both. Ink on Canvas is 19.3:1; Secondary on Surface is 7.6:1; black on Signal is 14.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Countdown | SF Pro | 132pt | 200 | 0 | Seconds left, centred over the viewfinder |
| Headline | SF Pro | 32pt | 700 | −0.6 | One two-line insight sentence |
| Figure | SF Pro | 30pt / 24pt | 700 / 600 | 0 | Ring percentage, stat values |
| Section | SF Pro | 20pt | 700 | 0 | Burst name above a grid |
| Nav title | SF Pro | 17pt | 600 | 0 | Centred screen title |
| Chip | SF Pro | 15.5pt | 500 | 0 | Outlined capsule labels |
| Body | SF Pro | 15pt / 14pt | 400 | 0 | Row labels, tip copy |
| Tag | SF Pro | 13pt | 500 | 0 | `Photo 6/10` and other on-photo tags |
| Readout | SF Pro | 11–13pt | 600 | +2.2 | Format and wordmark line, tertiary |

Principles: one typeface, weight does the work. Mode words on chips are uppercase (`WAIT`, `PHOTO`); everything else is sentence case. Every number uses `.monospacedDigit()` so counters do not jitter between frames.

## 4. Component & Surface Craft

- **Ember bar**: full-bleed row, 24pt tall, fill width = remaining time ÷ total. 12pt above, 20pt below. No radius, no track, no label.
- **Viewfinder**: edge to edge, square corners. `Photo n/total` tag top-left (26pt tall, 8pt radius, black 55%). Zoom pill bottom-centre.
- **Zoom pill**: `#1C1C1E` 82% capsule, 4pt padding; stops are 32pt circles in white 10%, the selected stop is 38pt with a bold yellow label.
- **Sequence chips**: 34pt outlined capsules with a 13pt semibold glyph and label; arrows `→` and `⇄` between them in Secondary; the mode chip is pushed to the trailing edge.
- **Halo shutter**: centred in a 96pt layout slot so the 156pt halo deliberately overlaps its neighbours. Flanked by a 56pt last-shot thumbnail (6pt radius, 24pt red count badge offset to the top-right corner) and a filled flip-camera glyph.
- **Cards**: Surface, 20pt continuous radius, 1pt white-10% outline, 18pt padding, 12pt apart.
- **Buttons**: 52pt capsules. Primary = Signal fill, black semibold label. Secondary = outlined. Rating pair is 46pt; the active rating gets a 14% yellow wash and a yellow outline.

## 5. Layout, Spacing & Rhythm

- Camera screen is a fixed stack: readout → ember bar → viewfinder (takes all spare height) → chip row (14pt above) → shutter row (34pt above, 30pt below).
- Text and cards use a 16pt margin; headline and chip rows use 20pt; photos and the grid use 0.
- Grid: three columns, square cells, 2pt gutters, scrolling under an opaque `#161616` bottom bar with a 0.5pt top hairline (no bleed-through of badges behind the bar's text).
- Detail screen: the pinned export bar sits on Canvas with a 28pt Canvas fade above it, so cards scrolling underneath dissolve instead of being cut on a hard edge.

## 6. Data, Media & Interactive States

- **Segmented ring**: ten 12pt arcs with butt ends and small gaps, one per frame of a burst; kept share in Ember, the rest white 12%. Value centred in 30pt bold.
- **Day bars**: 22pt square-ended columns; "shot" in white 14% with "kept" in Ember stacked from the baseline. Count above, weekday letter below; today's letter is bold Signal. A day with no shots shows a 3pt stub and an en dash.
- **Frame states**: kept = 24pt yellow circle with a black thumbs-up, bottom-right. Blink = frame dimmed to 55% plus a dark outlined eye-slash badge. Best of burst = 3pt ember inner border. Every cell carries its frame number top-left.
- **Media**: demo frames are drawn procedurally in `Canvas` (dusk gradient, sun glow, ridge lines, silhouetted group that shifts slightly per frame, lens vignette), so a burst looks like a real burst with no bundled images.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let photos run to the screen edge.
- Keep every time-related mark square-ended: bar, ring arcs, columns, meters.
- Let the shutter halo overlap nearby controls; it should feel like glow, not a button plate.
- Reserve yellow for selection and tap targets, ember for time and kept frames.

**Don't**
- Don't round the ember bar or give it a track, percentage or label.
- Don't add shadows, blurs or gradients to cards — the halo is the only gradient in the chrome.
- Don't use red for warnings, deletions or negative numbers; it means "recording" only.
