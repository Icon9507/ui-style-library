---
version: alpha
name: Cocoa Orbit
description: "A hushed, light-led iOS style: dusty rose-taupe canvas edge to edge, one soft round-ended serif sentence centred on a bare field, and hairline gold-taupe orbit art — circles, dotted rings, sparkles, crescents, tiny planets — framing the screen edges like a celestial chart. The detail screen inverts to deep cocoa. No hue beyond the taupe range; cocoa ink, pale linen sheets and pill chips do all the work."
colors:
  primary: "#443635"
  accent: "#B79E8C"
  light:
    canvas: "#D8C4BB"
    sheet: "#EBDED6"
    well: "#F4EDEB"
    tab-capsule: "#F1E2DB"
    tab-selected: "#E6CCC2"
    hairline: "#DCCDC5"
    orbit: "#B79E8C"
    ink: "#443635"
    secondary: "#7B6766"
    tertiary: "#A89791"
    check: "#514844"
    check-ring: "#7B6766"
    chip-active: "#443635"
    chip-active-ink: "#F4EDEB"
    tile-dusk-top: "#EFD3CA"
    tile-dusk-bottom: "#AEA7A0"
  dark:
    canvas: "#2E2423"
    sheet: "#443635"
    panel: "#7B6766"
    well: "#3A2E2D"
    tab-capsule: "#4E403F"
    tab-selected: "#615150"
    hairline: "#56474A"
    orbit: "#9C8574"
    ink: "#F4EDEB"
    secondary: "#D4CDCC"
    tertiary: "#A89791"
    check: "#F4EDEB"
    check-ring: "#A89791"
    chip-active: "#F4EDEB"
    chip-active-ink: "#443635"
    tile-dusk-top: "#6E5450"
    tile-dusk-bottom: "#4A3F3C"
typography:
  sentence: { fontFamily: New York, fontSize: 34px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.3px }
  sentence-detail: { fontFamily: New York, fontSize: 30px, fontWeight: 400, lineHeight: 1.22, letterSpacing: -0.2px }
  lock-time: { fontFamily: SF Pro, fontSize: 72px, fontWeight: 100, lineHeight: 1.0, letterSpacing: -1.5px }
  figure: { fontFamily: New York, fontSize: 48px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -1.0px }
  title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 500, lineHeight: 1.2, letterSpacing: -0.2px }
  row-question: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  tile-title: { fontFamily: New York, fontSize: 18px, fontWeight: 400, lineHeight: 1.15, letterSpacing: 0px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0px }
  chip: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.25, letterSpacing: 0px }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  check: 9999px
  tile: 16px
  sheet: 18px
  chip: 9999px
  action-pill: 9999px
  tab-capsule: 9999px
  tab-selected: 9999px
  key: 9999px
spacing:
  margin: 20px
  sheet-padding: 16px
  row-height: 86px
  tile-gap: 10px
  chip-height: 34px
  section-gap: 24px
  key-height: 50px
  tab-height: 56px
---

# Design System: Cocoa Orbit (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cocoa Orbit feels like a star chart printed on dusty rose paper. Matte rose-taupe (`#D8C4BB`) runs edge to edge; the cover holds one soft round-ended serif question, centred, with two sparkles off its shoulders. Everything else is quiet SF Pro in cocoa greys.

The signature move is **the orbit frame**: 1pt gold-taupe (`#B79E8C`) art at the edges — a top-right arc with node and bead, a dotted ring off the lower-left, crescent, ringed planet, sparkles. It stays in the outer ~25% and never crosses the sentence.

The second voice is **inversion**: the detail screen flips to cocoa `#443635` with linen type, dimmed orbits and one linen key. Done tiles carry a dusk gradient — the only place colour drifts.

**Key Characteristics:**
- Rose-taupe canvas `#D8C4BB`; linen sheets `#F4EDEB` (r18) for lists; no pure white anywhere
- One centred serif sentence per hero, 34/1.2, 4–6 lines, two sparkles
- 1pt `#B79E8C` orbit art at the edges only
- Detail screen inverts to cocoa `#443635` with linen type and a linen capsule key
- 3-up tile grid, r16, dusk gradient on done tiles
- No shadows except the tab capsule and floating notices (`0 4 24 #44363514`)

## 2. Color Palette & Roles

Main mode: **light**. The cocoa screen is an in-light inversion device; `dark` tokens are system Dark Appearance (`#2E2423` page, `#443635` sheets).

### Ink
- **Ink** `#443635`: titles, serif sentences, active chip, selected tab glyph.
- **Secondary** `#7B6766`: subtitles, stat captions, meta, tab labels, empty check ring.
- **Tertiary** `#A89791`: small print — section heads, hero meta line.
- **Check** `#514844`. On cocoa: `#F4EDEB` / `#D4CDCC`.

### Surfaces
- **Canvas** `#D8C4BB` — the only page background in light.
- **Sheet** `#EBDED6` — chips, stat pills, action pills, empty tiles.
- **Well** `#F4EDEB` — grouped list sheet; also the linen key on cocoa.
- **Hairline** `#DCCDC5` 0.5pt — row separators inside list sheets only.
- **Cocoa** `#443635` — inverted detail field; panel `#7B6766` @55% for tags on it.

### Accent discipline
- **Orbit** `#B79E8C`: line colour only — strokes, dots, sparkles; never fill or text.
- **Dusk gradient** `#EFD3CA → #AEA7A0`: answered tiles only.
- No hue outside the taupe range.

Contrast: Ink/Canvas ≈ 6.9:1; Ink/Well ≈ 10:1; Secondary/Canvas ≈ 3.2:1 (captions ≥ 14pt only); Tertiary never interactive.

## 3. Typography & Hierarchy

| Role | Font | Size / Wt | Use |
|---|---|---|---|
| Sentence | New York | 34 / 400 | Cover hero, centred, 1.2 leading |
| Sentence Detail | New York | 30 / 400 | Inverted detail question |
| Lock Time | SF Pro | 72 / 100 | Lock/widget clock only |
| Figure | New York | 48 / 400 | Stat numeral |
| Title | SF Pro | 22 / 500 | Screen title, left |
| Tile Title | New York | 18 / 400 | Grid tile category |
| Row Question | New York | 17 / 400 | List row, ≤ 2 lines |
| Body / Chip | SF Pro | 15 / 400 | Subtitle, caption, chip |
| Section | SF Pro | 14 / 400 | Group head, tertiary |
| Meta | SF Pro | 12.5 / 400 | Dates, durations |
| Tab | SF Pro | 10 / 500 | Tab labels |

Principles: serif speaks, sans labels; serif Regular only. Sentence case; separators are ` · `; sans figures `.monospacedDigit()`. **Chinese:** PingFang SC Light for the sentence (34pt, leading 1.35), Regular for labels, never Semibold; 3–4 lines of ≤ 9 characters.

## 4. Component & Surface Craft

- **Hero sentence**: max width 300pt, centred between title and actions; meta 14pt tertiary 18pt below; sparkles 14pt and 8pt.
- **Orbit art**: 1pt `#B79E8C` @80%; dotted rings 6pt pitch; beads 6pt, nodes 10pt; 24pt clear zone around text.
- **Action pills (cover)**: 3 centred, 36pt, `#EBDED6`, 16pt line icon + 15pt ink label, 10pt gap.
- **Filter chips**: 34pt, 16pt h-pad, `#EBDED6`/ink; active `#443635`/linen; 8pt gap, scrolls.
- **List sheet**: `#F4EDEB`, r18, 16pt padding, rows ~86pt: meta line (12.5 secondary), 6pt, serif question; 22pt check disc right, centred; 0.5pt `#DCCDC5` separators.
- **Stat header**: 48pt serif figure; two-line 15pt secondary caption 10pt to its right.
- **Stat pills**: 38pt, `#EBDED6`, 14pt h-padding, 15pt ink label, 8pt gap.
- **Tiles**: 3-up, ≈114×118pt, r16, 12pt pad; date + check top, serif title + meta bottom. Done = gradient + orbit glyph.
- **Back row**: chevron + 15pt linen label.
- **Tag capsule (detail)**: 30pt, `#7B6766` @55%, 14pt linen label.
- **Primary key**: full width − 40pt, 50pt. Taupe: `#443635`/linen; cocoa: `#F4EDEB`/cocoa; hint 16pt above.
- **Tab capsule**: ~244×56pt, `#F1E2DB`, shadow `0 4 24 #44363514`; 22pt glyph over 10pt label; selected in `#E6CCC2` (4pt inset).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; sheet padding 16pt; tile gap 10pt; section gap 24pt; chip gap 8pt.
- Title 24pt below status bar; subtitle +4pt; chips +18pt; section head 10pt above its sheet.
- Cover action row 16pt above the tab capsule; capsule 12pt above the home indicator.
- Scroll bottom inset ≥ 100pt.
- 4pt rhythm; ≥ 40% of the cover is empty field.

## 6. Data, Media & Interactive States

- **Check discs**: 22pt (20 in tiles). Done = `#514844` + linen tick; open = 1.25pt `#7B6766` ring. 150ms fill, no bounce.
- **Stats**: serif figure + stat pills; no bar charts.
- **Tile states**: answered = gradient + glyph + duration; not asked / today = flat sheet + secondary label.
- **Selected**: chips invert to cocoa; tabs get the inner capsule; no tints.
- **Pressed**: scale 0.97; sheet pills `#E2D2C9`; keys 90% opacity.
- **Empty state**: bare canvas, one serif sentence + sparkles, secondary line, orbit art kept.

## 7. Do's & Don'ts

**Do**
- One centred serif sentence per hero screen, two sparkles beside it.
- Frame the screen edges with 1pt hairline orbit art, as on a celestial chart.
- Keep every surface in the taupe range.
- Use cocoa `#443635` as the only strong fill.
- Invert to cocoa for detail; drop the tab capsule there.

**Don't**
- Never use saturated accents — no blue, green, red or bright pink anywhere.
- Never set the serif in bold (or Medium); Chinese never Semibold.
- Never use white cards; the lightest surface is `#F4EDEB`.
- Never colour icons; glyphs are ink, secondary or linen only.
- Never let hairline art cross or sit behind the sentence.
- Don't shadow sheets, tiles or chips.
- Don't use large nav bars, all-caps or grouped `List` styling.
