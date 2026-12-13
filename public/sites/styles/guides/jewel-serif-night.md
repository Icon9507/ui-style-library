---
version: alpha
name: Jewel Serif Night
description: "A gallery wall after closing time: pure black hung with big soft jewel tiles — teal, plum, navy, violet — titled in high-contrast serif. Headlines pair an italic white lead-in with one upright coloured payload word; flat organic blobs overlap tile corners as state marks and, in grids, become the chart."
colors:
  primary: "#FFFFFF"
  accent: "#F8D858"
  dark:
    canvas: "#000000"
    surround: "#181818"
    panel: "#1F1F1F"
    panel-raised: "#2C2C2C"
    ink: "#FFFFFF"
    secondary: "#B9B6AF"
    tertiary: "#77746E"
    divider: "rgba(255,255,255,0.14)"
    track: "rgba(255,255,255,0.28)"
    jewel-teal: "#0F4A47"
    jewel-violet: "#6B4FA3"
    jewel-plum: "#7A3858"
    jewel-navy: "#0B294A"
    signal-red: "#F8584A"
    signal-orange: "#F88A5E"
    signal-yellow: "#F8D858"
    signal-green: "#3DDC84"
    signal-blue: "#5B8DEF"
    on-ink: "#000000"
  light:
    canvas: "#FAF7F2"
    surround: "#F1EDE6"
    panel: "#FFFFFF"
    panel-raised: "#F4F0E9"
    ink: "#181818"
    secondary: "#5E5B55"
    tertiary: "#9B978F"
    divider: "rgba(24,24,24,0.10)"
    track: "rgba(24,24,24,0.16)"
    signal-red: "#E8473A"
    signal-orange: "#E8784C"
    signal-yellow: "#E0B830"
    signal-green: "#22B868"
    signal-blue: "#4A7BE0"
    on-ink: "#FFFFFF"
typography:
  display: { fontFamily: New York, fontSize: 34px, fontWeight: 600, lineHeight: 40px, letterSpacing: -0.6px }
  display-italic: { fontFamily: New York Italic, fontSize: 34px, fontWeight: 600, lineHeight: 40px, letterSpacing: -0.6px }
  hero-title: { fontFamily: New York, fontSize: 28px, fontWeight: 500, lineHeight: 32px, letterSpacing: -0.3px }
  quote-lg: { fontFamily: New York, fontSize: 22px, fontWeight: 400, lineHeight: 29px, letterSpacing: -0.1px }
  tile-name: { fontFamily: New York, fontSize: 21px, fontWeight: 500, lineHeight: 25px, letterSpacing: -0.2px }
  quote-sm: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 21px, letterSpacing: 0px }
  serif-body: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 25px, letterSpacing: 0px }
  source: { fontFamily: New York Italic, fontSize: 14px, fontWeight: 400, lineHeight: 18px, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 16px, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 13px, letterSpacing: 1.4px }
  button: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 20px, letterSpacing: -0.1px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0px }
rounded:
  progress: 2px
  field: 24px
  panel: 26px
  tile: 30px
  blob: 9999px
  tab-capsule: 9999px
  pill: 9999px
spacing:
  margin: 20px
  tile-padding: 20px
  tile-gap: 12px
  section-gap: 28px
  blob-overhang: 14px
  icon-button: 40px
  pill-height: 48px
  tab-height: 56px
---

# Design System: Jewel Serif Night (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A gallery wall after closing time: true black `#000000` edge to edge, hung with a few large soft tiles in jewel tones — teal, plum, navy, violet — like lit paintings in a dark room. Neutral `#1F1F1F` panels carry everything that is not content.

Every headline is a two-voice serif sentence: an **italic white lead-in** followed by an **upright payload word** in one signal bright. Quotes and tile names are serif; meta, eyebrows and numerals drop to small grotesk.

The anchor is **the blob**: one flat organic solid (clover, leaf, circle, flower, soft square) overlapping a tile's top-right corner, colour = theme. On stats screens blobs stack into a dot-matrix chart. Hero art is flat vector in the same palette, a bright ribbon breaking the frame. Mode: **dark-led**; light (`#FAF7F2`) is secondary and keeps jewels unchanged.

**Key Characteristics:**
- Black canvas; `#1F1F1F` panels; jewel tiles teal/plum/navy/violet
- Serif titles: italic white lead-in + upright coloured payload
- One flat blob per tile, overhanging top-right by 14pt
- Brights only for marks, never behind body text
- Uppercase eyebrows 11pt +1.4 atop tiles and screens
- Radii: tiles 30, panels 26, buttons capsules
- Floating dark 4-item tab capsule, lighter selected capsule
- Flat: no strokes, shadows or blur on content

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: lead-ins, quotes, tile names, pill fill (black label).
- **Secondary** `#B9B6AF`: authors, italic quote previews, unselected labels.
- **Tertiary** `#77746E`: context eyebrows, inactive filters, future months, counters.
- **Divider** white 14%; **track** white 28%.

### Surfaces
- **Canvas** `#000000`; **Surround** `#181818` (tab capsule); **Panel** `#1F1F1F` (non-content cards); **Raised** `#2C2C2C` (selected/pressed).
- **Jewel deeps** (same hex in both modes) for content tiles only; white text ≥ 9:1 navy/teal, ≥ 6:1 violet.

### Accent discipline
- **Signal brights** (flat): red `#F8584A`, orange `#F88A5E`, yellow `#F8D858`, green `#3DDC84`, blue `#5B8DEF`.
- Fixed theme map: yellow clover, green leaf, red circle, blue flower, orange soft square.
- One payload colour per headline, one blob per tile; jewels and brights never mix inside one element.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 34pt | 600 | −0.6 | Headline, 2 lines |
| Hero Title | New York | 28pt | 500 | −0.3 | Hero tile title |
| Quote L | New York | 22pt | 400 | −0.1 | Full-width quote |
| Tile Name | New York | 21pt | 500 | −0.2 | Treemap labels, fields |
| Quote S | New York | 17pt | 400 | 0 | Half-width quote |
| Serif Body | New York | 17pt | 400 | 0 | Editor, insight copy |
| Source | New York Italic | 14pt | 400 | 0 | Work title |
| Meta | SF Pro | 12.5pt | 400 | 0 | Captions, counts |
| Eyebrow | SF Pro | 11pt | 500 | +1.4 | UPPERCASE labels |
| Button | SF Pro | 16pt | 600 | −0.1 | Pill labels |
| Tab | SF Pro | 10.5pt | 500 | 0 | Tab labels |

Serif for what a reader quotes; grotesk for counts. Numerals tabular grotesk (`212` 21pt + `of 348` 12.5pt tertiary).

**Chinese:** no bundled Songti assumed — PingFang SC Semibold titles, payload word coloured **and one size larger** (34 → 36pt); PingFang SC Light lead-ins echo the italic; eyebrow tracking +0.5.

## 4. Component & Surface Craft

- **Top chrome**: no nav bar; eyebrow label left (white), context eyebrow right (tertiary); display 22pt below.
- **Hero tile**: 362pt, teal, 30pt radius, illustration top ~55%; darker floor `#0B3B38` holds eyebrow → title (8pt) → author (4pt) → progress (18pt) → meta (10pt). Red ribbon 28×88pt, 8° tilt, breaks the top-right edge by 16pt.
- **Progress**: 3pt white on track.
- **Action panel**: 26pt radius, 20pt padding; serif body + meta left; white pill right 88×40pt.
- **Filter tabs**: eyebrows, 22pt gap, selected white.
- **Quote tile**: eyebrow → 14pt → curly-quoted serif → 16pt → Source + meta. Full width = Quote L; 2-up (175pt) = Quote S. Blob 44–52pt on the top-right corner, overhang 14pt.
- **Treemap tiles**: 2-column mosaic, 12pt gaps; count eyebrow top-left, Tile Name bottom-left.
- **Insight panel**: eyebrow → serif body, lead-in clause italic.
- **Note editor**: panel, min 210pt; italic secondary quote, Serif Body, tertiary footer + counter.
- **Field tiles**: 2-up, 24pt radius, 72pt; eyebrow + value. **Close**: 40pt panel circle, 18pt ×.
- **Primary pill**: full width, 48pt, white, black label; one per screen.
- **Tab capsule**: floating, 20pt margins, 56pt, `#181818` 92% over material; 4 items, 22pt glyphs; selected = `#2C2C2C` inner capsule inset 4pt.

## 5. Layout, Spacing & Rhythm

- Margin 20pt (content 362pt); tile padding 20, gap 12, section gap 28.
- Display → 20pt → first tile (or filters → 18pt). Keep 14pt clear above blob-carrying tiles.
- Bottom inset ≥ 104pt on tab screens; sheet pill sits 34pt above safe area.
- 4pt grid; one hero tile max; black gaps are composition, never dividers.

## 6. Data, Media & Interactive States

- **Blob dot-matrix**: 12 month columns, 16pt marks, 4pt gap, stacked bottom-up; shape + colour = format (yellow circle, blue clover, green leaf). Tertiary initials beneath, future 50%.
- **Legend**: 8pt mark + meta + count. **Treemap**: area ∝ count, jewel by category. **Progress**: linear only, no rings.
- **Theme picker**: 5 blobs 32pt; selected 44pt + white grotesk 600 label; others serif secondary, no check.
- **Empty**: one panel, italic lead-in sentence, one 32pt tertiary blob.
- **Pressed**: tiles scale 0.98 (spring 0.25s); panels `#2C2C2C`; pill 88% opacity.
- **Selected**: `#2C2C2C` capsule or white text, never a tint.

## 7. Do's & Don'ts

**Do**
- Headline = italic white lead-in + one upright coloured payload word.
- One flat corner blob per tile; shape + colour = theme.
- Jewels for large tiles, brights for small marks; black between.
- Numerals in small tabular grotesk.
- One white pill per screen.

**Don't**
- Never use sans titles; titles are serif.
- Never neon glows, shadows, strokes or blur.
- Never gradients inside blobs; never purple-to-blue washes.
- Never place signal brights behind body text.
- Never grey grouped tables (`List`/`Form` inset).
- Never rounded-rect icon tiles on every row.
- Never mix jewels and brights in one element.
