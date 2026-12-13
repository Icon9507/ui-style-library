---
version: alpha
name: Quiet Tremor
description: "A night-watch iOS style for seismic alerts: a near-black canvas lit only by monochrome city lights, one instrument teal used as thin leader lines, ring markers and wavefronts, a neutral grotesque with condensed numerals, and hard 4pt corners everywhere — outlined square chips, hairline tables, and a single solid white slab button. It feels like a quiet room at 4 a.m. with one device awake."
colors:
  primary: "#F6F7F6"
  accent: "#45C8B8"
  dark:
    canvas: "#0A0B0B"
    surface: "#121414"
    raised: "#1A1D1D"
    hairline: "#272B2B"
    hairline-strong: "#4A4F4F"
    ink: "#F6F7F6"
    secondary: "#9A9F9E"
    tertiary: "#5F6564"
    accent: "#45C8B8"
    accent-wash: "#45C8B824"
  light:
    canvas: "#F4F5F4"
    surface: "#FFFFFF"
    raised: "#ECEEED"
    hairline: "#DADEDD"
    hairline-strong: "#A9AFAE"
    ink: "#0A0B0B"
    secondary: "#5A605F"
    tertiary: "#9AA09F"
    accent: "#17877A"
    accent-wash: "#17877A1F"
typography:
  display: { fontFamily: SF Pro, fontSize: 35px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 84px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 1.3px }
  callout-title: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 1.1px }
  callout-sub: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.4px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.9px }
rounded:
  slab: 4px
  chip: 4px
  tile: 4px
  tag: 3px
  bar: 1px
  pager: 9999px
spacing:
  margin: 24px
  card-padding: 18px
  row-padding: 12px
  section-gap: 22px
  chip-height: 30px
  button-height: 56px
  mag-tile: 46px
  marker-ring: 10px
---

# Design System: Quiet Tremor (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is canonical; the light palette is a mapping only.

## 1. Visual Theme & Atmosphere

Quiet Tremor looks like a dark room with a window. The canvas is a near-black with a trace of green-grey (`#0A0B0B`) and the only illustration is monochrome night: pin-point city lights receding to a vanishing point, a cold sill, a phone lying still on it. Nothing glows except what the product is measuring.

The signature move is **the annotated scene**. Wherever something matters, a 10pt teal ring sits on it and a 1pt teal leader line runs straight out to a two-line label — a tracked white title over a teal sub-line. The same vocabulary carries from the cover scene to the wavefront map (`You · Taipei / warned 14 s ahead`) to the peak bar of a chart: an engineering drawing laid over a photograph.

Everything else is hard-edged and quiet: 4pt corners, 1pt hairlines, no shadows or gradients on controls, one solid white slab per screen. Numerals are condensed and large; words are a neutral grotesque in white and two greys.

**Key Characteristics:**
- Near-black canvas `#0A0B0B`; the only step up is `#121414`, always bounded by a 1pt `#272B2B` hairline
- Single accent: instrument teal `#45C8B8` as line, ring, wavefront and small label — never a large fill
- Leader-line callouts: 10pt ring + 1pt straight line + tracked two-line label
- White slab primary button, 56pt, black label; the dismiss action is plain grey text above it
- Canvas-drawn monochrome scenery: point lights, blurred bokeh, dot-matrix land, dashed fault traces
- Flat tab bar: hairline on top, a 22×2pt teal tick over the selected item

## 2. Color Palette & Roles

### Ink
- **Ink** `#F6F7F6`: headlines, hero numerals, slab fill, active seismogram trace, "today" bar.
- **Secondary** `#9A9F9E`: lede copy, row metadata, section heads, "Skip" / "Not now".
- **Tertiary** `#5F6564`: axis labels, timestamps, inactive tabs, the pre-arrival part of a trace.

### Surfaces
- **Canvas** `#0A0B0B`: every background and the tab bar.
- **Surface** `#121414`: the one featured card per screen.
- **Hairline** `#272B2B` (1pt): card borders, row separators, table rules.
- **Hairline strong** `#4A4F4F` (1pt): outlines of chips, icon buttons and neutral magnitude tiles.

### Accent discipline
- **Teal** `#45C8B8`: leader lines, rings, wavefronts, P/S markers, the live dot, the one highlighted datum per chart, callout sub-lines.
- **Teal wash** (14%): only behind a 24pt status tag such as `Warned 14 s ahead`.
- Severity is weight, not hue: M < 4 outlined grey tile; M 4–4.9 teal outline and numerals; M ≥ 5 solid white tile with black numerals. No red, orange or yellow anywhere.

Contrast: Ink on Canvas 18.6:1; Secondary 7.2:1; Teal 9.6:1. Tertiary (3.3:1) is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 35pt | 600 | −0.4 | Screen titles, cover headline (2 lines max) |
| Figure | SF Pro Condensed | 76–88pt | 600 | −1.5 | Magnitude, headline counts |
| Figure small | SF Pro Condensed | 30pt | 600 | 0 | Table values; unit in SF Pro 13 secondary |
| Row title | SF Pro | 17–20pt | 600 | 0 | Place names |
| Body / Meta | SF Pro | 15 / 13pt | 400 | 0 | Sub-lines, depth, coordinates |
| Eyebrow | SF Pro | 12pt | 600 | +1.3 | Section heads, status lines, chips |
| Callout title / sub | SF Pro | 12.5 / 11.5pt | 600 / 400 | +1.1 / +0.4 | Leader labels: white over teal |
| Tab | SF Pro | 10.5pt | 600 | +0.9 | Tab labels |

Principles: sentence case with wide tracking stands in for all-caps (only codes like `EN`, `30D`, `M 4+` are uppercase). Numbers use `.monospacedDigit()` outside hero figures. Weight jumps from 400 straight to 600.

## 4. Component & Surface Craft

- **Slab button**: full width, 56pt, 4pt radius, Ink fill, Canvas label 17/600. One per screen, 10pt above the home indicator; its dismiss partner is a centred 15pt Secondary text link.
- **Square chip**: 30pt tall, 11pt side padding, 1pt strong hairline, tracked 12/600 label. Active = Ink fill, Canvas label.
- **Magnitude tile**: 46pt square, condensed numeral at 44% of the tile, three states as in §2.
- **Featured card**: Surface, hairline, 18pt padding — eyebrow + teal-wash tag, hero numeral baseline-aligned with a two-line place block, 64pt seismogram, monospaced time span.
- **Event row**: tile · title + meta · time over distance; 12pt vertical padding; full-width hairlines.
- **Leader callout**: ring (1.2pt stroke) → 1pt line, vertical or horizontal only → label. Centred under the line on scenes; on maps the label sits just past the line end, aligned toward it (leading on the right, trailing on the left). Callouts never sit under nav chrome or over the text stack.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; section gap 22pt; eyebrow to content 10–12pt; rows ~70pt.
- Scenery (cover scene, detail map) is full-bleed under the status bar and dissolves into Canvas through a 90pt scrim.
- Cover: scene fills the top ~476pt, so its callout label clears the eyebrow; eyebrow, headline, lede, pager, text link and slab stack up from the bottom.
- At most one Surface card per screen; everything else sits on Canvas between hairlines.

## 6. Data, Media & Interactive States

- **Seismogram**: 1pt polyline on a hairline baseline; Tertiary before the P arrival, Ink 92% after. P and S are dashed teal verticals (2/3) topped with a 10pt teal letter.
- **Daily bars**: 30 bars, 3pt gap, Ink 26%; today solid Ink; the peak teal with a ring and a label (`Nov 23 · 21 events`). Dotted hairline gridlines.
- **Magnitude bands**: 8pt bars on a 1pt track, Ink 82%; exactly one band may be teal.
- **Wave map**: dark sea, lighter land with a 9pt dot matrix and white sensor lights; dashed fault curve; five teal wavefronts fading outward; epicentre a solid 8pt Ink dot, the user a teal ring.
- **States**: live = 5pt teal dot in a 13pt ring; pressed slab drops to 88% opacity; disabled = Tertiary label on a hairline outline.

## 7. Do's & Don'ts

**Do**
- Anchor every important element with a ring, a straight leader line and a two-line label.
- Let numerals be the loudest thing on screen; keep words small, tracked and grey.
- Encode severity by fill weight: outline → teal outline → solid white.

**Don't**
- Don't use red, orange or yellow for alerts — urgency comes from the slab and the countdown.
- Don't round cards, chips or buttons into pills; the pager capsule is the only round shape.
- Don't add shadows or glass blur to chrome; only objects inside a scene cast shadows.
- Don't run leader lines diagonally, let callouts cross, or use grouped `List` styling.
