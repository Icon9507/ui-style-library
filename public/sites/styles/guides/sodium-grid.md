---
version: alpha
name: Sodium Grid
description: "A night-studio iOS style for a pad-based beat maker: an indigo-slate canvas that fades from dusk to near-black, one taxi-yellow 'sodium' accent used only for capsules, selection and peaks, and a loud electric hero where isometric pad tiles float on a cyan-to-violet gradient. Pack artwork carries all the colour; chrome stays quiet, flat and heavy-typed."
colors:
  primary: "#FFD426"
  accent: "#22D3F5"
  dark:
    canvas-top: "#363850"
    canvas-bottom: "#1C1D31"
    chrome: "#16172A"
    player: "#2A2B46"
    card-top: "#464862"
    card-bottom: "#33354C"
    pad-well: "#23243A"
    hairline: "#FFFFFF14"
    sodium: "#FFD426"
    sodium-deep: "#F5B800"
    on-sodium: "#1B1C2E"
    text: "#FFFFFF"
    secondary: "#A2A4BA"
    tertiary: "#6E7088"
    pad-magenta: "#FF3D94"
    pad-orange: "#FF8A3D"
    pad-violet: "#8A4DFF"
    pad-cyan: "#22D3F5"
    hero-start: "#19C8F2"
    hero-mid: "#3D6BFF"
    hero-end: "#7A3CFF"
typography:
  wordmark: { fontFamily: SF Pro Condensed, fontSize: 56px, fontWeight: 800, lineHeight: 0.95, letterSpacing: 1.5px }
  hero: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 800, lineHeight: 1.1, letterSpacing: 0.6px }
  figure: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 800, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 800, lineHeight: 1.15, letterSpacing: 0.2px }
  nav-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  card-title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.4px }
  pad-label: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.9px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  art: 10px
  tile: 16px
  panel: 18px
  pad: 20px
  card: 22px
  pill: 9999px
spacing:
  margin: 18px
  card-padding: 18px
  card-gap: 14px
  pad-gap: 10px
  section-gap: 22px
  pill-height: 44px
  player-height: 54px
  tab-height: 84px
---

# Design System: Sodium Grid (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Sodium Grid looks like a rehearsal room at 1 a.m.: the walls are a dusky indigo-slate, and the only warm light is a sodium street lamp coming through the window. The canvas is a vertical gradient from `#363850` to `#1C1D31` — blue-leaning, never neutral grey, never pure black. Chrome sits on it almost flat: no glass, no blur, a darker `#16172A` tab bar and a slightly lifted `#2A2B46` mini-player strip.

Two things are allowed to be loud. The **hero**: an electric cyan → blue → violet gradient with **isometric pad tiles** floating in it. And **pack artwork**: saturated gradients with one geometric motif (rings, bands, retro sun, waves, halftone, pad matrix) and a condensed all-caps title.

Everything interactive is one colour: **sodium yellow** `#FFD426`. It fills capsules, marks the selected tab, the active side (A/B), programmed sequencer steps and the peak bar of a chart. Labels on yellow are always the dark ink `#1B1C2E`, never white.

**Key Characteristics:**
- Indigo-slate gradient canvas `#363850 → #1C1D31`; flat darker tab bar `#16172A`
- One accent: sodium yellow `#FFD426` capsules with dark `#1B1C2E` labels and a yellow glow shadow (`35% / r14 / y6`)
- Isometric pad tiles (45° rotate, 0.58 y-scale, extruded side) on a `#19C8F2 → #3D6BFF → #7A3CFF` hero
- Square pack art, 10pt radius, yellow crown top-left for premium, 26pt white play disc bottom-right
- Persistent mini-player strip with a 2pt sodium progress hairline on top
- 3 × 4 pad grid: dim tinted pads vs. fully lit pads with white core bloom and colour glow

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#363850 → #1C1D31`: every screen background. The pad player uses a deeper variant `#2B2D44 → #15162A`.
- **Chrome** `#16172A`: tab bar only.
- **Player** `#2A2B46`: mini-player strip.
- **Card** `#464862 → #33354C`: the one elevated stats card; 0.5pt white 9% stroke, shadow `black 25% / r18 / y10`.
- **Ghost tile** white 6% fill + white 7% stroke: stat tiles, round icon buttons (white 8%).

### Text
- **Text** `#FFFFFF`: titles, figures, row names.
- **Secondary** `#A2A4BA`: taglines, units, "See All", meta lines.
- **Tertiary** `#6E7088`: makers, durations, chevrons, unselected tabs.

### Accent discipline
- **Sodium** `#FFD426` (gradient `#FFDE4A → #FFD426 → #F5B800` on capsules): primary action, selection, peak data, crown, progress.
- **On-sodium** `#1B1C2E`: every glyph and label that sits on yellow.
- **Pad colours** — magenta `#FF3D94` (drums), orange `#FF8A3D` (hats/percussion), violet `#8A4DFF` (bass), cyan `#22D3F5` (melody/FX): only inside pads, artwork and tiny stat-tile glyphs. Never as button fills or text.

Contrast: white on canvas-bottom 15.6:1; secondary on canvas-top 4.9:1; on-sodium on sodium 11.8:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Condensed | 56pt | 800 | +1.5 | Cover product name, caps, two lines |
| Hero | SF Pro | 27pt | 800 | +0.6 | Banner headline, caps, two lines |
| Figure | SF Pro | 44pt | 800 | 0 | Big stat numerals, monospaced digits |
| Section | SF Pro | 25pt | 800 | +0.2 | "New", "Hip-Hop", "My Records" |
| Nav title | SF Pro | 17pt | 600 | 0 | Centred screen title, pack name in player |
| Row / Card title | SF Pro | 16 / 15pt | 600 | 0 | Take names, pack names |
| Pill | SF Pro | 16pt | 700 | +0.4 | Capsule labels, caps |
| Body | SF Pro | 18pt | 400 | 0 | Cover tagline |
| Pad label | SF Pro | 10.5pt | 800 | +0.9 | Pad names, caps |

Principles: weight does the hierarchy, not size — headings jump straight to 800, supporting text stays at 400–600. Caps are reserved for hero, pills, makers, eyebrows and pads. Numerals always use `.monospacedDigit()`. Pack-art titles are condensed heavy caps sized at 15.5% of the artwork edge.

## 4. Component & Surface Craft

- **Sodium pill**: full capsule, 44pt (54pt on cover), vertical yellow gradient, 0.5pt white 35% rim, glow shadow. Optional `play.fill` glyph 8pt before the label.
- **Isometric tile**: rounded square (radius 20% of edge) → rotate 45° → scale y 0.58. Seven copies of the side colour stacked at 2pt steps form the extrusion; top face has a 1pt white 28% rim and a glyph (2 × 2 pad matrix, ring + dot, or tapering bars). Blurred black 28% ellipse beneath.
- **Pack card**: 132pt square art, 10pt radius, shadow `black 28% / r10 / y6`; crown 12pt at 9pt inset; play disc 26pt at 8pt inset. Title 9pt below, maker 2pt below that.
- **Mini-player**: 54pt strip; `chevron.up` left, title + maker centred, 40pt art thumb right; 2pt progress line pinned to the top edge.
- **Pad**: 20pt radius square on a `#23243A` well. Idle = colour at 34→16% with 1pt colour 50% stroke. Lit = full colour, white radial core, 1.5pt white rim, colour glow `70% / r18`. Corner LED 6pt top-right, `repeat` glyph top-left for loop pads, label bottom-left.
- **Sequencer strip**: sunken 18pt panel; 16 cells, 4pt radius, 18pt tall; programmed = sodium, playhead = white, 24pt tall with white glow; downbeats slightly brighter.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt (26pt on cover); horizontal card gap 14pt; pad gap 10pt.
- Hero banner bleeds under the status bar, 234pt tall; text block anchored bottom-left, pill bottom-right. In the banner the isometric tiles and confetti stay in the right-hand pocket (below the status bar, right of the copy, above the pill) — nothing decorative sits behind the clock, the headline or the eyebrow; the dense, full-bleed tile scatter is for the cover only.
- The pad screen's canvas runs to the physical bottom edge: the home-indicator strip takes the gradient's end colour `#15162A`, never window black.
- Section head 20–22pt above, row 12pt below; two shelves per screen, third card intentionally cropped by the right edge to signal scroll.
- Bottom stack is fixed: mini-player (54pt) directly on tab bar (84pt incl. home indicator).

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 8pt radius, on a black 16% track 92pt tall; default fill `#8C8FB0 → #666988`; the peak day is sodium with glow and a sodium value label.
- **Delta**: sodium capsule, 26pt, `arrow.up.right` + percentage in on-sodium ink. Never red/green.
- **Artwork**: always procedural gradients + geometry; no photography. Thumbnails drop the title.
- **Pressed pad**: lit state (see §4) plus scale 0.97. **Pressed pill**: scale 0.98, glow radius halves.
- **Premium lock**: crown only — artwork is never greyed out.

## 7. Do's & Don'ts

**Do**
- Keep yellow for action, selection and the single peak value — one meaning per screen.
- Put dark ink on yellow, white on everything else.
- Let artwork and pads carry the rainbow; keep chrome indigo and flat.
- Crop the third card of each shelf at the screen edge.

**Don't**
- Don't use pure black, neutral grey or translucent blur for surfaces.
- Don't fill buttons with pad colours or gradients other than sodium.
- Don't outline cards heavily — 0.5pt white at ≤ 9% is the maximum.
- Don't light more than four pads at once; the grid should read as mostly resting.
