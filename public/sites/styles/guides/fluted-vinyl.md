---
version: alpha
name: Fluted Vinyl
description: "A midnight-navy music-recognition style: a near-black blue canvas warmed by faint plum and teal corner glows, frosted glass cards with a bright top edge, square album sleeves seen through ribbed 'fluted' glass with a black vinyl sliding out to the right, and one azure-to-cyan gradient reserved for the single primary pill, the listen orb and the 'now' data mark. A five-stop prism gradient appears on exactly one line of text per screen."
colors:
  primary: "#2F8CFF"
  accent: "#1FE0F6"
  dark:
    canvas: "#060A1E"
    canvas-top: "#0B1234"
    canvas-floor: "#04060F"
    panel: "#141C3F"
    sheet: "#1A2046"
    tab: "#10173A"
    glass-top: "#FFFFFF1A"
    glass-bottom: "#FFFFFF0A"
    hairline: "#FFFFFF1F"
    ink: "#FFFFFF"
    secondary: "#A9B2D6"
    tertiary: "#6B7399"
    azure: "#2F8CFF"
    cyan: "#1FE0F6"
    sky: "#5CC8FF"
    rose: "#FF4D6A"
    gold: "#FFC83D"
    vinyl: "#07080D"
  prism: ["#FF5A4F", "#FFB02E", "#C8F03C", "#2FE3B0", "#39B8FF"]
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  screen-title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.25 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  sleeve: 6px
  thumb: 10px
  tile: 22px
  card: 26px
  sheet: 30px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 14px
  pill-height: 56px
  tab-height: 66px
  vinyl-reveal: 26%
  bottom-inset: 110px
---

# Design System: Fluted Vinyl (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Fluted Vinyl looks like a record shop after closing: the lights are off, a neon sign outside leaks a little plum from the left and teal from the right, and the only bright thing in the room is the button you are about to press. The canvas is a vertical gradient from deep navy (`#0B1234`) through midnight (`#060A1E`) to near black (`#04060F`), with three very low-opacity radial glows — plum top-left, teal top-right, azure rising from the floor.

The signature object is **the sleeve**: a square album cover drawn as if seen through ribbed glass — 8 to 24 vertical flutes, each a white-to-clear-to-black gradient, laid over a soft blurred image — with a **black vinyl disc sliding out 26% to the right** behind it. Songs that are the subject of a surface get sleeve + vinyl; listed songs get a fluted thumbnail without the disc.

Light is rationed. One **azure → cyan gradient** (`#2F8CFF → #1FE0F6`) is the only saturated fill, and it is spent on the listen orb, the single primary pill, selected tab glyphs and today's bar. A **prism gradient** (red, amber, lime, mint, sky) is allowed on one short line of text per screen, as a small celebration.

**Key Characteristics:**
- Midnight gradient canvas `#0B1234 → #060A1E → #04060F` with plum / teal / azure corner glows at 16–40% opacity
- Fluted-glass sleeves: vertical ribs over blurred artwork, 6pt radius, 0.5pt white 18% edge
- Vinyl disc 92% of sleeve size, revealed 26% to the right, gradient centre label
- Glass cards: white 10% → 4% fill, 0.8pt border that fades from white 30% (top) to 5% (bottom)
- One gradient pill per screen, 54–56pt tall, top-edge white highlight, azure glow shadow

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#0B1234 → #060A1E → #04060F`: the only background, always top to bottom.
- **Glass** white 10% → 4%: every card and tile.
- **Sheet** `#1A2046 → #0D1230`: the opaque bottom sheet on detail screens, 30pt top corners, 0.8pt white 12% edge.
- **Hairline** white 12%: field outlines, chips, circular icon buttons. Row dividers are white 7% at 0.5pt.

### Text
- **Ink** `#FFFFFF`: titles, song names, figures.
- **Secondary** `#A9B2D6`: artists, subtitles, placeholder, chip labels.
- **Tertiary** `#6B7399`: ranks 4+, axis labels, timestamps, unselected tabs.

### Light & signal
- **Azure** `#2F8CFF` / **Cyan** `#1FE0F6`: always used together as a gradient — horizontal on pills, diagonal on round buttons, vertical on bars.
- **Sky** `#5CC8FF`: small text links and eyebrows (`Last catch · 2 min ago`, `See all`).
- **Rose** `#FF4D6A`: the filled heart and downward rank deltas only.
- **Gold** `#FFC83D`: the No. 1 medal and its eyebrow only.
- **Prism**: `#FF5A4F → #FFB02E → #C8F03C → #2FE3B0 → #39B8FF`, text fill only.

Contrast: Ink on Canvas 19.1:1; Secondary on Canvas 9.0:1; Tertiary on Canvas 4.1:1 (metadata only, never an interactive label).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 36pt | 700 | −0.6 | Listen prompt, two lines max |
| Figure | SF Pro Rounded | 60pt | 700 | −1.5 | The one hero number on stats |
| Screen Title | SF Pro Rounded | 30–34pt | 700 | −0.5 | Ranking, Your Ear, song title |
| Card Title | SF Pro Rounded | 19–21pt | 600 | 0 | Card heads, No. 1 track, sheet title |
| Row Title | SF Pro Rounded | 16.5pt | 500 | 0 | Song names in lists |
| Body | SF Pro | 16–17pt | 400 | 0 | Subtitles, search placeholder |
| Meta | SF Pro | 13–14pt | 400–600 | 0 | Artists, counts, dates |

Principles: rounded for names and numbers, plain for explanation. Sentence case everywhere; no all-caps eyebrows. Every count, time and percentage uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Sleeve + vinyl**: sleeve side `s`; vinyl diameter `0.92s`, offset `0.34s` right, total width `1.26s`. Sleeve radius 5–8pt, shadow `black 45% / r14 / y10`. Vinyl: radial `#1C1F2B → #07080D`, five 0.6pt groove rings, gradient label at 30% diameter. Sizes: 60 / 104 / 216.
- **Fluted thumbnail**: 54×54 at 10pt radius in rankings; 84×54 at 8pt radius for video-style rows. Flute count ≈ width ÷ 8.
- **Glass card**: 22–28pt continuous radius, 14–20pt padding, gradient border. No drop shadow.
- **Primary pill**: full capsule, 54–56pt, horizontal azure→cyan, 1pt top highlight (white 55% → 0%), shadow `azure 45% / r18 / y10`.
- **Listen orb**: 148pt gradient disc with a 58pt `waveform` glyph, inside a 184pt navy ring, inside an 84-tick circular spectrum (2.6pt round-capped ticks, 5–35pt long, cyan at 35–100% opacity).
- **Icon button / search field**: 40pt circle or 46pt capsule, white 8–9% fill, hairline ring.
- **Day / Week switch**: text tabs separated by a 1×16pt divider; the selected word is white with a 30×3pt gradient underline.
- **Tab capsule**: 66pt tall, 20pt side margins, four items, fully opaque `#10173A` fill, shadow `black 50% / r20 / y10`. A scroll scrim sits behind it (canvas `#04060F`, 0 → 92% over the 30pt above the capsule, solid beneath; scrolling screens only, not Listen) so list rows fade out instead of showing through the labels.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; cards stack with 14pt gaps; tiles sit two-up with a 14pt gutter.
- Ranking rows are 74pt tall: 30pt rank column, 54pt thumbnail, 12pt gaps, right-aligned count over delta. Dividers start at the text edge (96pt inset).
- The listen orb owns the vertical centre of the cover, held by flexible space above and below.
- Detail: the hero block is on the canvas, then an opaque sheet rises 24pt below the pill and runs to the bottom edge. No tab capsule on detail.

## 6. Data, Media & Interactive States

- **Week bars**: 18pt wide, 9pt radius, height `10 + value × 8.5`. Past days white 14%; today is the vertical gradient with a cyan glow.
- **Genre meters**: 6pt capsules on a white 9% track, gradient fill whose opacity steps down by rank (100 / 80 / 62 / 45%).
- **Rank deltas**: up = cyan arrow + number, down = rose arrow + number, unchanged = tertiary dash.
- **Listening state**: 7pt cyan dot + `Listening` + elapsed seconds in secondary.
- **Pressed**: pills scale to 0.97 and lose their glow.

## 7. Do's & Don'ts

**Do**
- Show the vinyl only when the song is the subject of the surface; list rows get thumbnails.
- Keep exactly one gradient pill per screen and let everything else be glass.

**Don't**
- Don't use the prism gradient on buttons, icons or more than one line per screen.
- Don't use rose or gold as decoration — they mean "loved / falling" and "number one".
- Don't use system `List`, grouped `Form`, or a stock segmented control.
- Don't add drop shadows to glass cards.
