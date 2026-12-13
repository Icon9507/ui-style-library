---
version: alpha
name: Lime Splice
description: "A night-studio iOS style for a beat-synced short-video editor: pure black canvas, one fluorescent lime that behaves like light rather than paint, tall rounded footage cards, a fanned stack of clips with a glowing lime rim, and a single citron-to-lime gradient capsule for the one action that matters. Chrome is nearly absent; footage and the green glow do the talking."
colors:
  primary: "#3DF23F"
  accent: "#D6E600"
  dark:
    canvas: "#000000"
    surface: "#121413"
    raised: "#1C1F1D"
    well: "#272B28"
    tab-bar: "#151716"
    hairline: "#FFFFFF14"
    ink: "#FFFFFF"
    soft: "#B4B9B5"
    secondary: "#8A908B"
    tertiary: "#565B57"
    lime: "#3DF23F"
    lime-deep: "#1FA82E"
    citron: "#D6E600"
    on-lime: "#061207"
    cta-start: "#C9D400"
    cta-mid: "#7FE01F"
    cta-end: "#2FD94A"
    pro-start: "#E6F21C"
    pro-end: "#5BEA2E"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.25 }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.0 }
  cta: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  caps: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  thumb: 10px
  slot: 12px
  trend-card: 18px
  tile: 22px
  card: 24px
  preview: 28px
  capsule: 9999px
spacing:
  margin: 16px
  card-gap: 12px
  card-padding: 20px
  section-gap: 24px
  chip-height: 34px
  cta-height: 62px
  cta-inset: 12px
  tab-height: 56px
  fab: 56px
---

# Design System: Lime Splice (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Lime Splice looks like an edit bay with the lights off. The canvas is true black (`#000000`), not charcoal, so footage cards float with no visible container. The only light source is **one fluorescent lime** (`#3DF23F`), and it is treated as light: it glows from behind the content as a wide radial haze (20% opacity fading to nothing over ~320pt), rims the edge of a card, and fills the few controls that mean "go".

The signature object is the **fanned clip stack**: three or four portrait cards rotated −14°, tilted 26° in perspective, stepped 34pt apart, each with a 1.5pt lime rim that is brightest on the bottom-left edge and a lime shadow bleeding left. It reads as a hand of footage about to be dealt onto a timeline — the product's promise in one image.

Everything else stays quiet: SF Pro in white and two greys, surfaces barely lifted off black. The single loud control per screen is the **citron-to-lime gradient capsule** (62pt tall, nearly full width, heavy black capitals, chevron at the right).

**Key Characteristics:**
- True black canvas with a soft lime radial haze placed behind the screen's focal area
- One accent hue: lime `#3DF23F`; citron `#D6E600` appears only as the gradient's warm end
- Fanned clip stack with glowing lime rim as the hero object
- Tall portrait footage cards, 24pt continuous radius, no borders beyond an 8% hairline
- Gradient capsule CTA, heavy tracked capitals in near-black `#061207`
- Headlines in soft grey `#B4B9B5` with exactly one phrase lit in lime

## 2. Color Palette & Roles

### Light
- **Lime** `#3DF23F`: play buttons, the raised plus button, selected tab glyph, played portion of a waveform, peak bar, ring stroke, positive delta, progress captions.
- **Citron** `#D6E600`: only inside gradients — CTA (`#C9D400 → #7FE01F → #2FD94A`, leading to trailing), PRO pill (`#E6F21C → #5BEA2E`), the top of the peak bar.
- **On-Lime** `#061207`: every label or glyph sitting on lime or gradient.

### Surfaces
- **Canvas** `#000000` — the only background.
- **Surface** `#121413` — stat cards, track card, empty clip slots.
- **Raised** `#1C1F1D` — selected chip, circular icon buttons, inactive step dots.
- **Well** `#272B28` — bar-chart resting bars, ring track, progress track, small data pills.
- **Hairline** white 8%, 0.5pt — card edges and row separators.

### Text
- **Ink** `#FFFFFF`: titles, section heads, figures, "See All".
- **Soft** `#B4B9B5`: display headline body, timecodes.
- **Secondary** `#8A908B`: captions, unselected chips and tabs, artists.
- **Tertiary** `#565B57`: axis labels, unfilled slot durations, lower ranks.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.6 | Cover headline and screen titles |
| Figure | SF Pro | 46pt | 700 | −1.2 | Hero stat, monospaced digits |
| Title | SF Pro | 28pt | 700 | −0.5 | Template name on detail |
| Section | SF Pro | 20pt | 600 | 0 | "New", "Hot Trends", "Top cuts" |
| Row Title | SF Pro | 17pt | 400 | 0 | List rows, step titles (600) |
| Chip | SF Pro | 16pt | 500 | 0 | Filter and range chips |
| CTA | SF Pro | 17pt | 800 | +0.6 | Gradient capsule, all caps |
| Body | SF Pro | 14pt | 400 | 0 | Captions, bylines |

Principles: capitals are reserved for the CTA and tiny badges; everything else is sentence case. Every number uses `.monospacedDigit()`. Section rows always pair a left title with a right-aligned white "See All" at 15pt medium.

## 4. Component & Surface Craft

- **Fanned stack**: cards 158×236 (hero) or 82×124 (inside a card); radius 13% of width; rim gradient lime → lime 25–70% from bottom-left to top-right; shadows `lime 55% / r9 / x−3` and `black 60% / r10 / x−8 y6`.
- **Footage card**: 180×262, 24pt radius; bottom 90pt black scrim (0 → 55%) carrying a 15pt semibold title, a 12pt meta line, and a speaker glyph at bottom-right.
- **Custom-mode card**: same footprint, black-to-`#10201A` vertical fill, inner lime haze, small fan, 26pt lime play dot, tracked caps label, grey caption.
- **Trend card**: 112×148, 18pt radius, a 20pt black-50% capsule with play glyph + count at bottom-left.
- **Chips**: 34pt tall, 12pt horizontal padding, 6pt gap; no outlines.
- **Gradient CTA**: 62pt capsule, 12pt side inset, shadow `lime 35% / r22 / y8`, centred label, chevron 22pt from the trailing edge.
- **Tab bar**: 56pt, `#151716`, top hairline; four 22pt glyphs; centre 56pt lime circle with a 24pt plus and a lime glow.
- **Step timeline**: 30pt dots joined by a 2.5pt line that fades from Well to Lime Deep; the final dot is solid lime.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; horizontal rails bleed off the trailing edge so the next card always peeks.
- Card gap 12pt; section title sits 24pt below the previous rail and 12pt above its own.
- Top chrome row is 44pt: a two-line menu glyph or screen title on the left, PRO pill on the right. No navigation bar material.
- The CTA is pinned above the home indicator with 10pt clearance; scrolling content never passes behind it.
- One hero object per screen; everything beneath it is rails or rows.

## 6. Data, Media & Interactive States

- **Waveform**: rounded bars at 50% duty; resting bars white 22%, every 8th bar is a beat marker (taller, white 75%); the played span turns lime.
- **Bar chart**: 26pt-wide bars, 9pt radius, Well fill; the peak day is a citron-to-lime bar with a lime glow and its value in 11pt lime above; weekday initials below, peak in Ink.
- **Ring**: 6pt lime stroke on a Well track, round cap, starts at 12 o'clock, soft lime shadow.
- **Delta**: lime arrow-up-right glyph + 14pt semibold percentage. Declines use Secondary, never red.
- **Clip slots**: 72pt tall, 12pt radius; filled slots show footage, empty slots are Surface with a 1pt dashed white-18% outline and a plus glyph; durations beneath, in beats of the track's tempo.
- **Preview**: 28pt radius, lime rim fading toward top-right, centred 64pt lime play disc, gradient badge top-left, format capsule top-right.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let footage supply the colour.
- Use lime as light: glow, rim, a small filled dot. One gradient capsule per screen.
- Light exactly one phrase of a headline in lime.

**Don't**
- Don't introduce a second accent hue, or use red and green for status.
- Don't outline chips or cards with visible borders; the hairline should be barely perceptible.
- Don't put lime text on lime surfaces or white text on the gradient — always On-Lime.
- Don't use grouped `List` styling, large-title navigation bars, or material blur panels.
