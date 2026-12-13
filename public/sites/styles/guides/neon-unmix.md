---
version: alpha
name: Neon Unmix
description: "A late-night studio iOS style: pure black canvas with a violet aurora leaking in from the top edge, layered charcoal cards that overlap like rack gear, friendly rounded sans in white, one fluorescent lime that owns every action, and a violet-to-pink handwritten script word scrawled across the hero. The primary call to action is never a filled button — it is a dashed lime outline, like a drop zone waiting for a song."
colors:
  primary: "#B9F56B"
  accent: "#A06BFF"
  dark:
    canvas: "#000000"
    surface: "#141416"
    raised: "#1C1C1F"
    well: "#242428"
    tab: "#1A1A1D"
    hairline: "#FFFFFF17"
    hairline-soft: "#FFFFFF0D"
    text: "#F5F5F7"
    secondary: "#9A9AA2"
    tertiary: "#5E5E66"
    lime: "#B9F56B"
    lime-deep: "#8FD63F"
    violet: "#A06BFF"
    indigo: "#5B5BF0"
    pink: "#FF7AD1"
    sky: "#6E9BFF"
    amber: "#FFC65C"
  light:
    canvas: "#F6F5FA"
    surface: "#FFFFFF"
    raised: "#FFFFFF"
    well: "#ECEAF3"
    tab: "#FFFFFF"
    hairline: "#0000001A"
    hairline-soft: "#0000000F"
    text: "#121214"
    secondary: "#5F5F68"
    tertiary: "#9C9CA6"
    lime: "#5E9E12"
    lime-deep: "#4A8209"
    violet: "#7A45E6"
    indigo: "#4444D6"
    pink: "#D9479F"
    sky: "#3F6FE0"
    amber: "#B97A0A"
typography:
  title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.1 }
  hero: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 700, lineHeight: 1.2 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 700, lineHeight: 1.0 }
  tile-figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.0 }
  script: { fontFamily: Snell Roundhand, fontSize: 42px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 500, lineHeight: 1.0 }
  badge: { fontFamily: SF Pro Expanded, fontSize: 12px, fontWeight: 800, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  chip: 7px
  key: 9px
  art: 14px
  field: 15px
  cta: 18px
  lane: 18px
  card: 22px
  tab-capsule: 26px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  card-gap: 12px
  section-gap: 28px
  cta-height: 56px
  tab-height: 64px
  hero-overlap: 66px
---

# Design System: Neon Unmix (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the native mode; the light palette exists only as a mapping.

## 1. Visual Theme & Atmosphere

Neon Unmix looks like a studio after midnight: the room is black (`#000000`, true black, not charcoal), and the only ambient light is a **violet aurora** spilling down from behind the status bar — a violet glow top-right, indigo top-left, a hint of pink at the right edge, all fading to nothing within 300pt. Everything below is dark hardware: charcoal cards (`#1C1C1F` → `#141416` vertical gradient) with a half-point white hairline at 9%.

The hero is built from **two overlapping rack cards**. The back card sits higher and further right and carries a vinyl-sleeve tile and a waveform in a recessed well; the front card slides in lower-left with a ghosted grey waveform and fades to black at its bottom edge. Across their corner, tilted −8°, is a **handwritten script word** in an indigo → violet → pink gradient with a soft violet glow — the only decorative flourish, and it appears at most once per screen.

Colour has strict jobs. **Lime (`#B9F56B`) means "do"**: the round `+` button, the dashed call to action, the selected tab, progress and today's bar. **Violet/pink means "made by the machine"**: waveform gradients, icon tints, the quota ring. White rounded sans does all the talking.

**Key Characteristics:**
- True black canvas with a top-edge violet/indigo/pink radial aurora, masked to fade by 300pt
- Layered charcoal rack cards, 20–22pt continuous radius, 0.5pt `white 9%` hairline, no visible shadow except where cards overlap
- Dashed lime CTA: 56pt tall, 18pt radius, 1.2pt stroke with a `[5, 4]` dash, lime 5% fill, lime label with a `+` glyph
- Violet → pink script word (Snell Roundhand Bold, −8° tilt, violet glow) scrawled over the hero
- Bar waveforms everywhere: rounded 2pt bars, gradient-lit up to the playhead, `white 16%` beyond it
- Outlined stem chips: 24pt tall, 7pt radius, 0.8pt `white 16%` outline, no fill
- Expanded-width heavy `PRO` capsule beside a 34pt lime circle `+`
- Floating charcoal tab capsule (`#1A1A1D`, 26pt radius, 64pt tall) with lime selected glyph and label
- Saturated flat-colour poster art (Canvas-drawn discs, ribbons, vinyl) as the only loud imagery

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#000000` — every screen background.
- **Surface** `#141416` / **Raised** `#1C1C1F` — the card gradient, bottom to top.
- **Well** `white 5–7%` — search field, segmented control track, waveform wells, play buttons.
- **Tab** `#1A1A1D` — tab capsule and transport bar.
- **Hairline** `white 9%` at 0.5pt on cards; `white 5%` for row separators.

### Text
- **Text** `#F5F5F7`: titles, figures, row titles.
- **Secondary** `#9A9AA2`: artists, section heads, explanatory copy.
- **Tertiary** `#5E5E66`: metadata, axis labels, unselected tabs, placeholder.

### Action & signal
- **Lime** `#B9F56B` (gradient partner `#8FD63F`): CTA stroke and label, `+` button fill, selected tab, progress percentage, today's bar, positive deltas, soloed stem border. Text on a lime fill is always black.
- **Violet** `#A06BFF`, **Indigo** `#5B5BF0`, **Pink** `#FF7AD1`: the script gradient, master waveform gradient, non-today bars, quota ring, icon gradients.
- **Stem colours** (data only): Vocal lime, Drums violet, Bass sky `#6E9BFF`, Piano pink, Guitar amber `#FFC65C`. A muted stem drops to Tertiary.

Contrast: Text on Canvas 19.3:1; Secondary on Surface 6.6:1; Lime on Canvas 15.6:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Title | SF Pro Rounded | 27pt | 700 | Screen title, top-left |
| Hero | SF Pro Rounded | 25pt | 700 | Centred two-line promise under the rack cards |
| Figure | SF Pro Rounded | 46pt | 700 | Headline stat; units at 20pt 600 Secondary |
| Tile figure | SF Pro Rounded | 30pt | 700 | Half-width stat tiles |
| Script | Snell Roundhand | 26–42pt | 700 | One handwritten word, gradient, tilted −8° |
| Section | SF Pro Rounded | 17pt | 700 | Glyph + sentence-case head in Secondary |
| Row title | SF Pro Rounded | 16.5pt | 700 | Song names, card titles |
| CTA | SF Pro Rounded | 17pt | 600 | Dashed button label |
| Body | SF Pro Rounded | 13.5pt | 500 | Artists, descriptions |
| Chip | SF Pro Rounded | 12pt | 500 | Stem chips, BPM and key |
| Badge | SF Pro Expanded | 12pt | 800 | `PRO` capsule only |
| Tab | SF Pro Rounded | 11.5pt | 600 | Tab labels |

Principles: rounded sans everywhere, weights 500–700 only (nothing thin on black). Sentence case; the sole all-caps string is `PRO`. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Top bar**: Title left; right cluster is `PRO` capsule (30pt tall, `white 10%` fill, `white 16%` hairline) + 34pt lime circle with a black bold `+`. No navigation bar material.
- **Rack hero**: back card 150pt tall, inset 30pt from the left; front card 74pt tall, inset 22pt from the right, offset 84pt down; the script word is inset 14pt from the hero's right edge so its swash is never clipped; whole group masked to fade out over its last 28%.
- **Vinyl tile**: 54pt charcoal rounded square with a music note at `white 42%`, a black disc peeking 30% out of its right side.
- **Dashed CTA**: one per screen maximum. On the mixer it shrinks to a 46pt inline dashed pill inside the transport bar.
- **Setlist card**: 168pt poster art on top, `#141416` footer with genre name and outlined stem chips; 22pt radius, clipped.
- **Session row**: 58pt art tile (14pt radius), title, artist, tinted type chip + `BPM · key`, duration and a 32pt well play button at right. Separators start at the text edge.
- **Stem lane**: 18pt-radius card; 38pt tinted icon tile, name + dB, 30pt waveform in the stem colour, `S`/`M` 30pt keys, then a 4pt level track with a 14pt white thumb. Soloed lane gets a 1pt lime border.
- **Tab capsule / transport bar**: floating, 20pt side margins, sits over a 110pt black fade (120pt on the mixer) that reaches solid black behind the bar and continues through the home-indicator area, so content dissolves beneath it and never reappears below. The transport bar's export label stays on one line.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 16–20pt; card gap 12pt; section gap 26–34pt.
- Title sits 10pt below the safe area; first block starts 22–26pt below the title.
- Hero copy is centred; everything else is left-aligned.
- Bottom content inset ≥ 120pt to clear the floating capsule.
- Two-up tiles split the width with a 12pt gutter; never three columns.

## 6. Data, Media & Interactive States

- **Waveform**: 34–72 rounded bars, bar width 46% of its slot, heights from a deterministic sine blend. Played portion uses the gradient or stem colour; unplayed uses `white 16%` (or the stem colour at 30%). Playhead is a 2pt white capsule overshooting by 6pt.
- **Week bars**: 22pt wide, 8pt radius, max 112pt; today is a lime vertical gradient with a lime value label, other days violet 55% → indigo 18%.
- **Stacked share bar**: 14pt tall segments with 3pt gaps and 5pt radius, legend rows beneath with count and percent.
- **Ring**: 8pt stroke, `white 8%` track, indigo → violet → pink angular gradient, round cap.
- **Delta**: black-on-lime capsule with an up-right arrow for the hero stat; plain lime text in tiles.
- **Processing**: lime percentage at 22pt, lime waveform filling left to right, one status line with a sparkle glyph.
- **Selected**: lime fill with black text (filter chip, solo key) or `white 13%` (segmented control). **Muted**: white key, lane desaturates to Tertiary.

## 7. Do's & Don'ts

**Do**
- Keep the canvas true black and let the aurora be the only background colour.
- Reserve lime for actions, progress and "now"; keep label text on lime black.
- Draw the primary action as a dashed outline — it should read as an empty slot for a song.
- Overlap hero cards and fade their lower edge into black.
- Use one script word per screen, short (one or two words), always tilted and glowing.

**Don't**
- Don't fill the main CTA solid or give it a drop shadow.
- Don't use lime and violet on the same element; one is action, the other is atmosphere.
- Don't use thin or light weights, serif faces, or all-caps labels other than `PRO`.
- Don't place photos or network images; art is flat, saturated and drawn locally.
- Don't use system `List`, `Form`, or translucent bar materials — every surface is an opaque charcoal card.
