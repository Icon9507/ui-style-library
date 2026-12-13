---
version: alpha
name: Porthole Strum
description: "A bright, friendly play-along style: pure white canvas, flat instrument illustrations framed in teal 'portholes' whose necks, legs and drumsticks poke out past the circle, a humanist sans in near-black, one teal action colour with a soft teal glow, and deep-indigo panels for whatever is playing right now. Chords live in square-ish beat cells on an eight-beat grid."
colors:
  primary: "#3F9C96"
  accent: "#7B4BFF"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    well: "#F3F4F8"
    hairline: "#E5E7EE"
    teal: "#3F9C96"
    teal-deep: "#2C7F7A"
    teal-mist: "#E6F3F1"
    teal-soft: "#BFE0DC"
    indigo: "#1E0F5A"
    violet: "#7B4BFF"
    violet-mist: "#EFEAFF"
    sky: "#8FC4FF"
    cobalt: "#2F6BE0"
    amber: "#F0A04B"
    ink: "#1B1A2B"
    secondary: "#5D5F70"
    tertiary: "#9A9CAB"
  dark:
    canvas: "#0F0A2A"
    surface: "#1A1340"
    well: "#221A4D"
    hairline: "#2F2760"
    teal: "#4FB3AC"
    teal-deep: "#7FD0C9"
    teal-mist: "#17343A"
    teal-soft: "#2A5A5C"
    indigo: "#2A1C78"
    violet: "#9A78FF"
    violet-mist: "#2A2060"
    sky: "#8FC4FF"
    cobalt: "#5C8DF0"
    amber: "#F3B066"
    ink: "#F4F3FA"
    secondary: "#B0B1C4"
    tertiary: "#74758C"
typography:
  display: { fontFamily: Avenir Next, fontSize: 31px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  title: { fontFamily: Avenir Next, fontSize: 27px, fontWeight: 700, lineHeight: 1.15 }
  figure: { fontFamily: Avenir Next, fontSize: 46px, fontWeight: 700, lineHeight: 1.0 }
  chord-now: { fontFamily: Avenir Next, fontSize: 48px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: Avenir Next, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: Avenir Next, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  chord-cell: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 700, lineHeight: 1.0 }
  button: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  eyebrow: { fontFamily: Avenir Next, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  meta: { fontFamily: Avenir Next, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  chord-tag: 5px
  beat-cell: 7px
  button: 8px
  field: 8px
  tile: 12px
  panel: 16px
  porthole: 9999px
spacing:
  margin: 20px
  panel-padding: 16px
  section-gap: 26px
  beat-gap: 4px
  bar-gap: 6px
  beat-height: 44px
  button-height: 52px
  row-height: 72px
---

# Design System: Porthole Strum (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark column is a derived mapping.

## 1. Visual Theme & Atmosphere

Porthole Strum looks like a music lesson with the windows open. The canvas is **pure white** (`#FFFFFF`) with no cards-on-grey layering, so colour comes only from three places: flat illustrations, the single teal action, and deep-indigo "now playing" panels.

The signature move is **the porthole**: a perfect teal circle (`#3F9C96`) with an indigo hill (`#1E0F5A`) rolling through its lower half, and a flat instrument sitting in it that **refuses to stay inside** — a guitar neck crosses the rim at 40°, keyboard legs drop below it, drumsticks shoot out the top. That overflow is what makes the screens feel playful rather than iconographic. Portholes come in every size: 262pt heroes that bleed off the screen edge on the cover, 66pt instrument pickers, a 20pt badge in a nav chip. Song artwork uses the same grammar without an instrument: sky, two hills, a sun.

Type is a **humanist sans** (Avenir Next) in a near-black with a violet cast (`#1B1A2B`), bold for anything you would say aloud — titles, chord names, numbers — and regular for explanation. Corners are small and honest: 8pt on buttons and fields, 7pt on beat cells, 16pt on panels. Nothing is pill-shaped except progress tracks.

**Key Characteristics:**
- White canvas edge to edge; no grey page background, no card shadows on list content
- Teal porthole + indigo hill + flat instrument that breaks the rim; five-colour illustration palette only (teal, indigo, violet, sky, amber) plus white
- One action colour: teal `#3F9C96` fill, white label, 8pt radius, glow `teal 32% / r14 / y8`
- Indigo panels (`#1E0F5A`, 16pt radius) reserved for the thing playing now
- Eight-beat chord grid: 44pt cells, 4pt gaps, 6pt gap between bars; past = teal mist, now = solid teal, future = well grey
- Chord diagrams drawn as line fretboards with indigo dots, teal open rings, grey mute crosses
- Violet `#7B4BFF` as the second voice: selection ring, section labels in the grid, "today"

## 2. Color Palette & Roles

### Action & state
- **Teal** `#3F9C96`: primary buttons, play/pause disc, current beat cell, progress fill, selected tab, eyebrow text, regular bars.
- **Teal Deep** `#2C7F7A`: teal text on teal mist (past chords, positive deltas) — passes 4.5:1 where plain teal would not.
- **Teal Mist** `#E6F3F1`: played beat cells, the weekly practice card, the first chord tag in a row.
- **Violet** `#7B4BFF`: selected instrument ring, grid section labels (`Verse 1`, `Chorus`), today's bar, learning ring. Never a button fill.
- **Violet Mist** `#EFEAFF`: avatar disc, the chords-learned tile.

### Surfaces
- **Canvas / Surface** `#FFFFFF`.
- **Well** `#F3F4F8`: search field, future beat cells, round icon buttons, nav chip, neutral chord tags.
- **Hairline** `#E5E7EE` (1pt): row separators, outlined stat chips, chord tiles, tab bar top edge.
- **Indigo** `#1E0F5A`: the resume card, the "Now" panel, the streak tile, chord-diagram dots, best-day bar.

### Illustration-only
- **Sky** `#8FC4FF` (instrument bodies, progress on indigo), **Cobalt** `#2F6BE0` (stand legs, drum lugs), **Amber** `#F0A04B` (tuning pegs, sticks, cymbal, sun, the flame glyph). Amber never carries text.

### Text
- **Ink** `#1B1A2B` 16.6:1 on white; **Secondary** `#5D5F70` 6.3:1; **Tertiary** `#9A9CAB` for placeholders and unselected tabs only. On indigo use white at 100 / 72 / 60 %.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | Avenir Next | 31pt | Bold | Cover headline, centred, 2 lines |
| Title | Avenir Next | 27pt | Bold | Screen titles, left aligned |
| Figure | Avenir Next | 46pt | Bold | Weekly time; units at 20pt Demi secondary |
| Chord Now | Avenir Next | 48pt | Bold | The current chord on the indigo panel |
| Tile Figure | Avenir Next | 34pt | Bold | Streak, chords learned |
| Section | Avenir Next | 19pt | Bold | Group heads; trailing link 14pt Demi teal |
| Row Title | Avenir Next | 16.5pt | Demi | Song names |
| Chord Cell | Avenir Next | 16pt | Bold | Grid chords; 11pt for names over 3 characters |
| Button | Avenir Next | 17pt | Demi | Teal button label |
| Body | Avenir Next | 16pt | Regular | Cover copy, search placeholder |
| Eyebrow | Avenir Next | 14pt | Demi | Teal line above a title (day, date range) |
| Meta | Avenir Next | 13pt | Regular/Demi | Artist, bpm, tile labels |
| Tab | Avenir Next | 11pt | Demi | Tab bar, chip captions |

Principles: sentence case everywhere, no all-caps, no tracking tricks. Chord names and numerals are always bold. Every figure that can change uses `.monospacedDigit()`. Fonts are fixed-size customs so the beat grid never reflows.

## 4. Component & Surface Craft

- **Porthole**: canvas drawn 1.4× the nominal size so overflow is not clipped, then framed to nominal. Circle radius 50u; hill is one cubic from rim to rim; instrument drawn last, unclipped. Never add an outline or shadow to it.
- **Teal button**: full width, 52pt, 8pt continuous radius, teal glow. One per screen at most.
- **Chord chip (cover)**: 34pt white tag, 8pt radius, indigo bold label, shadow `indigo 14% / r10 / y5`; one may be solid violet.
- **Instrument picker**: 66pt porthole, 5pt gap, 2.5pt violet ring when selected; label 13pt below.
- **Resume card / Now panel**: indigo, 16pt radius, 16pt padding, shadow `indigo 22% / r16 / y9`. Inside: white chord-diagram plate (12pt radius), translucent white chips (14 %), sky progress.
- **Song row**: 52pt disc art, title + meta, then up to four 24pt chord tags (5pt radius); first tag teal mist, rest well. Hairline starts at the text edge (66pt inset).
- **Chord tile**: white, 12pt radius, 1pt hairline; the most-played one gets a 2pt teal border and teal dots.
- **Stat chip**: outlined, 50pt tall, 8pt radius, caption over bold value.
- **Tab bar**: flat white, 1pt hairline on top, four items, teal when selected. No floating capsule, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; section gap 26pt; head-to-content 12pt; panel padding 16–18pt.
- Cover: wordmark, headline and copy stacked centred in the top third; two portholes on a diagonal — the smaller one cut by the left screen edge, the larger one low-right — and three chord chips scattered between them; pager dots and button anchored to the bottom.
- Beat grid: 8 equal columns, 4pt gaps, an extra 6pt between beat 4 and 5; rows 6pt apart; section label sits 6pt above its row.
- Lists are open rows on white, 72pt tall, title and artist · bpm each on a single line; only "now" content gets a filled panel.
- One hero porthole per content screen at most (the picker row counts as one).

## 6. Data, Media & Interactive States

- **Bars**: 20pt wide, 6pt radius, teal; best day indigo, today violet, both with a bold value above. A dashed indigo goal line (1pt, 3/4 dash) runs behind the bars and is labelled at the right in 10.5pt; value labels sit on a teal-mist patch so the line never crosses them. Bar columns and day letters share the same seven equal columns.
- **Ring**: 7pt violet stroke on an 18 % violet track, round cap, starts at 12 o'clock; 42pt, placed beside the figure with the tile label spanning the full width above (labels never truncate).
- **Change bars**: 6pt teal capsule on well; time in Demi ink, improvement as `−0.3` in teal deep. No red anywhere — slower is simply shorter.
- **Chord diagram**: 6 strings × 4 frets in 1pt grey lines, 3pt ink nut, dots at 36 % of cell size; open = 1.4pt teal ring, muted = grey cross.
- **Playhead**: 5pt track, 16pt white knob with a 3pt teal ring.
- **Beat states**: future = well + ink label; past = teal mist + teal-deep label; now = solid teal + white label + teal glow. Held beats show a 4pt dot instead of a name.
- **Selected**: violet ring (illustrations) or teal tint (tabs). Pressed: opacity 0.85, no scale.
- **Empty library**: a single 180pt porthole with a guitar, one line of body copy, the teal button.

## 7. Do's & Don'ts

**Do**
- Let part of every instrument cross the porthole rim.
- Keep the illustration palette to teal, indigo, violet, sky, amber and white.
- Reserve indigo panels for what is playing or being held right now.
- Write chord names bold and keep the grid on strict eight-beat rows.

**Don't**
- Don't tint the page background or wrap list rows in cards.
- Don't use capsule buttons, gradients, blurs or glass; corners stay 8pt.
- Don't draw faces or figures at small sizes — below 100pt a porthole holds an instrument only.
- Don't use red/green for progress; teal and violet carry all state.
- Don't put more than one teal button or more than one indigo panel in a single viewport section.
