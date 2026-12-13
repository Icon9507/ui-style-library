---
version: alpha
name: Frost Coral
description: "A clinical-but-kind iOS vitals style: a frosted blue-white canvas, borderless white cards that float on a cool shadow, deep navy ink in bold tight sans, and one warm coral that owns every action and every bar. Blurred white metric capsules drift behind a glowing coral app tile; one lagoon-blue gradient card carries the hero index."
colors:
  primary: "#F05C67"
  accent: "#4C8ED2"
  light:
    canvas-top: "#F7FAFC"
    canvas: "#EEF3F7"
    surface: "#FFFFFF"
    well: "#E4EBF1"
    hairline: "#DFE7EE"
    ink: "#1B2A40"
    secondary: "#586A80"
    tertiary: "#98A6B7"
    coral: "#F05C67"
    coral-deep: "#E63E52"
    coral-soft: "#FDE8EA"
    lagoon-a: "#4C8ED2"
    lagoon-b: "#5FC6D6"
    steel: "#6E9BCB"
    amber: "#F4C44E"
    mint: "#35B07C"
  dark:
    canvas-top: "#101823"
    canvas: "#0C131C"
    surface: "#182331"
    well: "#1F2C3C"
    hairline: "#263445"
    ink: "#EEF3F8"
    secondary: "#9FB0C3"
    tertiary: "#64768B"
    coral: "#F46A74"
    coral-deep: "#F05C67"
    coral-soft: "#3A1F26"
    lagoon-a: "#3B77B8"
    lagoon-b: "#4AA9BA"
    steel: "#7FA9D6"
    amber: "#F4C44E"
    mint: "#45C18C"
typography:
  hero-figure: { fontFamily: SF Pro, fontSize: 68px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  figure: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  tile-figure: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  card-title: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.25 }
  label: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.0 }
  axis: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.0 }
  banner: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  row: 16px
  segment: 11px
  tile: 22px
  card: 26px
  hero: 28px
  button: 24px
  bar: 5px
  pill: 9999px
spacing:
  margin: 24px
  card-padding: 18px
  tile-gap: 12px
  row-gap: 10px
  section-gap: 24px
  button-height: 64px
  tab-height: 70px
---

# Design System: Frost Coral (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Pulsara**, a fictional camera-based vitals journal.

## 1. Visual Theme & Atmosphere

Frost Coral looks like a clean clinic window on a cold morning. The canvas is a barely-blue white fading from `#F7FAFC` to `#EEF3F7`. Nothing has an outline: white surfaces separate from the canvas only through a wide, cool-tinted shadow, so cards read as sheets of frosted paper rather than boxes.

One warm colour does the talking: **coral `#F05C67`** fills every primary button, bar, tick box and the live pulse trace, never long text. Navy ink `#1B2A40` — not black — carries the words in bold, tightly tracked SF Pro.

Two set pieces give it personality. The **pill cloud**: rows of white metric capsules at different sizes, opacities and blur levels, fading out at both edges, with a glowing coral app tile in front. The **lagoon card**: one blue-to-teal gradient hero with concentric translucent discs and a single very large white number.

**Key Characteristics:**
- Frost canvas gradient `#F7FAFC → #EEF3F7`; white borderless cards with shadow `#33506E 7% / r18 / y8`
- One warm colour: coral `#F05C67` for buttons, bars, checks, toggles, selected tab
- Navy ink `#1B2A40` in SF Pro Bold with negative tracking; grey-blue secondary `#586A80`
- Pill cloud: 38/58pt white capsules, varied opacity and blur, edges masked
- Lagoon gradient hero `#4C8ED2 → #5FC6D6` with white 13% concentric discs
- Selected option = 2pt coral outline plus a solid coral banner strip on top

## 2. Color Palette & Roles

### Ink
- **Ink** `#1B2A40`: titles, figures, row labels, glyph-disc fill, weekday of the peak bar.
- **Secondary** `#586A80`: sub-labels ("Week average"), units, axis numbers, footer links.
- **Tertiary** `#98A6B7`: timestamps, unselected segments and tabs, chevrons.
- **Steel** `#6E9BCB`: navigation chrome only.

### Surfaces
- **Canvas** `#F7FAFC → #EEF3F7` vertical gradient; the only background.
- **Surface** `#FFFFFF`: cards, rows, tab bar, selected segment, tag capsules.
- **Well** `#E4EBF1`: segmented-control trough, add-tag button.
- **Hairline** `#DFE7EE` (1pt): dividers and chart grid.

### Accent discipline
- **Coral** `#F05C67`: primary button, bars, checks, toggle, selected tab, live trace. **Coral Deep** `#E63E52` marks the peak bar. **Coral Soft** `#FDE8EA` backs list glyph discs.
- **Lagoon** `#4C8ED2 → #5FC6D6`: one hero card or insight band per screen; second sparkline colour.
- **Status dots**: mint `#35B07C` = normal/low, amber `#F4C44E` = watch. Dots only — chips stay neutral.

Contrast: Ink on Canvas 13.4:1; Secondary on Surface 5.6:1; white on Coral 3.4:1, so coral labels are always ≥18pt semibold.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Pro | 64–68pt | 700 | −2 | The one number on a hero or detail card |
| Figure | SF Pro | 40pt | 700 | −1 | Chart card average |
| Display | SF Pro | 31pt | 700 | −0.6 | Cover headline, centred |
| Title | SF Pro | 27pt | 700 | −0.5 | Screen title, greeting |
| Card Title | SF Pro | 19pt | 700 | −0.2 | Card headers, section heads |
| Button | SF Pro | 18pt | 600 | 0 | Coral button label, centred |
| Row | SF Pro | 16.5pt | 500–600 | 0 | Setting rows, checklist, nav links |
| Chip / Axis | SF Pro | 13–13.5pt | 500 | 0 | Status chips, day and scale labels |
| Banner | SF Pro | 12.5pt | 700 | +0.8 | Uppercase strip on the chosen card |

Principles: Title Case for headlines, buttons and card titles; sentence case for labels. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Soft card**: white, 26pt continuous radius (22pt for half-width tiles, 16pt for single rows), no stroke, cool shadow. Inner padding 18pt.
- **Card header**: 58pt tall — 28pt navy glyph disc, 19pt bold title, `info.circle` right, 1pt hairline beneath.
- **Coral button**: 64pt tall, 24pt radius, coral fill, shadow `coral 32% / r18 / y10`; centred label, optional `arrow.right` 24pt from the trailing edge.
- **Chosen-option card**: 16pt radius, 2pt coral stroke, 25pt coral banner on top with white uppercase label, white 48pt body below.
- **Status chip**: 30pt canvas-colour capsule, 9pt coloured dot, 13.5pt label.
- **Segmented range**: Well trough, 14pt radius; selected segment white, 11pt radius; `D W M 3M Y`.
- **Tab bar**: floating white bar, 70pt tall, 28pt radius; four items and a centre 54pt coral disc. A canvas-colour frost scrim sits behind it (fades in over the 24pt above the bar, solid beneath) so scrolling cards never show through or below the bar.
- **Brand tile**: 132pt coral gradient rounded square with five uneven white capsule bars and one dot.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; tile gap 12pt; stacked setting rows 10pt apart; section gap 24pt.
- Cover is centred: skip link, 252pt pill-cloud stage, headline, checklist, rows, button, trust line.
- Content screens are left-aligned: 44pt chrome row, 27pt title, then cards.
- Scroll content keeps a 120pt bottom inset for the tab bar.

## 6. Data, Media & Interactive States

- **Bar chart**: 20pt coral bars, 5pt radius, on a 1pt hairline grid; scale labels right-aligned outside the plot; the peak bar steps up to Coral Deep.
- **Comparison line**: previous period as a 1.2pt navy dashed curve (`4 4`) at 70% opacity.
- **Sparkline**: 2.2pt rounded stroke, coral or lagoon, no fill, no axes.
- **Pulse trace**: 2.4pt coral stroke over a 7pt 22% glow on a hairline grid; a Coral Deep dot marks "now".
- **Zone bar**: four 10pt capsules (blue, mint, amber, coral), 4pt gaps, navy triangle marker above.
- **Deltas**: mint arrow + number; no red text.
- **Pressed**: buttons scale to 0.98. **Disabled**: coral at 40%, no shadow.

## 7. Do's & Don'ts

**Do**
- Keep coral for actions and data marks; let navy and white handle everything else.
- Let cards float on shadow alone; use hairlines only inside a card.
- Vary pill size, opacity and blur in the cloud so it has depth, and mask its edges.
- Give each screen one hero number, twice the size of anything nearby.

**Don't**
- Don't use pure black text or neutral grey backgrounds; everything is blue-tinted.
- Don't outline cards, and don't add a second warm accent such as orange or pink.
