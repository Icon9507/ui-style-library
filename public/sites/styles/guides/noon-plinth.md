---
version: alpha
name: Noon Plinth
description: "A single-object iOS style: a full-bleed gradient the colour of the hour, one matte white obelisk on a plinth throwing one long soft shadow, and white edge tabs as the only words. Detail lives in smoked charcoal sheets where amber returns only as glyphs; one dock capsule, no second hue."
colors:
  primary: "#1C1C1E"
  accent: "#FFCF1E"
  light:
    flood-noon-top: "#FFCB2A"
    flood-noon-bottom: "#FEB737"
    flood-dusk-top: "#9EB4CB"
    flood-dusk-bottom: "#6F86A3"
    flood-night: "#1B2433"
    canvas: "#FCF8EF"
    plinth: "#F4F4F2"
    plinth-shade: "#D9D7D0"
    shadow-noon: "#98721F"
    tab: "#FFFFFF"
    ink: "#1C1C1E"
    dock-noon: "#734301"
    dock-key-noon: "#8A5510"
    secondary: "#6E6E73"
  dark:
    sheet: "#1C1C1E"
    panel: "#2C2C2E"
    dock: "#3A3B40"
    dock-key: "#4A4B50"
    ink: "#FFFFFF"
    secondary: "#A1A1A6"
    tertiary: "#6E6E73"
    separator: "#3A3A3C"
    gridline: "#38383B"
    bar-muted: "#5A5A5E"
    amber-glyph: "#FFCF1E"
typography:
  sheet-title: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 500, lineHeight: 28px, letterSpacing: -0.3px }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 400, lineHeight: 18px, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 500, lineHeight: 24px, letterSpacing: -0.2px }
  value: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 500, lineHeight: 28px, letterSpacing: -0.2px }
  row-label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 400, lineHeight: 17px, letterSpacing: 0px }
  tab-label: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 20px, letterSpacing: -0.1px }
  row-meta: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 400, lineHeight: 20px, letterSpacing: 0px }
  note: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 400, lineHeight: 21px, letterSpacing: 0px }
  dock-title: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 18px, letterSpacing: 0px }
  dock-caps: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 500, lineHeight: 14px, letterSpacing: 1.2px }
  axis: { fontFamily: SF Pro Rounded, fontSize: 10px, fontWeight: 400, lineHeight: 12px, letterSpacing: 0px }
rounded:
  glyph: 4px
  bar: 3px
  panel: 24px
  sheet: 32px
  grabber: 9999px
  edge-tab: 9999px
  dock: 9999px
  key: 9999px
spacing:
  margin: 14px
  panel-padding: 16px
  panel-gap: 10px
  row-height: 53px
  edge-tab-height: 36px
  plinth: 120px
  dock-height: 54px
  key: 40px
---

# Design System: Noon Plinth (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Noon Plinth is one white monument on a floor the colour of the hour. The lead screen is a single vertical gradient that follows the clock: noon amber `#FFCB2A -> #FEB737`, dusk slate `#9EB4CB -> #6F86A3`, night `#1B2433`. At its centre a matte white obelisk on a low square plinth (`#F4F4F2`, ~120pt) throws **one long diffuse shadow** (`#98721F` at noon). A hairline orbit carries one white knob (now) and a few hour dots. The shadow's angle and length *are* the reading.

The only words on the flood are **edge tabs**: white capsules clipped by the screen edge like pinned labels. Detail lives in **smoked sheets** (charcoal, grey panels) where amber returns only as glyphs. A dock capsule, a darker cut of the ground, closes every screen. Primary mode: light flood; smoked sheet is the paired dark mode (not single-mode).

**Key Characteristics:**
- Full-bleed hour gradient; no neutral canvas, no cards on the flood
- One object: matte white obelisk on a 120pt plinth, one soft long shadow
- Hairline orbit (1pt white @70%), one 18pt knob, 4-6 dots of 5pt
- 2-3 white edge tabs, 36pt, clipped by the edge, ink Medium 15
- Sheets `#1C1C1E`, panels `#2C2C2E` r24, no borders or shadows
- Amber `#FFCF1E` on sheets only at glyph scale
- One rounded grotesk; tabular figures everywhere
- Full-width 54pt dock capsule, 40pt round key at each end; no tab bar

## 2. Color Palette & Roles

### Ink
- **Ink** `#1C1C1E`: edge-tab text, white-key glyph, cream-canvas text (17.0:1 on white).
- **White** on sheets: titles, values, bars, dock title (13.9:1 on `#2C2C2E`).
- **Secondary** `#A1A1A6`: eyebrows, labels, ranges, dock caps (5.4:1).
- **Tertiary** `#6E6E73`: axis labels, sub-captions; metadata only (2.7:1).

### Surfaces
- **Flood** - hour gradient, full bleed under status bar and dock.
- **Canvas** `#FCF8EF` - warm cream, light resting pages only.
- **Sheet** `#1C1C1E` - details and dusk bottom sheet (r32, 36x4pt grabber).
- **Panel** `#2C2C2E` - every grouped block; r24; no stroke. Separator `#3A3A3C` 0.5pt.
- **Dock**: noon umber `#734301` (key `#8A5510`); dusk/sheet graphite `#3A3B40` (keys `#4A4B50`).

### Accent discipline
- The hour's colour is the only colour: the gradient on the flood, **amber `#FFCF1E`** at glyph scale on sheets.
- Amber only on ring glyphs, corner icons, the selected bar + label, legend dot, bell tick.
- Muted state is grey `#5A5A5E`. No red, green or blue on sheets.

## 3. Typography & Hierarchy

Family: SF Pro Rounded. Chinese: PingFang SC, **Medium for values, Regular for labels**; same sizes, CJK tracking 0, no tracked caps for Chinese (11pt Regular).

| Role | Size | Wt | Line | Track | Use |
|---|---|---|---|---|---|
| Sheet Title | 22pt | 500 | 28 | -0.3 | Sheet headline |
| Eyebrow | 13pt | 400 | 18 | 0 | Date range, secondary |
| Section | 18pt | 500 | 24 | -0.2 | Sheet header |
| Value | 22pt | 500 | 28 | -0.2 | Every number, tabular |
| Row Label | 13pt | 400 | 17 | 0 | Over a value, secondary |
| Edge Tab | 15pt | 500 | 20 | -0.1 | Flood words, ink |
| Row Meta | 15pt | 400 | 20 | 0 | Right-aligned meta |
| Note | 15pt | 400 | 21 | 0 | Note text, white |
| Dock Title | 15pt | 500 | 18 | 0 | Dock line 1 |
| Dock Caps | 11pt | 500 | 14 | +1.2 | Dock line 2, caps |
| Axis | 10pt | 400 | 12 | 0 | Chart axes, tertiary |

Principles: Regular 13 label over Medium 22 value, 2pt gap; units inline ("20 min"); `.monospacedDigit()` on every figure; dock caps is the only all-caps text.

## 4. Component & Surface Craft

- **Plinth object**: obelisk ~1:3.2 on a square base 120pt wide, 14pt tall; shade face `#D9D7D0`; centred at ~52% height. Shadow: r24-blurred, 1.2-2x object height, 55% opacity, angle = time.
- **Orbit**: 320x180pt ellipse on the base, 1pt white @70%; elapsed arc 1.5pt white. Knob 18pt white, shadow `black 12% / r6 / y2`; hour dots 5pt.
- **Edge tab**: white capsule 36pt, 16pt padding on the visible side, runs >=20pt past the edge; shadow `black 8% / r12 / y4`.
- **Bottom sheet (dusk)**: rises from ~40% height; Section header left, meta right.
- **Sit row**: 53pt, 16pt h-padding: 22pt amber ring glyph (2pt stroke, 6pt dot) / 12pt / label/value stack / range right in Row Meta secondary.
- **Stat tile**: half-width 2-up, 76pt tall, 16pt padding; label/value left, 16pt amber glyph top-right.
- **Key-value panel**: 48pt rows; 18pt amber glyph, label/value, meta right. **Note panel**: label + text.
- **Dock**: width - 2x14pt, 54pt capsule; 40pt round keys inset 7pt. Noon: left key darker umber + white glyph, right key white + ink glyph (primary action). Sheets: both keys `#4A4B50`, 17pt white glyph. Centre: title over caps.
- **Nav chrome**: none; title block left-aligned at 20pt.

## 5. Layout, Spacing & Rhythm

- Margin 14pt; panel text starts 30pt from the edge.
- Eyebrow at status bar + 28pt, title 4pt below, first panel 16pt below.
- Panel padding 16pt; panel gap 10pt; chart -> legend 24pt.
- Dock 10pt above the home indicator; scroll bottom inset >=84pt.
- Flood: only object, orbit, edge tabs, dock; keep >=40% empty.
- 2pt grid; values never wrap; one chart per screen.

## 6. Data, Media & Interactive States

- **Floating range bars**: 12pt capsules, y = clock start->end per day; white = full, `#5A5A5E` = short, amber = selected. Three 0.5pt solid gridlines `#38383B`, tertiary time labels; day numbers in Axis, selected amber.
- **Legend**: 6pt dot + Row Label, Value below; 2 columns.
- **Dial**: 280pt faint `#3A3A3C` ring; upper arc 2pt white, 4pt end nodes, 3pt interval dots; bell tick 3x14pt amber. Grey wedge hands meet a 24pt plinth icon. Legend: 3x12pt amber/white bars.
- **Ring glyph**: full = amber circle + dot; partial = proportional amber arc, no track.
- **Selected**: amber on one datum only; never a tinted row.
- **Pressed**: scale 0.97, brighten 4%.
- **Empty**: object without shadow, one edge tab; sheets show one panel with a secondary line.
- **Live**: knob travels the orbit, shadow rotates; no badges.

## 7. Do's & Don'ts

**Do**
- Let the gradient be the screen; its hue follows the hour, not the content.
- Keep one object on the flood; its shadow carries the data.
- Put every flood word in a white edge tab clipped by the screen edge.
- Stack Regular 13 labels over Medium 22 tabular values on sheets.
- Make the dock a darker cut of the current ground.

**Don't**
- Never place cards or panels on the flood.
- Never add a second object or a picture behind the plinth.
- Never use a hue that is not the hour's - amber on sheets is glyph-scale only.
- Never add a tab bar; the dock is the only persistent chrome.
- Don't give sheet panels borders, shadows or non-24pt radii.
- Don't use all caps outside the dock caps line.
- Don't use red/green; grey is the only "short" state.
