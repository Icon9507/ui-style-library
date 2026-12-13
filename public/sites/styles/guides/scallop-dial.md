---
version: alpha
name: Scallop Dial
description: "A strict two-pole health style: pure black stages and warm-white sheets, nothing in between but charcoal circle buttons — and one acid-lime dot per screen. Its signature moves are a scalloped 'cookie' badge that holds a huge heavy numeral, and a semicircular dial that is cut into (or rises out of) the bottom edge of the screen."
colors:
  primary: "#DDF65A"
  on-primary: "#0A0A0A"
  up: "#3FAE3A"
  down: "#E5483A"
  light:
    stage: "#000000"
    sheet: "#F1F1EC"
    sheet-raised: "#FFFFFF"
    grid: "#E3E3DD"
    hairline: "#D6D6D0"
    ink: "#0B0B0B"
    secondary: "#77776F"
    tertiary: "#A8A8A0"
  dark:
    stage: "#000000"
    button: "#2A2A2A"
    button-deep: "#151515"
    hairline: "#2C2C2C"
    ink: "#F4F4EF"
    secondary: "#8E8E88"
    tertiary: "#5A5A56"
typography:
  badge-figure: { fontFamily: SF Pro Expanded, fontSize: 64px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.5px }
  hero-title: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 500, lineHeight: 1.02, letterSpacing: -1.6px }
  metric-figure: { fontFamily: SF Pro Expanded, fontSize: 34px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.8px }
  page-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.6px }
  section-head: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  body: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.3 }
  nav-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  label: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.25 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  caption: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.25 }
  tick: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  none: 0px
  chip: 9999px
  device: 46px
  sheet: 40px
  circle-button: 9999px
  scallop-lobes: 10
spacing:
  margin: 20px
  button: 56px
  button-small: 44px
  dial-notch-radius: 66px
  section-gap: 28px
  card-gap: 12px
---

# Design System: Scallop Dial (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: 402pt-wide iPhone 17 Pro. The file describes a *style*; screens and labels are examples.

## 1. Visual Theme & Atmosphere

Scallop Dial is a two-pole world. A screen is either a **pure black stage** (`#000000`, true OLED black, edge to edge) or a **warm-white sheet** (`#F1F1EC`). There is no mid-grey surface, no gradient background, no tinted card. Black screens carry white type and charcoal circle buttons; white screens carry near-black type and black circle buttons. When both poles meet on one screen, the boundary is never a straight line — it is a **curve**: a sheet with a 40pt rounded top, or a semicircular dial bitten out of its bottom edge.

Exactly **one acid-lime element** (`#DDF65A`) appears per screen: the primary action dot, the active icon in a ring, the LED on the device. It is always a filled circle (or a small capsule LED), never text, never a background band.

The signature object is the **scallop badge**: a soft 10-lobe "cookie" silhouette in warm white (on black) or black (on white) that holds one huge heavy-expanded numeral with a small grey label under it and a tiny green/red trend triangle above or beside it. It is the visual stand-in for "the number that matters". The second signature is the **dial**: a half-circle at the bottom of the screen — either a notch cut into a sheet that holds a lime action, or an arc rising from the bottom edge with fine tick marks and "slow / fast" labels.

Mood: clinical, premium hardware, calm confidence. Lots of black space, few elements, very big numbers.

**Key Characteristics:**
- Two poles only: `#000000` stage and `#F1F1EC` sheet; charcoal `#2A2A2A` only for circle buttons on black
- One lime `#DDF65A` filled circle per screen
- Scalloped 10-lobe badge holding a 64pt heavy expanded numeral
- Semicircular dial cut into / rising from the bottom edge
- All controls are perfect circles (56pt / 44pt), glyph centred, no labels inside
- Thin 1.2–1.5pt black or white line charts (waveforms, ECG), never filled areas
- Trend shown by tiny 6pt triangles: green `#3FAE3A` up, red `#E5483A` down

## 2. Color Palette & Roles

### Accent
- **Acid Lime** (`#DDF65A`): the single accent, filled circles only. Glyph on it: `#0A0A0A`.
- **Trend Up** (`#3FAE3A`) / **Trend Down** (`#E5483A`): only on ≤6pt triangles next to a figure.

### Surfaces
- **Stage** (`#000000`): every black screen and the bottom bar.
- **Sheet** (`#F1F1EC`): white screens and the scallop badge on black. **Sheet Raised** (`#FFFFFF`): the round info button on a sheet.
- **Button** (`#2A2A2A`): circle buttons on black. **Button Deep** (`#151515`): secondary circle on black.
- **Grid** (`#E3E3DD`): 0.5pt chart grid on sheets. **Hairline** (`#D6D6D0` on sheet, `#2C2C2C` on stage).

### Text
- **Ink** (`#0B0B0B` on sheet / `#F4F4EF` on stage): titles and figures.
- **Secondary** (`#77776F` / `#8E8E88`): labels under figures, subtitles.
- **Tertiary** (`#A8A8A0` / `#5A5A56`): tick labels, dates, faint metadata.

## 3. Typography Rules

- **Text**: SF Pro (default design). Titles weight 500–600, tracked negative.
- **Figures**: SF Pro **Expanded**, weight Black (900), tabular digits — this gives the squarish, engineered numeral look. Only numerals use Expanded.
- Hero title on the cover is 44pt medium, two lines, bottom-left, tight leading.

| Role | Size | Weight | Colour | Notes |
|---|---|---|---|---|
| Badge Figure | 64pt | 900 Expanded | Ink | Inside a scallop; one per screen |
| Hero Title | 44pt | 500 | Ink | Cover only, bottom-left |
| Metric Figure | 34pt | 900 Expanded | Ink | Card values, BPM |
| Page Title | 28pt | 600 | Ink | Top-left on sheets |
| Section Head | 19pt | 600 | Ink | |
| Body | 18pt | 400 | Secondary | Cover subtitle |
| Nav Title | 17pt | 600 | Ink | Centred between two circle buttons |
| Label | 14pt | 400 | Secondary | Under figures |
| Chip | 14pt | 600 | Ink | Zone chips |
| Caption | 12pt | 400 | Tertiary | Dates, meta |
| Tick | 10pt | 400 | Tertiary | Dial ticks |

Principles: sentence/title case, never all-caps; figures always paired with a grey label beneath (never beside); units are small regular text under the figure.

## 4. Component Stylings

**Circle Button** — 56pt (or 44pt) circle; on stage fill `#2A2A2A` + white 17pt medium glyph; on sheet fill `#0B0B0B` + white glyph, or `#FFFFFF` + black glyph for info. Disabled: `#D9D9D3` fill, white glyph.

**Lime Action** — 58pt lime circle, black 20pt semibold glyph. On the cover it sits on a full-width 1pt hairline, centred, so the line looks threaded through it.

**Scallop Badge** — polar shape r(θ) = R·(1 + 0.07·cos(10θ)); fill Sheet on stage or Ink on sheet. Contents centred: trend triangle (6pt) → figure → label (14pt Secondary) → optional mini squiggle. Sizes: 300pt (stats hero), 130pt (cover clip-on), 64pt (feed card badge). A thin 1.5pt progress arc may trace part of the outline at 8pt offset.

**Icon Ring** — five 52pt circles overlapping by −6pt, fill Sheet with black glyph; the active one is Lime.

**Dial Notch** — a 66pt-radius semicircle cut into the sheet's bottom edge, with 20pt concave fillets; the black bar below shows through and holds the lime action at its centre.

**Dial Arc** — half-circle rising from bottom edge (width = screen − 40pt), Sheet fill, 1.5pt outer arc offset 10pt, 41 fine ticks (every 10th taller), "slow" / "fast" tick labels, figure centred.

**Metric Card** — on sheet, white `#FFFFFF` 28pt-radius card, 16pt padding; left: label + 34pt figure; right: 1.4pt black waveform; trailing small black scallop badge with white numeral.

**Chips** — capsule 34pt tall, active: black fill white text; rest: 1pt hairline outline, Ink text.

**Line Charts** — 1.4pt stroke, round caps, Ink on sheet; ECG marker is a 52pt black circle with white `heart.fill`-style glyph sitting on the trace.

## 5. Layout Principles

- 20pt side margins; nav row: circle button – centred title – circle button at top.
- Cover: object in the upper-middle, title bottom-left, single action centred near the bottom.
- Numbers float in generous negative space; never more than 4 numbers per viewport.
- Sheets meet stage via curves (40pt top radius, dial notch), never straight edges.
- Bottom navigation is a black bar with circle buttons, the centre one lime inside the dial notch.

## 6. Depth & Elevation

No shadows on stage. On sheets, cards get no shadow — separation is white-on-warm-white only. The device render is the one place with soft shading: a vertical charcoal gradient (`#2E2E2E` → `#111111`) plus a 1pt top highlight `#FFFFFF` at 8%.

## 7. Do's and Don'ts

**Do**: keep backgrounds pure; one lime circle; huge expanded numerals in scallops; circle-only controls; curved boundaries.
**Don't**: add grey card surfaces on black; use lime for text; use gradients behind UI; use squared buttons; stack many small numbers; use straight full-width dividers between poles.
