---
version: alpha
name: Amber Datemark
description: "A pure-black camera-instrument iOS style: full-bleed frames on a #000 canvas, a white right-aligned timestamp block burned into the top-right corner of every image, a hairline amber reticle, and a text-only mode strip where the single selected word turns amber. White is ink and the shutter; amber means 'selected / now'; red appears only for recording."
colors:
  primary: "#FFFFFF"
  accent: "#F5A524"
  dark:
    canvas: "#000000"
    surface: "#0D0D0E"
    raised: "#1A1A1C"
    hairline: "#2A2A2D"
    track: "#3A3A3E"
    ink: "#FFFFFF"
    secondary: "#A1A1A6"
    tertiary: "#636368"
    amber: "#F5A524"
    reticle: "#FFE1A0"
    record: "#FF2D21"
    live: "#34D17B"
typography:
  display: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -1.0px }
  figure: { fontFamily: SF Pro, fontSize: 64px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2.2px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.7px }
  stamp: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.12 }
  stamp-small: { fontFamily: SF Pro, fontSize: 9.5px, fontWeight: 600, lineHeight: 1.1 }
  mode: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  value: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.4px }
  button: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 4px
  viewfinder: 6px
  format-row: 8px
  card: 10px
  pill: 9999px
  shutter: 9999px
spacing:
  margin: 20px
  chrome-margin: 22px
  tile-gap: 4px
  card-padding: 18px
  card-gap: 12px
  section-gap: 26px
  stamp-inset: 16px
  shutter-size: 74px
  pill-height: 50px
---

# Design System: Amber Datemark (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode is the canonical look.

## 1. Visual Theme & Atmosphere

Amber Datemark is a camera that behaves like a measuring instrument. The canvas is true black (`#000000`) so that the only light on screen comes from the frame itself and from the white type laid over it.

The signature move is **the stamp**: a block of white, right-aligned text pinned to the top-right corner of every image — date and time to the second on line one, coordinates on line two, then a blank half-line and the place name. It is rendered in plain SF Pro with tabular digits and a soft black drop shadow so it reads as *burned into* the picture rather than placed on top of the UI.

Colour is rationed. **White** is ink, the shutter ring and the single primary pill. **Amber** (`#F5A524`) marks exactly one thing per group — the selected mode word, the active zoom stop, the peak hour, the chosen stamp format. A paler amber (`#FFE1A0`) draws the thin focus reticle. **Red** (`#FF2D21`) is reserved for recording. All warmth otherwise comes from the photographs.

**Key Characteristics:**
- True-black `#000000` canvas; chrome is bare white SF Symbols at 22pt semibold with no containers
- Right-aligned white stamp block burned into the top-right of every frame, tabular digits, shadow `black 55% / r3`
- Hairline amber reticle: two 1.5pt × 42pt capsules crossing at frame centre with a faint amber glow
- Text-only mode strip (Video · Photo · Square · Timelapse), 16pt semibold; selected word amber and centred over the shutter, last word shown whole but fading toward the edge
- 74pt shutter: 4pt white ring, 8pt gap, solid white disc (red disc when recording)
- Mono uppercase eyebrows (11pt, +1.4 tracking) for metadata labels, like engraved lens markings

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: stamp text, icons, titles, shutter, primary pill fill, default data bars.
- **Secondary** `#A1A1A6`: captions, units, legend labels.
- **Tertiary** `#636368`: mono eyebrows, axis labels, country names.

### Surfaces
- **Canvas** `#000000` — every screen background and the tab strip and detail action bar (fully opaque, so scrolling content never ghosts through).
- **Surface** `#0D0D0E` — cards and format rows; always with a 0.5pt Hairline border, never a shadow.
- **Hairline** `#2A2A2D` (0.5pt) — card borders, table rules, tab-strip top rule.

### Signal colours
- **Amber** `#F5A524`: the one selected item per group, the trend delta, the best-day bar, the peak-hour bars. Never a large fill, never body text.
- **Record red** `#FF2D21`: recording disc, the video dot on thumbnails, the Video segment of the mode-split bar.
- **Live green** `#34D17B`: the 6pt GPS-lock dot and one hand of the stamp-dial glyph. Nothing else.

Contrast: Ink on Canvas 21:1; Amber on Canvas 10.6:1; Secondary on Surface 7.4:1. Tertiary is label-only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 64pt | 700 | −2.2 | The one hero number on the Log screen |
| Display | SF Pro | 40pt | 700 | −1.0 | Screen titles: Roll, Log |
| Title | SF Pro | 30pt | 700 | −0.7 | Place name on a detail screen |
| Stamp | SF Pro | 16–17pt | 500 / 400 | 0 | Burned-in block; line 1 medium, others regular |
| Mode | SF Pro | 16pt | 600 | 0 | Mode strip, tab strip, filter strip |
| Value | SF Pro | 17pt | 600 | 0 | Metadata values, day headers (19pt) |
| Eyebrow | SF Mono | 11pt | 500 | +1.4 | Uppercase labels: CAPTURED, ALTITUDE |
| Button | SF Pro | 16pt | 600 | 0 | Pill labels |

Principles: every number uses `.monospacedDigit()` so a ticking clock never jitters. Stamps are always right-aligned and never truncated with an ellipsis mid-date. Uppercase is allowed only in mono eyebrows and micro status lines.

## 4. Component & Surface Craft

- **Stamp block**: `VStack(alignment: .trailing)`, line gap 0.08 × size, a 0.62 × size gap before the place line; inset 16pt from the frame's top and trailing edges.
- **Viewfinder**: full-width frame, 6pt radius, thirds grid in white 13% at 0.5pt, reticle centred, a two-line mono status (green dot + `GPS ±4 m`, format line) top-left opposite the stamp.
- **Top chrome**: six bare icons spaced evenly across 22pt margins; the last is always a double chevron (`chevron.left.2`), which also serves as Back on detail.
- **Mode / tab strip**: plain words, no icons, no capsule. The tab strip adds a 4pt amber dot under the selected word and a 0.5pt hairline above.
- **Shutter row**: 44pt last-shot thumbnail (5pt radius, white 25% hairline) · 74pt shutter · 42pt stamp-dial glyph (white ring, green and red hands, amber hub).
- **Roll tiles**: one 3:2 hero tile, then rows of three 4:5 tiles, 4pt gaps, 4pt radius. Video/timelapse tiles get a black-55% capsule with a red dot and mono duration, bottom-left.
- **Pills**: 50pt capsules. Primary = white fill, black label, 8pt amber dot before the label. Secondary = 1pt white-40% outline, white label.

## 5. Layout, Spacing & Rhythm

- Content margin 20pt; camera chrome uses 22pt so icons align with the shutter row.
- The cover is a strict three-band stack: icon row → viewfinder (flexible) → mode strip + shutter row. Nothing overlaps the frame except stamp, reticle, grid and zoom controls.
- Title block sits 10pt under the safe area; filter strip 22pt below; sections 26–28pt apart; cards 12pt apart.
- Detail imagery bleeds under the status bar at 0.92 aspect; controls float over a black 50% → 0% top scrim.

## 6. Data, Media & Interactive States

- **Hour dial**: 24 radial bars, midnight at 12 o'clock, 5pt round-capped strokes from a 50% inner radius; white 88%, hours under 10 marks in Track, the two peak hours amber. Mono `0 / 6 / 12 / 18` labels outside, `24h` in the centre.
- **Daily strip**: 30 capsule bars, 3pt gaps, 64pt max; weekdays white 42%, weekends white 90%, the best day amber.
- **Mode split**: a single 5pt segmented capsule — white Photo, red Video, amber Timelapse — with a dot legend beneath.
- **Imagery**: placeholder frames are drawn procedurally (dusk skylines with lit windows and water glitter, layered ridges, open sea) and always end with a 45–50% black radial vignette so white stamps stay legible.
- **Selection**: amber text, or a 1pt amber outline plus checkmark on format rows. Never a filled highlight.

## 7. Do's & Don'ts

**Do**
- Put the stamp on every image, top-right, right-aligned, with seconds.
- Keep the canvas pure black and let photographs supply all colour.
- Limit amber to one selected item per group.
- Keep corners tight (4–10pt) and borders at 0.5pt.

**Don't**
- Don't use blur materials, glass capsules or drop-shadowed cards.
- Don't fill buttons with amber or red; the primary pill is white.
- Don't centre or left-align a stamp, and don't set it in a decorative or monospaced face.
- Don't introduce extra accent hues in charts — white, amber and (for video) red only.
