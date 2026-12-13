---
version: alpha
name: Sable Salon
description: "A silent near-black salon wall on which square-cut pictures hang 3pt apart, so the wall itself is the layout. Chrome owns no colour: black, bone and two greys, one tight medium neo-grotesk, one bone key capsule per screen. Every hue belongs to a picture; even the budget bar is cut from the samples it counts."
colors:
  primary: "#F4F2EF"
  accent: "#F4F2EF"
  light:
    canvas: "#F7F5F4"
    surface: "#FFFFFF"
    capsule: "#EFECE9"
    hairline: "#E7E3DF"
    ink: "#111111"
    secondary: "#8A8785"
    tertiary: "#A6A3A4"
    key-fill: "#111111"
    key-ink: "#F7F5F4"
  dark:
    canvas: "#0A0A0A"
    surface: "#161616"
    capsule: "#1C1C1C"
    hairline: "#242424"
    ink: "#F4F2EF"
    secondary: "#8E8B87"
    tertiary: "#5A5855"
    key-fill: "#F4F2EF"
    key-ink: "#0A0A0A"
typography:
  display: { fontFamily: SF Pro, fontSize: 41px, fontWeight: 500, lineHeight: 46px, letterSpacing: -1.7px }
  figure: { fontFamily: SF Pro, fontSize: 72px, fontWeight: 300, lineHeight: 76px, letterSpacing: -3px }
  screen-title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 500, lineHeight: 40px, letterSpacing: -1.3px }
  item-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 500, lineHeight: 34px, letterSpacing: -1px }
  key: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 20px, letterSpacing: -0.2px }
  name: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 18px, letterSpacing: -0.1px }
  value: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 18px, letterSpacing: -0.1px }
  label: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 17px, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 16px, letterSpacing: 0px }
  handle: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 400, lineHeight: 14px, letterSpacing: 0px }
  count: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0px }
rounded:
  picture: 0px
  thumb: 0px
  cover: 12px
  chip: 9999px
  search: 9999px
  key: 9999px
  tab-capsule: 9999px
spacing:
  hair-gap: 3px
  margin: 14px
  section-gap: 24px
  row-height: 58px
  chip-height: 30px
  key-height: 48px
  search-height: 58px
  tab-height: 52px
---

# Design System: Sable Salon (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A silent black gallery wall. The ground `#0A0A0A` runs edge to edge, under the status bar and behind the tab capsule. Samples and photographs hang square-cut — no radius, keyline or caption — in a two-column masonry whose only separator is 3pt of the same black. The wall *is* the grid.

The chrome owns no colour: black, bone `#F4F2EF`, two greys. Colour comes only from pictures, and data borrows it: the budget bar is cut from strips of the samples it counts; the one chromatic glyph, an 8-dot ring in the search capsule, takes its hues from the library. On the opening screen the masonry wraps a sphere — **the picture ball** — above the search capsule.

Mode: **dark-led**. Light mode is a faithful inversion (warm white wall, black key); all references are drawn dark.

**Key Characteristics:**
- Wall `#0A0A0A` only; no gradients, no card fills behind rows
- Pictures r0, 3pt gaps, masonry running to 3pt from the screen edge
- Achromatic chrome: ink `#F4F2EF`, grey `#8E8B87`, dim `#5A5855`, hairline `#242424`
- One neo-grotesk at 500, tight tracking; one Light 72pt figure per screen max
- One bone key capsule (48pt) per screen; secondary tools are hairline circles
- Floating 52pt tab capsule `#1C1C1C` — the only shadow in the system
- Collection covers are the only softened pictures: r12, 152pt wide, one sideways row
- Data marks are made of pictures, never of colour

## 2. Color Palette & Roles

### Ink (dark / light)
- **Ink** `#F4F2EF` / `#111111`: titles, names, values, figure, selected glyph.
- **Secondary** `#8E8B87` / `#8A8785`: meta, key-value labels, percentages, placeholder.
- **Tertiary** `#5A5855` / `#A6A3A4`: @handles, counts, idle tab glyphs.
- **Hairline** `#242424` / `#E7E3DF` (0.5pt): separators, tab track, circle and chip outlines.

### Surfaces
- **Canvas** `#0A0A0A` / `#F7F5F4` — the wall, the only background.
- **Surface** `#161616` — search capsule, pressed row, image placeholder.
- **Capsule** `#1C1C1C` — tab capsule, empty bar track, count pill.
- **Scrim** `#0A0A0A` 55% + blur — 36pt circles over a hero picture.

### Accent discipline
- No accent colour: `primary` and `accent` both resolve to bone; the bone key is the accent.
- Only hues in chrome: the search ring and picture-strip data, both sampled from imagery.

Contrast: Ink/Canvas 18:1; Secondary/Canvas 5.9:1; Tertiary 2.8:1 — metadata only, never interactive.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 41pt | 500 | −1.7 | Opening line, centred, 2 lines |
| Figure | 72pt | 300 | −3.0 | One hero number per screen |
| Screen Title | 34pt | 500 | −1.3 | Left-aligned page title |
| Item Title | 28pt | 500 | −1.0 | Detail title |
| Key | 15pt | 500 | −0.2 | Key label, tab label |
| Name | 14pt | 500 | −0.1 | Row titles, makers, collections |
| Value | 14pt | 400 | −0.1 | Right values, key-value pairs |
| Label | 13pt | 500 | 0 | Cover names, chips, "Spent so far" |
| Meta | 12pt | 400 | 0 | Row meta, captions, figure suffix |
| Handle | 11pt | 400 | 0 | @handles, percentages |
| Count | 10pt | 500 | 0 | Count pill beside a tab |

One family (SF Pro stands in for the neo-grotesk). 500 for what is named, 400 for what is described, 300 only for the figure. **No bold, no uppercase, no italics**. Tabular numerals in rows. Chinese: PingFang SC Medium for titles, Regular for meta; tracking 0 and +2pt line height for CJK.

## 4. Component & Surface Craft

- **Wall picture**: r0, no border, shadow, badge or text. Columns `(402 − 9)/2 ≈ 196pt`, aspect 0.75–1.3, 3pt gutters and edges.
- **Picture ball**: 340pt sphere of masonry tiles with 3pt seams, rim shaded into the wall; below a centred Display and a Meta secondary count line.
- **Search capsule**: 58pt, inset 32pt, `#161616`, no border; 18pt glyph in secondary, placeholder 15/400 secondary; 24pt dot ring trailing.
- **Chips**: 30pt hairline capsule, no fill, Label 12 secondary, 12pt padding, 8pt gap.
- **Cover row**: 152×132pt at r12, 8pt gap; 24pt round avatar + Label ink name, Handle tertiary beneath.
- **Header**: no nav bar; Screen Title at 14pt margin; trailing 34pt hairline circle (filter, more); meta 6pt below.
- **Underline tabs**: two halves on a 0.5pt hairline; selected Ink with 1.5pt Ink underline; idle Secondary; 16pt count pill 6pt after label.
- **List row**: 58pt, no fill; 40pt r0 thumbnail; 12pt gap; Name over Handle secondary; trailing Value over percentage; hairline from text edge.
- **Key-value row**: 33pt, secondary label left, ink value right, hairline beneath.
- **Bone key**: 48pt capsule `#F4F2EF`, Key label `#0A0A0A`, flex width; then two 40pt hairline circles at 8pt gaps.
- **Hero (detail)**: full-bleed r0, ~370pt, under the status bar; back/share in 36pt scrim circles at 14pt inset.
- **Tab capsule**: centred, 52×150pt, `#1C1C1C`, shadow `black 60% / r24 / y10`; home, search, 22pt avatar. Selected Ink (avatar gets 1.5pt ring), idle Tertiary.

## 5. Layout, Spacing & Rhythm

- Text margin 14pt; pictures ignore it and run to 3pt from the edge.
- 3pt between every picture, strip, segment and the 4-up "Sits well with" row.
- Title 12pt below status bar; meta 6pt; 24pt to next section.
- Figure block: Label, 4pt, Figure, 14pt, 14pt bar, 8pt, caption row.
- Detail: hero, 22pt, Item Title, 10pt, maker row, 14pt, key row, 16pt, key-values.
- Bottom inset ≥ 96pt; capsule floats 24pt above the home indicator.
- Empty wall is a feature; never fill it with chrome.

## 6. Data, Media & Interactive States

- **Picture-strip bar**: 14pt, r0; one strip per item, width ∝ cost, filled with its image, 3pt gaps; remainder `#1C1C1C`; captions `77% of budget` / `left` in Handle secondary.
- **Figure**: Light 72 ink, suffix Meta secondary; no red/green deltas — words in secondary.
- **Counts**: 16pt `#1C1C1C` pill, Count tertiary; never coloured badges.
- **Loading**: search ring rotates slowly; pictures show `#161616` blocks at final aspect, 200ms fade. No shimmer.
- **Selected**: Ink + underline (tabs), Ink glyph (capsule). Never a tint.
- **Pressed**: pictures 80% opacity; key/circles scale 0.97, 120ms; rows `#161616` while held.
- **Empty**: centred Name ink + Meta secondary on bare wall, one hairline chip; no illustration.

## 7. Do's & Don'ts

**Do**
- Let pictures carry every hue; chrome stays black, bone and two greys.
- Hang pictures square-cut, 3pt apart and 3pt from the edge.
- Use one bone key per screen, flanked by hairline circles.
- Build data marks from the pictures themselves.
- Keep the tab capsule the only shadowed object.

**Don't**
- Never use tinted chrome or an accent colour.
- Never round or frame wall pictures (only covers get r12).
- Never put captions, hearts or counters on a picture.
- Never put card backgrounds behind rows, or gradients on the ground.
- Never use bold or uppercase type.
- Never place two filled capsules on one screen.
- Never let gaps in the wall exceed 3pt.
