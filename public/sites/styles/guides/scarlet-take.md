---
version: alpha
name: Scarlet Take
description: "A studio-at-midnight iOS style for a voice recorder: true black canvas, heavy white SF Pro headlines with exactly one tinted word, a grey waveform band crossed by a twin playhead (scarlet + white, dot-capped), monospaced timestamps, and one full-width scarlet capsule per screen. Periwinkle means transcript, apricot means summary, scarlet means live or act."
colors:
  primary: "#E0321F"
  accent: "#7C84F6"
  dark:
    canvas: "#000000"
    surface: "#111112"
    band: "#1C1C1E"
    hairline: "#2A2A2D"
    ink: "#FFFFFF"
    secondary: "#9A9AA0"
    tertiary: "#5E5E64"
    scarlet: "#E0321F"
    scarlet-deep: "#3A0D08"
    periwinkle: "#7C84F6"
    apricot: "#F6BD74"
    amber: "#F4C542"
typography:
  display: { fontFamily: SF Pro, fontSize: 37px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  transcript-active: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.35 }
  pill: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.4px }
  timer: { fontFamily: SF Mono, fontSize: 30px, fontWeight: 600, lineHeight: 1.0 }
  stamp: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  card: 14px
  band: 0px
  bezel: 50px
  chip: 9999px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 16px
  card-padding: 18px
  card-gap: 10px
  row-padding: 15px
  section-gap: 22px
  pill-height: 56px
  dock-height: 70px
  band-height: 156px
---

# Design System: Scarlet Take (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Scarlet Take looks like a recording booth with the lights off: the canvas is true black (`#000000`), and the only things that glow are a white headline, a grey strip of tape, and a red light. No blur, no glass, no shadows: depth comes from luminance steps (`#000000` → `#111112` → `#1C1C1E`) and 0.5pt hairlines.

The signature object is **the waveform band**: a square-edged `#1C1C1E` strip that runs edge to edge, filled with thin rounded bars, and crossed by a **twin playhead**: a scarlet line and a white line 13pt apart, each capped with a 7pt dot top and bottom. Scarlet marks where you are, white marks where the cut will land. It appears on the cover inside a fading phone bezel outline and on the detail editor.

Headlines are heavy white SF Pro with **exactly one word tinted**, under a tracked all-caps grey eyebrow. Every time value is monospaced. Each screen ends in one scarlet capsule.

**Key Characteristics:**
- True black canvas; surfaces `#111112` with 0.5pt `#2A2A2D` hairline, 14pt continuous radius, zero shadow
- Bold white 34–37pt headlines with one tinted word (apricot or periwinkle), preceded by a tracked caps eyebrow
- Square-edged waveform band `#1C1C1E` with a scarlet + white dot-capped twin playhead
- One scarlet (`#E0321F`) capsule per screen, 56pt tall, white 18pt semibold label
- Cover only: faint 67pt studio grid, scarlet top glow, three 4-point sparkles, and a fading phone bezel outline

## 2. Color Palette & Roles

### Neutrals
- **Canvas** `#000000`: the only background, on every screen.
- **Surface** `#111112`: stat cards, tiles, unselected chips, round nav buttons, the dock.
- **Band** `#1C1C1E`: the waveform strip and the Dynamic Island shape in the bezel.
- **Hairline** `#2A2A2D` at 0.5pt: card borders, row separators.
- **Ink** `#FFFFFF`: headlines, row titles, played waveform bars, selected chip fill.
- **Secondary** `#9A9AA0`: sub-labels, folder names, control labels.
- **Tertiary** `#5E5E64`: eyebrows, timestamps, unplayed bars, inactive transcript lines.

### Signal colours
- **Scarlet** `#E0321F`: the primary pill, mic button, recording dot, playhead, today's column in the chart, the active transcript timestamp. It always means *live* or *act now*.
- **Periwinkle** `#7C84F6`: transcript. The tinted headline word about text, the "Transcribed" tag, the trim selection wash (13% alpha), the highlighted phrase.
- **Apricot** `#F6BD74`: summary and speech. The tinted headline word about talking, the "Summary" tag, positive delta capsule (14% alpha fill).

Rules: one tinted word per headline; periwinkle and apricot never fill anything larger than an 8pt bar or a 26pt capsule. Contrast on canvas: Ink 21:1, Secondary 7.6:1, Scarlet 5.0:1; Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 37pt | 700 | −0.6 | Cover headline, 2 lines |
| Title | SF Pro | 34pt | 700 | −0.5 | Feed and stats headline, 2 lines |
| Figure | SF Pro | 46pt | 700 | −1.0 | Weekly total; units 20pt 600 secondary |
| Row Title | SF Pro | 17pt | 600 | 0 | List rows, live card title |
| Transcript Active | SF Pro | 19pt | 600 | 0 | The line being spoken, white |
| Pill | SF Pro | 18pt | 600 | 0 | Scarlet capsule label |
| Eyebrow | SF Pro | 12.5pt | 600 | +1.4 | ALL CAPS, tertiary |
| Timer | SF Mono | 30pt | 600 | 0 | Playback position |
| Stamp | SF Mono | 12–14pt | 400–600 | 0 | Dates, durations, axis labels |

Principles: one family, 700 for statements and 400 for support. Eyebrows are the only all-caps text. Anything that counts time is monospaced.

## 4. Component & Surface Craft

- **Scarlet pill**: full-width capsule, 56pt tall, flat `#E0321F`, no gradient, no shadow. Optional 16pt leading glyph.
- **Waveform band**: full-bleed rectangle, 0pt radius, 130–156pt tall. Bars are 50% of their step wide, fully rounded, vertically centred; played bars Ink 90%, unplayed Tertiary.
- **Twin playhead**: 1.5pt line with 7pt dots overhanging the band by 3.5pt at each end; scarlet first, white 13pt to its right.
- **Live card**: 30pt scarlet banner (13pt semibold white, radio glyph) over a deep-scarlet body; 14pt radius; 1pt scarlet border; scarlet mini waveform and an outlined stop button.
- **Take row**: no card. Title, mono stamp, then folder + tag on the left; mono duration above a 72×20pt tertiary mini waveform on the right; 15pt vertical padding; 0.5pt hairline between rows.
- **Filter chip**: 34pt capsule. Selected is white with black label; others Surface with hairline and secondary label; count in mono at 55% opacity.
- **Dock**: floating Surface capsule, 70pt tall, 16pt side margins, hairline border; four icon+label items around a 54pt scarlet mic circle. Selected item is Ink, others Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; the waveform band ignores it and runs edge to edge.
- Eyebrow sits 18pt below the safe area; headline 8pt under the eyebrow; first block 22pt under the headline.
- Bottom content inset is at least 120pt so nothing hides behind the dock or floating pill.
- Left-align cover, feed and stats; centre only the detail title, timer and transport.

## 6. Data, Media & Interactive States

- **Weekly chart**: each day is a cluster of seven 2.5pt ticks shaped like a tiny waveform burst, peak height proportional to hours. Past days Ink 82%, today scarlet. A dashed tertiary line marks the daily average. Day labels 12pt semibold with a mono value beneath.
- **Delta**: apricot mono value with an up-right arrow in a 26pt apricot-14% capsule.
- **Transcript**: active line white 19pt semibold with a scarlet timestamp; other lines tertiary 17pt regular; one phrase may be periwinkle to show a search or highlight hit.
- **Trim selection**: periwinkle 13% wash over the band.
- **Pressed**: pill scales to 0.98. **Disabled**: Surface fill, tertiary label.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let hairlines, not shadows, separate surfaces.
- Tint exactly one word in each headline, and pick the tint by meaning (apricot = voice, periwinkle = text).
- Show the twin playhead wherever a waveform is interactive.
- End each screen with one scarlet capsule.

**Don't**
- Don't use scarlet for decoration, charts of past data, or more than one button per screen.
- Don't round the waveform band or put it inside a card; it is tape, not a tile.
- Don't add blur, glass, gradients on buttons, or drop shadows.
- Don't introduce green or blue status colours; state is carried by scarlet, periwinkle and apricot only.
