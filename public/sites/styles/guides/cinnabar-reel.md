---
version: alpha
name: Cinnabar Reel
description: "A dark, tactile recorder workbench: a warm charcoal desk of raised matte panels and recessed wells, where only cream paper and vermilion tape appear. Every recording is a vermilion strip carrying a cream waveform; every level is a knurled knob ringed by lit dots. No third hue, ever."
colors:
  primary: "#D9553F"
  accent: "#FBF0D9"
  dark:
    canvas: "#383736"
    panel: "#474543"
    panel-rim: "#504E4B"
    well: "#2A2928"
    segment-off: "#3E3C3A"
    hairline: "#5A5753"
    text: "#FBF0D9"
    secondary: "#CBC1AF"
    tertiary: "#A39C90"
    paper: "#F4E9D2"
    paper-ink: "#2E2C2A"
    paper-secondary: "#6A6359"
    paper-track: "#E3D6BC"
    vermilion: "#D9553F"
    vermilion-lit: "#E06049"
    vermilion-shade: "#CC4A35"
  light:
    canvas: "#FAF2DE"
    panel: "#F1E6CC"
    panel-rim: "#F8EFDB"
    well: "#333333"
    segment-off: "#45433F"
    hairline: "#D8CBB0"
    text: "#2E2C2A"
    secondary: "#6A6359"
    tertiary: "#958C7E"
    paper: "#FFF8E8"
    paper-ink: "#2E2C2A"
    paper-secondary: "#6A6359"
    paper-track: "#E8DCC2"
    vermilion: "#D9553F"
    vermilion-lit: "#E06049"
    vermilion-shade: "#CC4A35"
typography:
  display: { fontFamily: New York, fontSize: 42px, fontWeight: 600, lineHeight: 1.05, letterSpacing: -0.6px }
  hero-figure: { fontFamily: New York, fontSize: 46px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.8px }
  hero-unit: { fontFamily: New York, fontSize: 24px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  row-title: { fontFamily: New York, fontSize: 19px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.2px }
  card-title: { fontFamily: Futura, fontSize: 15px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0px }
  body: { fontFamily: Futura, fontSize: 15px, fontWeight: 400, lineHeight: 1.45, letterSpacing: 0px }
  value: { fontFamily: Futura, fontSize: 15px, fontWeight: 500, lineHeight: 1.1, letterSpacing: 0.2px }
  label: { fontFamily: Futura, fontSize: 13px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  meta-caps: { fontFamily: Futura, fontSize: 11px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.4px }
  timestamp: { fontFamily: Futura, fontSize: 14px, fontWeight: 700, lineHeight: 1.3, letterSpacing: 0px }
  caption: { fontFamily: Futura, fontSize: 10px, fontWeight: 400, lineHeight: 1.1, letterSpacing: 0.4px }
rounded:
  segment: 2px
  well: 12px
  value-box: 15px
  paper: 16px
  tape: 18px
  panel: 22px
  pill: 9999px
  knob: 9999px
spacing:
  margin: 28px
  panel-padding: 14px
  panel-gap: 10px
  section-gap: 22px
  split-pill-height: 28px
  row-height: 58px
  key-size: 46px
  dock-height: 44px
---

# Design System: Cinnabar Reel (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cinnabar Reel is a field recorder laid on a charcoal studio desk. Warm charcoal `#383736` with faint grain carries soft hardware panels `#474543` (1pt lighter rim, low shadow) and recessed wells `#2A2928` for meters, reels and spectrograms. Everything is matte.

Only two other materials exist. **Cream** is paper and keys: note sheets, pill bodies, the play key, lit meter segments. **Vermilion** `#D9553F` is tape: waveform strips, pill caps, bar fills, the record key, one hot meter column. Signature anchors: **the tape strip** and **the knob with a lit dot ring** (goals are dial positions, never flat bars).

Primary mode is **dark**; light mode (desk `#FAF2DE`, panels `#F1E6CC`) keeps wells, knobs and meters charcoal.

**Key Characteristics:**
- Panels r22 with `#504E4B` 1pt rim; wells r12 with inner shadow
- Exactly three materials: charcoal, cream `#FBF0D9`/paper `#F4E9D2`, vermilion `#D9553F` — no second accent
- New York 600 for titles and hero figures only; Futura for all else
- Tape strips r18, gradient `#E06049`→`#CC4A35`, 2.5pt cream bars
- Split pills: 28pt capsule, cream body + vermilion cap
- Knobs: knurled charcoal disc, cream pointer, dot ring lit to value
- Segmented meters in wells: cream lit segments, one vermilion peak column
- Header: chevron/menu left, `⊙–⊙` reel glyph centred, cream lowercase capsule right

## 2. Color Palette & Roles

### Ink (on charcoal)
- **Text** `#FBF0D9`: titles, row titles, values, timecodes. ≈ 10.6:1 on canvas.
- **Secondary** `#CBC1AF`: labels, panel headers, tape labels. ≈ 7.3:1.
- **Tertiary** `#A39C90`: meta caps, axis labels, captions. ≈ 4.6:1, meta only.
- **On paper**: ink `#2E2C2A` (≈ 12:1 on `#F4E9D2`), secondary `#6A6359`.
- No pure white or pure black.

### Surfaces
- **Canvas** `#383736` with 3% monochrome noise grain.
- **Panel** `#474543`, rim `#504E4B` (1pt, top-weighted), shadow `black 35% / r14 / y6`.
- **Well** `#2A2928`, r12, inner shadow `black 50% / r6 / y2`; unlit segments `#3E3C3A`.
- **Paper** `#F4E9D2` (sheet) / `#FBF0D9` (keys, pill bodies); bar tracks `#E3D6BC`.

### Accent discipline
- **Vermilion** `#D9553F` (lit `#E06049`, shaded `#CC4A35`) is a *fill*, never text on charcoal.
- Cream text sits on vermilion (`#FBF0D9` on `#D9553F` ≈ 3.6:1 — use ≥13pt 500).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 42pt | 600 | −0.6 | Screen title, 1 line, optional vermilion pencil |
| Hero Figure | New York | 46pt | 600 | −0.8 | Stat numerals; units 24pt |
| Row Title | New York | 19pt | 500 | −0.2 | Session rows, deck label title |
| Card Title | Futura | 15pt | 600 | 0 | Paper sheet heads |
| Body | Futura | 15pt | 400 | 0 | Note lines, list labels, lh 1.45 |
| Value | Futura | 15pt | 500 | +0.2 | Readouts, timecodes, durations |
| Label | Futura | 13pt | 400 | 0 | Tape labels, pill text, controls |
| Meta Caps | Futura | 11pt | 500 | +1.4 (13%) | Date/meta lines, section heads |
| Timestamp | Futura | 14pt | 700 | 0 | Bold times and counts on paper only |
| Caption | Futura | 10pt | 400 | +0.4 | Value-box captions, axis ticks |

Principles: serif names, sans measures. Controls are lowercase; meta lines are tracked caps with middle-dot separators. All digits use `.monospacedDigit()`. Chinese: PingFang SC Semibold for titles and row titles, PingFang SC Regular for labels; drop caps tracking to +0.5 for CJK meta lines.

## 4. Component & Surface Craft

- **Header**: 44pt row; 22pt cream glyph left; reel glyph centre (two 12pt cream rings, vermilion link); cream capsule right, 30pt, 13pt ink.
- **Tag panel**: split pills stacked 8pt apart, value boxes right.
- **Split pill**: 28pt capsule; cream body + ink 13pt label, vermilion right cap + cream label, 10pt h-pad.
- **Value box**: 1pt cream outline, r15, 96×42pt, value over 10pt caption + caret.
- **Paper sheet**: r16, 16pt padding; doc glyph + card title ··· 12pt count; last body line at 50% opacity.
- **Tape strip**: vermilion r18, 80pt (list) / 120pt (detail); label top-left, 6pt cream dot + length bottom-left; waveform bars 2.5pt, 2pt gap, round caps.
- **Deck card**: panel r22; cream label r12 with 3pt vermilion left edge over a well r16 holding two vermilion reels.
- **Session row**: panel r18, 58pt; 34pt reel token, serif title, mini waveform, duration.
- **Transport**: 44pt knob, L/R meter, 40pt cream play key, timecode.
- **Knob**: charcoal disc, knurled skirt, 2pt cream pointer; 3pt dot ring 6pt outside, lit cream to value, unlit `#5A5753`.
- **Dock**: no tab bar. Well capsule 44pt with two segments, selected = cream + ink; right `NEW SESSION` caps + 46pt record key (charcoal disc, vermilion dot).

## 5. Layout, Spacing & Rhythm

- Screen margin 28pt; panels full content width (346pt).
- Panel padding 14pt; paper padding 16pt; gap between stacked panels/strips 10pt.
- Title 18pt below header; first panel 20pt below meta; section heads 22pt above, 10pt below.
- Bottom dock floats 12pt above home indicator; content inset ≥ 96pt.
- 2pt grid; keep ≥ 8pt charcoal between objects so the desk reads.

## 6. Data, Media & Interactive States

- **Column meter**: well r12; 7 × 12 segments (30×6pt, r2, 3pt gap); lit cream, unlit `#3E3C3A`; peak day vermilion; 11pt tertiary axis.
- **Stereo meter**: L/R 2×10pt segments; last 3 vermilion.
- **Goal dial**: 104pt knob, 40 dots lit to percentage, hero figure + split pill beside.
- **Ranked bars**: 6pt track `#E3D6BC` r3, vermilion fill, bold count.
- **Timeline**: 1.5pt cream playhead + 6pt dot; 11pt ticks below.
- **Spectrogram**: cream pixel grid in a well; vermilion peaks.
- **Mark list**: 48pt bold time column; trim marks 50%.
- **Pressed**: y+1pt, shadow halves, scale 0.98. **Selected**: cream fill with ink label. **Recording**: key dot pulses at 1 Hz. **Empty**: well r16 with dashed waveform + caps hint.

## 7. Do's & Don'ts

**Do**
- Make every recording a tape strip: waveform, record dot, length.
- Show levels and goals as knobs with lit dot rings.
- Put cream text on vermilion, and ink text on cream paper.
- Recess meters, reels and spectrograms into wells inside panels.
- Use tracked caps for meta lines and lowercase for control labels.

**Don't**
- Don't add a second accent hue; never pure white or pure black.
- Don't use glossy chrome or coloured LEDs.
- Don't set labels in serif, or use square-cornered panels.
- Don't put vermilion text on charcoal.
- Don't place more than three knobs in a row.
- Don't draw a waveform without a strip (or well) under it.
- Don't use system tab bars or flat progress bars for goals.
