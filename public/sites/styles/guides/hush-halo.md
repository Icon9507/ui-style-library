---
version: alpha
name: Hush Halo
description: "A bright, friendly iOS recorder style: near-white canvas, one confident system blue, a brush-script wordmark, and a signature halo made of several rings of small spectrum-coloured dots. Soft peach and lilac auras glow behind white tiles, pastel avatar discs stand in for speakers, and the primary action is always a wide blue capsule with a blue glow."
colors:
  primary: "#0A84FF"
  accent: "#8E63E6"
  light:
    canvas: "#FAFAFB"
    surface: "#FFFFFF"
    chrome: "#F7F7F9"
    field: "#EBEBED"
    hairline: "#E2E2E6"
    ink: "#0B0B0D"
    secondary: "#7C7C82"
    tertiary: "#B4B4BA"
    blue: "#0A84FF"
    blue-deep: "#0070E8"
    blue-wash: "#E6F2FF"
    blue-idle: "#BFDDFE"
    wave-idle: "#D3D6DC"
    pastel-peach: "#FFD9B8"
    pastel-rose: "#FFC9D6"
    pastel-lilac: "#DCCBFA"
    pastel-sky: "#C7E6FB"
    pastel-mint: "#C9EFD4"
    pastel-butter: "#FBE7A6"
    halo-sand: "#C9B08E"
    halo-blue: "#2F8FEA"
    halo-purple: "#8E63E6"
    halo-red: "#F4506E"
    halo-orange: "#FF9A3D"
  dark:
    canvas: "#0B0B0D"
    surface: "#1A1A1E"
    chrome: "#141417"
    field: "#26262B"
    hairline: "#2E2E34"
    ink: "#F5F5F7"
    secondary: "#9A9AA1"
    tertiary: "#5E5E66"
    blue: "#2E96FF"
    blue-deep: "#0A84FF"
    blue-wash: "#10283F"
typography:
  wordmark: { fontFamily: Snell Roundhand, fontSize: 34px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.7px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  field: 11px
  button: 14px
  thumb: 15px
  tool: 16px
  bubble: 18px
  group: 20px
  card: 24px
  tile: 28px
  capsule: 9999px
spacing:
  margin: 16px
  margin-wide: 24px
  card-padding: 18px
  row-padding: 12px
  group-gap: 22px
  card-gap: 16px
  button-height: 62px
  mic-capsule: 98x48px
  tab-inset: 110px
---

# Design System: Hush Halo (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Hush Halo is a voice recorder that looks the way a good conversation feels: bright, open and a little playful. The canvas is almost white (`#FAFAFB`), cards are true white, and nearly every interactive thing is one system blue (`#0A84FF`). The one flourish in the chrome is the product name in a heavy brush script, centred in the top bar.

The signature move is **the halo**: several concentric rings of small round dots whose colour travels around the circle — sand at twelve o'clock, then blue, violet, magenta, red and orange back to sand. The halo surrounds whatever matters most on a screen: the white waveform tile on the cover, a microphone on the resume banner, the weekly total on Insights. Behind it sits **the aura**, a blurred peach, lilac and butter glow that lets white tiles float on warm light.

People are **pastel discs**: a face on a circle of peach, rose, lilac, sky, mint or butter. The same pastels tint thumbnails and tags.

**Key Characteristics:**
- Near-white canvas `#FAFAFB`, white cards with no borders and a barely-there shadow `black 4–5% / r12–14 / y4–5`
- One action colour: system blue `#0A84FF`, as a vertical gradient `#1A93FF → #0070E8` on filled controls
- Dotted spectrum halo: 2–4 rings, 20 + 6n dots per ring, dot diameter about 8% of the radius with ±2.4% wobble
- Blurred aura (peach `#FFC9A8`, lilac `#E0C6FF`, butter `#FFE9B0`, blur 46) behind hero tiles only

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#0B0B0D`: headlines, row titles, the wordmark, the playhead and its time badge, selected tab.
- **Blue** `#0A84FF`: every tappable label and icon, filled buttons, played waveform bars, the peak bar in a chart.
- **Blue wash** `#E6F2FF`: live transcript line, delta chips. **Blue idle** `#BFDDFE`: non-peak bars.
- **Secondary** `#7C7C82`: sub-copy, metadata, durations. **Tertiary** `#B4B4BA`: unselected tabs, inactive page dots.

### Surfaces
- **Canvas** `#FAFAFB`.
- **Surface** `#FFFFFF`: cards, grouped lists, tool tiles.
- **Chrome** `#F7F7F9`: tab bar and transport bar, with a 0.5pt `#E2E2E6` top hairline.
- **Field** `#EBEBED`: search field, segmented control track, small utility capsules.

### Spectrum & pastels
- **Halo spectrum** runs sand `#C9B08E` → blue `#2F8FEA` → purple `#8E63E6` → red `#F4506E` → orange `#FF9A3D`. On Insights the same five hues become flat category segments, largest share first.
- **Pastels** (peach, rose, lilac, sky, mint, butter) are fills only: avatar discs, 56pt thumbnails at 55% opacity, tag capsules at 75%.
- No semantic red or green. Growth is shown in blue.

Contrast: Ink on Canvas about 19:1; Secondary is metadata only; white on Blue appears only at 19pt semibold or as a glyph.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | Snell Roundhand | 32–38pt | Black | 0 | Product name only, once per screen |
| Display | SF Pro | 34pt | 700 | −0.8 | Onboarding headline, screen titles |
| Figure | SF Pro | 36pt | 700 | −1.0 | The number inside the halo |
| Title | SF Pro | 30pt | 700 | −0.7 | Recording name on detail |
| Section | SF Pro | 20pt | 700 | 0 | Group heads: Today, Transcript |
| Row Title | SF Pro | 17pt | 600 | 0 | Recording names |
| Body | SF Pro | 16pt | 400 | 0 | Transcript text, line spacing +3 |
| Meta | SF Pro | 13.5pt | 400 | 0 | Time, speakers, file size |
| Tag / Tab | SF Pro | 11.5 / 11pt | 600 | 0 | Pastel tags, tab labels |

Principles: bold and plain. Headlines are heavy SF Pro in sentence case; the script is for the wordmark only. Every duration and count uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Halo**: Canvas-drawn. Ring radii spread from 50–68% to 93% of the outer radius; each ring is rotated 1.1% further than the last so dots never line up in spokes.
- **Wave tile**: white rounded square, radius 26% of its side, shadow `black 7% / r18 / y8`, seven blue capsule bars centred.
- **Primary slab**: 62pt tall, 14pt continuous radius, blue gradient, shadow `blue 38% / r16 / y9`. One per screen.
- **Mic capsule**: 98 × 48 full capsule in the centre of the tab bar, white `mic.fill`, blue glow. On detail the same shape (104 × 54) carries play / pause.
- **Top bar**: 46pt; blue glyph left, wordmark centre, `Edit` and `ellipsis.circle` right; 38pt Field search (radius 11) beneath.
- **Recording row**: 56pt pastel thumbnail (radius 15) with a nine-bar ink waveform; title, meta, then tag capsule and a blue `Transcript` marker; duration and a 27pt blue play glyph on the right. Rows live in a white group with 20pt radius; hairlines start at 86pt, under the text.
- **Transcript line**: avatar, name with timestamp, body copy; the line being spoken gets an 18pt-radius Blue wash bubble and a blue timestamp.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt for card screens, 20pt for the detail column, 24pt around the onboarding slab.
- Card padding 18pt; card gap 16pt; list group gap 22pt; row vertical padding 12pt.
- Scroll content keeps a 110pt bottom inset under the tab bar and 130pt under the transport.
- One halo per screen; one aura per card.

## 6. Data, Media & Interactive States

- **Halo as chart**: segments are flat colours in share order starting at twelve o'clock; the centre holds the figure, a caption and a blue delta chip, and the inner ring (68%) is wide enough that no dot touches the figure. A hairline legend sits below with a 10pt dot, name, time and percentage.
- **Weekday bars**: 20pt-wide capsules, 14–96pt tall, Blue idle; the peak day is solid Blue with its value above and its letter in Ink.
- **Waveform**: 58 bars, 45% gap, fully rounded; played portion Blue, remainder `#D3D6DC`. The playhead is a 2pt Ink line topped with an Ink time badge; both stay inside the waveform well, clear of the card edge and the time/speaker row below.
- **Selected**: Ink in the tab bar, white lifted capsule in the segmented control, Blue wash in the transcript.
- **Pressed**: scale 0.97, glow halved. **Disabled**: Blue at 35%, no glow.

## 7. Do's & Don'ts

**Do**
- Let the halo frame one thing per screen and keep its centre calm: a tile, a glyph or a number.
- Keep blue as the only action colour, and give filled blue shapes their glow.
- Use pastels for people and categories, always with Ink on top.

**Don't**
- Don't draw the halo as a solid gradient stroke; it is always separate dots.
- Don't set anything but the product name in script.
- Don't add card borders or heavy shadows.
- Don't use the spectrum hues for buttons, text or status.
- Don't use red or green for deltas.
