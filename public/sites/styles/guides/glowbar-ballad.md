---
version: alpha
name: Glowbar Ballad
description: "A quiet, airy iOS style for a words-to-song app: cool near-white canvas, borderless white cards that float on a wide lavender-grey shadow, heavy tight-tracked SF Pro headlines in near-black ink, and exactly one source of colour — a cluster of capsule waveform bars filled amber-to-coral and haloed by their own warm glow. Everything else is ink, grey and a warm-grey resting button."
colors:
  primary: "#0E0E11"
  accent: "#FF5C5F"
  light:
    canvas: "#F7F7FA"
    surface: "#FFFFFF"
    well: "#F0F0F3"
    rest: "#EFEBEC"
    hairline: "#E8E8ED"
    ink: "#0E0E11"
    text: "#3B3B42"
    secondary: "#76767F"
    tertiary: "#ABABB4"
    quiet: "#D9D9E0"
    glow-top: "#FFA44C"
    glow-bottom: "#FF5C5F"
    glow-halo: "#FF7A52"
    tint-peach: "#FFE8DB"
    tint-peach-ink: "#C2562A"
    tint-lilac: "#ECE7FA"
    tint-lilac-ink: "#6650B4"
    tint-mint: "#DDF1E7"
    tint-mint-ink: "#2F7D5B"
    tint-sky: "#DFECFA"
    tint-sky-ink: "#3A6FAE"
    tint-butter: "#FBF0CC"
    tint-butter-ink: "#94701A"
  dark:
    canvas: "#0F0F12"
    surface: "#1A1A1F"
    well: "#25252B"
    rest: "#2A2728"
    hairline: "#2E2E35"
    ink: "#F5F5F8"
    text: "#D6D6DD"
    secondary: "#9A9AA4"
    tertiary: "#6B6B75"
    quiet: "#3A3A43"
    glow-top: "#FFB05E"
    glow-bottom: "#FF6A6C"
    glow-halo: "#FF7A52"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.8px }
  lyric: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.35 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  card: 28px
  hero-card: 32px
  tile: 22px
  button: 20px
  cover: 15px
  segment: 9999px
  chip: 9999px
  bar: 9999px
spacing:
  margin: 20px
  text-margin: 24px
  card-padding: 20px
  card-gap: 14px
  section-gap: 18px
  button-height: 58px
  segment-height: 36px
  row-height: 68px
  tab-height: 60px
---

# Design System: Glowbar Ballad (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Serenote**, which turns a short message into a song you can send.

## 1. Visual Theme & Atmosphere

Glowbar Ballad is a nearly colourless room with one lit object in it. The canvas is a cool near-white (`#F7F7FA`) with a breath of lavender. White cards (`#FFFFFF`) sit on it with **no border at all**; they are separated from the canvas only by a wide, low, slightly violet shadow.

The lit object is **the glowbar**: a short cluster of vertical capsule bars, centred on a shared midline, filled with a top-to-bottom gradient from amber (`#FFA44C`) to coral (`#FF5C5F`) and wrapped in its own warm halo. It appears once per screen and is the only saturated colour the system owns.

Type is all SF Pro: bold headlines pulled tight (−0.9), calm regular body in mid-grey, and bracketed lyric markers in pale grey. The primary button is a wide rounded slab; at rest it is a warm grey (`#EFEBEC`); armed, it turns solid ink.

**Key Characteristics:**
- Cool near-white canvas `#F7F7FA`; borderless white cards, 28pt continuous radius
- Card shadow: `#1C1C3A` 7% / r22 / y10 plus a 4% / r2 / y1 contact shadow
- Glowbar: capsule bars, amber→coral vertical gradient, halo `#FF7A52` 45% / r12 / y5
- Slab button 58pt tall, 20pt radius — warm grey at rest, ink when armed, label left and glyph right
- Pastel cover tiles carrying a five-bar mini waveform in a deeper matching ink

## 2. Color Palette & Roles

### Ink & greys
- **Ink** `#0E0E11`: headlines, row titles, selected tab, armed button fill, play/pause discs.
- **Text** `#3B3B42`: lyric lines being written, chip labels.
- **Secondary** `#76767F`: subtitles, row metadata, unselected segment label.
- **Tertiary** `#ABABB4`: counters, bracketed `[Verse]` markers, durations, inactive tabs.
- **Quiet** `#D9D9E0`: unplayed waveform bars, inactive chart bars, far-future lyric lines.

### Surfaces
- **Canvas** `#F7F7FA` — the only page background.
- **Surface** `#FFFFFF` — cards, circular icon buttons, the selected segment, unselected filter chips.
- **Well** `#F0F0F3` — segmented track, meta chips, the small play disc in a row.
- **Rest** `#EFEBEC` — the resting slab button and secondary actions; warmer than Well on purpose.
- **Hairline** `#E8E8ED` (1pt) — in-card dividers and unselected chip outlines only; never around a card.

### The glow
- **Glow gradient** `#FFA44C → #FF5C5F`, always vertical. Used for: the hero waveform, played scrubber bars, the highlighted chart bar, the leading proportion segment, a 7pt "now playing" dot, small button glyphs.
- **Pastel tints** are content colour for covers and a single delta or recipient chip.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 31pt | 700 | −0.9 | Screen headline or large title |
| Figure | SF Pro | 54pt | 700 | −2.0 | One hero number per stats screen; unit in 17pt 500 secondary |
| Title | SF Pro | 28pt | 700 | −0.8 | Song title on the detail screen |
| Lyric | SF Pro | 18pt | 400 | 0 | Lyrics in the composer and player |
| Lyric Live | SF Pro | 20pt | 600 | −0.3 | The line currently being sung |
| Button | SF Pro | 18pt | 600 | 0 | Slab button label |
| Row Title | SF Pro | 16pt | 600 | −0.2 | Song rows |
| Meta | SF Pro | 12–13pt | 400/500 | 0 | Counters, durations, captions |
| Tab | SF Pro | 11pt | 600 | 0 | Tab labels |

Principles: sentence case, headlines end with a full stop, no all-caps and no serif. Durations, counters and chart values use `.monospacedDigit()`. Lyrics step through greys: neighbours Tertiary, distant lines Quiet, the live line Ink semibold.

## 4. Component & Surface Craft

- **Composer card**: white, 28pt radius, 10pt outer padding. Segmented capsule, lyric block with a bottom fade mask, counter row with a peach recipient chip, hairline, then a Sound row with trailing mic.
- **Segmented capsule**: Well track with 3pt padding; segments 36pt tall; selected segment is white with shadow `black 8% / r5 / y2` and a semibold ink label.
- **Slab button**: full width, 58pt, 20pt radius, 24pt horizontal padding. Label leading, small waveform or glyph trailing. Rest = `#EFEBEC` with ink label; armed = Ink fill, white label, glow-gradient glyph, shadow `ink 18% / r14 / y8`.
- **Icon button**: 40pt white disc, shadow `#1C1C3A` 8% / r8 / y3.
- **Song row**: 50pt pastel cover tile (15pt radius), title + meta stack (recipient · style · duration, so titles never truncate), and a trailing 32pt Well disc with a play glyph. Dividers are 1pt hairlines starting at the text edge.
- **Chips**: 36pt filter capsules (selected Ink, others white + hairline); 28pt Well meta capsules.
- **Tab bar**: three columns directly on the canvas, 21pt glyph over 11pt label; Ink when selected, Tertiary otherwise.

## 5. Layout, Spacing & Rhythm

- Cards sit on a 20pt screen margin; free-standing text aligns to 24pt so headlines optically line up with card content.
- Card padding 20pt; stacked cards are 14–18pt apart.
- The headline block shares its row with the glowbar: text leading, waveform trailing, centred on the two-line headline.
- One hero per screen: composer, now-playing card, weekly chart, or the artwork card.

## 6. Data, Media & Interactive States

- **Glowbar**: 8–15 bars, 5–8pt wide, gap slightly smaller; heights 20–100%, peaking off-centre.
- **Scrubber**: 34–46 capsule bars 3pt wide; played bars in the glow gradient without halo, the rest Quiet.
- **Weekly bars**: 14pt capsules on a 104pt track, values above and weekday initials below. All bars Quiet except the peak day, which takes the gradient and the halo.
- **Proportion bar**: 12pt-tall capsule segments with 4pt gaps; the leading category uses the gradient, the rest use pastel tints.
- **Delta**: peach capsule with an up-right arrow and `+11` in peach ink — never red or green.
- **Disabled**: Rest slab, Tertiary label. **Pressed**: scale 0.98.

## 7. Do's & Don'ts

**Do**
- Keep one glowing element per screen and let it be the brightest thing in view.
- Let shadow, not outline, separate cards from the canvas.
- Reuse the capsule-bar silhouette everywhere sound, time or quantity is shown.

**Don't**
- Don't fill buttons, cards or text with the coral gradient.
- Don't draw borders around cards or put a background plate behind the tab bar.
- Don't use square-ended bars, line charts or rings — data is always capsules.
- Don't add a second saturated accent; pastels stay pale and stay on covers and chips.
