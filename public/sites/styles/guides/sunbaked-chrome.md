---
version: alpha
name: Sunbaked Chrome
description: "An old desktop left out in the sun: cream canvas, every panel a 1.5pt ink-outlined window with a pinstriped title bar and a hard zero-blur ledge. Live values sit in black readout wells beside ink bar meters and 1-bit pixel icons. Colour is rationed: mint for the pressed key, blush for a header band, one sunflower banner per screen."
colors:
  primary: "#1E1718"
  accent: "#FAC869"
  light:
    canvas: "#FAF0E8"
    panel: "#FFFAF6"
    key: "#F3E8E2"
    well: "#191919"
    outline: "#1E1718"
    ledge: "#B4ACA2"
    ink: "#1E1718"
    secondary: "#6D625F"
    tertiary: "#A89C96"
    well-text: "#D2CEC8"
    well-dim: "#81887D"
    mint: "#B0E3DC"
    blush: "#F2D2E1"
    sunflower: "#FAC869"
    sunflower-ink: "#442E0F"
    coral: "#CE948C"
  dark:
    canvas: "#1E1A1B"
    panel: "#2A2526"
    key: "#3A3334"
    well: "#000000"
    outline: "#F7EEE7"
    ledge: "#0E0B0C"
    ink: "#F7EEE7"
    secondary: "#B8ADA8"
    tertiary: "#7A6F6B"
    well-text: "#D2CEC8"
    well-dim: "#81887D"
    mint: "#7FBFB6"
    blush: "#5A3E4B"
    sunflower: "#E8B456"
    sunflower-ink: "#2A1C08"
    coral: "#B07A73"
typography:
  title: { fontFamily: SF Pro Expanded, fontSize: 26px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0.5px }
  figure: { fontFamily: SF Mono, fontSize: 40px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  banner: { fontFamily: SF Pro Expanded, fontSize: 28px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0.6px }
  reading: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 1.42, letterSpacing: 0px }
  quote: { fontFamily: New York, fontSize: 15px, fontWeight: 600, lineHeight: 1.3, letterSpacing: 0px }
  row: { fontFamily: SF Mono, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0px }
  label: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.4px }
  window-title: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  readout: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.4px }
  caption: { fontFamily: SF Mono, fontSize: 9.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0.4px }
  tab: { fontFamily: SF Mono, fontSize: 9.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
rounded:
  none: 0px
  cell: 1px
  key: 3px
  panel: 3px
  banner: 3px
  max: 6px
spacing:
  margin: 14px
  panel-padding: 12px
  panel-gap: 12px
  title-bar: 20px
  ledge-offset: 2px
  key-height: 30px
  row-height: 36px
  tab-height: 48px
---

# Design System: Sunbaked Chrome (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A 1-bit desktop faded to cream on a sunny windowsill. Canvas is sun-bleached `#FAF0E8`; a mono-caps menu strip sits under the status bar. Everything is **window chrome, not cards**: lighter panels, 1.5pt ink outline, radius 3, and a hard 2pt zero-blur ledge `#B4ACA2` down-right.

The signature anchor is the **titled window**: pinstriped title bar, close box left, zoom box right, centred filename caps (`NOV-2026.CAL`). Windows overlap; 1-bit pixel icons sit loose on the canvas. The live panel carries a **black readout well** with pale mono values and a segmented bar meter.

Colour is rationed: mint = pressed/active, blush = one header band, sunflower = one hero banner per screen. Long-form text switches to serif. Main mode **light**; dark ("after hours") is a mapping only.

**Key Characteristics:**
- Cream canvas `#FAF0E8`; panels `#FFFAF6`; key faces `#F3E8E2`
- Black readout wells `#191919` with `#D2CEC8` mono values
- Square keys joined into segmented rows; active key fills mint and sinks 2pt (ledge gone)
- Extended black all-caps screen titles; chunky SF Mono for every label, list and readout
- Ink data: bar meters, month x day heat grid, dithered 1-bit pictures
- One sunflower banner per screen with a pixel-art glyph at right
- Bottom tab bar is a 4-key segmented strip, not a floating capsule

## 2. Color Palette & Roles

### Ink
- **Ink** `#1E1718`: outlines, titles, text, icons, meter cells. 16.2:1 on canvas.
- **Secondary** `#6D625F`: timestamps, metadata. 5.6:1 on panel.
- **Tertiary** `#A89C96`: denominators, disabled. Never interactive labels.
- **Well text** `#D2CEC8` / **dim** `#81887D`: only inside readout wells (11.9:1 / 4.9:1 on `#191919`).

### Surfaces
- **Canvas** `#FAF0E8` desktop · **Panel** `#FFFAF6` window bodies, rows · **Key** `#F3E8E2` all buttons/tabs.
- **Well** `#191919` readouts, selected row · **Ledge** `#B4ACA2` the only shadow, never blurred.

### Accent discipline
- **Mint** `#B0E3DC`: active tab/key, selected date. Ink label on it (12.8:1).
- **Blush** `#F2D2E1`: one header band per window (weekday row, column heads, legend).
- **Sunflower** `#FAC869` + **cocoa** `#442E0F` (9.1:1): one hero banner per screen only.
- **Coral** `#CE948C`: 8pt favourite square.
- No pastel text.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Title | SF Pro Expanded | 26pt | 900 | +0.5 | Screen title, all caps (`DAYBOOK`, `THE YEAR`) |
| Banner | SF Pro Expanded | 28pt | 900 | +0.6 | Sunflower hero figure (`12 DAYS`) |
| Figure | SF Mono | 40pt | 700 | −0.5 | Readout numeral (`247`), denominator 20pt tertiary |
| Reading | New York | 17pt | 400 | 0 | Journal body, line height 1.42 |
| Quote | New York | 15pt | 600 italic | 0 | Banner excerpt (`First frost. Scraped…`) |
| Row | SF Mono | 12.5pt | 500 | 0 | List first lines, calendar dates (bold = kept) |
| Label | SF Mono | 11pt | 700 | +0.4 | Keys, column heads, menu strip, eyebrows |
| Window title | SF Mono | 10.5pt | 700 | +0.8 | Title-bar filename caps |
| Readout | SF Mono | 11pt | 600 | +0.4 | Well footers (`39 WORDS`, `RUN 12/14`) |
| Caption | SF Mono | 9.5pt | 500 | +0.4 | Icon captions, sub-lines (`8 MAR TO 30 MAR`) |
| Tab | SF Mono | 9.5pt | 700 | +0.6 | Tab key labels under 18pt glyph |

Principles: chrome is uppercase mono; only reading and quotes are mixed-case serif. Numbers right-align. Titles never wrap. **Chinese:** PingFang SC Heavy for titles and banners, PingFang SC Medium for labels and rows; mono readouts, figures, dates and filenames stay Latin and numeric.

## 4. Component & Surface Craft

- **Menu strip**: 22pt; sun glyph + 4 Label menu words, 14pt gaps; right readout (`DAY 329`); 1pt ink rule below.
- **Title row**: Title left; 30pt key right (date, year, search).
- **Window**: panel fill, 1.5pt ink outline, radius 3, ledge 2/2. Title bar 20pt: 10pt close box, 1pt/1pt pinstripes (x4) both sides, filename plate with 6pt padding, zoom box right, 1.5pt rule under.
- **Readout well**: 30pt footer or header block; Readout left, meter middle, dim value right. Stats header: caption, Figure + `/ 329`, `75% OF DAYS` over a meter.
- **Keys**: `#F3E8E2`, outline 1.5pt, radius 3, ledge 2/2, Label centred. Segmented rows share outlines: month picker, text toolbar, day pager.
- **List rows**: 36pt, 1pt ink separators; 16pt sky glyph, Label day, Row line, count right. Selected = well inversion.
- **Calendar**: blush weekday band; 30pt cells; kept dates bold; today = mint cell, 1.5pt outline.
- **Sunflower banner**: outline + ledge, 14pt padding; eyebrow, Banner or Quote, sub-line, 44pt pixel glyph right.
- **Desktop icons**: 32pt 1-bit glyphs; selected = ink caption plate.
- **Scrollbar**: 12pt outlined track, arrow keys, ink thumb.
- **Tab bar**: 4 joined keys, 48pt tall, margin 14pt, ledge under the strip; 18pt pixel glyph over Tab label; active = mint, no ledge, offset +2pt.

## 5. Layout, Spacing & Rhythm

- Screen margin 14pt; window padding 12pt; gap between windows 12pt (plus 2pt ledge clearance).
- Title row 14pt below menu strip; first window 12pt below.
- Cover windows may overlap up to 24pt; data screens stack. Two-up windows: 10pt gutter.
- Bottom: tab strip + 12pt + home indicator; scroll inset >= 84pt.
- 2pt grid; dense rows, whitespace lives in margins.

## 6. Data, Media & Interactive States

- **Bar meter**: 8x10pt cells, 2pt gap; filled ink, empty 1pt outline (wells: `#D2CEC8` / `#81887D`).
- **Heat grid**: 12 x 31 cells, 8pt, 2pt gap; kept = ink, skipped = dot, future = hollow; today = mint.
- **Distribution bars**: label left, 10-cell meter, count right.
- **1-bit pictures**: dithered ink, nearest-neighbour scaling, filename caption.
- **Pressed**: key shifts +2/+2pt, ledge gone; 80ms, no spring.
- **Selected**: mint fill (keys) or well inversion (rows).
- **Empty state**: one window, `NO PAGE YET`, one start key; no banner.
- **Disabled**: tertiary outline/label, no ledge.

## 7. Do's & Don'ts

**Do**
- Give every panel and key the full kit: 1.5pt ink outline, radius 3, 2pt zero-blur ledge.
- Put the one live number in a black readout well with a mono value and an ink bar meter.
- Show selection physically: mint fill and the key sinks into its ledge.
- Name windows like files and keep chrome uppercase mono.
- Draw icons and charts as 1-bit ink.

**Don't**
- Never soft or blurred shadows.
- Never radius above 6.
- Never glass, blur or translucency; no gradients on controls.
- Never neon saturation or hairline-only buttons.
- Never SF Rounded.
- Never place more than one sunflower banner per screen, or two pastels on one control.
- Don't use system `List`/grouped `Form` styles or floating tab capsules.
