---
version: alpha
name: Lime Cadence
description: "A sunny, playful iOS style for at-home dance cardio: a lime-sherbet gradient canvas with faint music-staff waves, borderless white cards with green-tinted lift, chunky rounded type, and four pastel 'figure discs' (leaf, amber, sky, lilac) that stand in for photography. One lime gradient pill with deep-green ink carries every primary action."
colors:
  primary: "#A4CF2B"
  accent: "#7FAE12"
  light:
    canvas: "#FAFCF3"
    canvas-wash: "#EAF5CC"
    surface: "#FFFFFF"
    well: "#F0F4E4"
    hairline: "#E4EAD3"
    ink: "#2C2E2A"
    secondary: "#6D7267"
    tertiary: "#A5AA9D"
    lime: "#A4CF2B"
    lime-deep: "#7FAE12"
    lime-ink: "#24330A"
    lime-soft: "#EAF5CB"
    leaf: "#73A61A"
    leaf-soft: "#E2F2BF"
    amber: "#EDA21C"
    amber-soft: "#FDEDC4"
    sky: "#4A97E6"
    sky-soft: "#DBECFD"
    lilac: "#8E68DC"
    lilac-soft: "#EADFFC"
  dark:
    canvas: "#12160A"
    canvas-wash: "#1C2410"
    surface: "#1E2415"
    well: "#262D1B"
    hairline: "#2F3823"
    ink: "#F3F6EA"
    secondary: "#A4AA98"
    tertiary: "#6E7464"
    lime: "#B4DC3C"
    lime-deep: "#B4DC3C"
    lime-ink: "#1A2606"
    lime-soft: "#2C3A12"
    leaf: "#A9D650"
    leaf-soft: "#2B3A14"
    amber: "#F5BC4A"
    amber-soft: "#40300F"
    sky: "#7DB8F2"
    sky-soft: "#172C44"
    lilac: "#B79BEA"
    lilac-soft: "#2B2144"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  figure-small: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.3 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tip: 14px
  thumb: 16px
  card: 22px
  card-large: 26px
  hero: 30px
  pill: 9999px
  disc: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 14px
  grid-gap: 14px
  section-gap: 22px
  button-height: 58px
  tab-height: 64px
  progress-height: 8px
---

# Design System: Lime Cadence (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the hero; dark tokens are provided for parity.

## 1. Visual Theme & Atmosphere

Lime Cadence looks like a glass of lime sherbet on a sunny windowsill. The canvas is never flat: a pale lime wash (`#EAF5CC`) falls from the top-left into near-white (`#FAFCF3`), a butter-yellow glow sits in the top-right corner, and a second lime bloom rises from the bottom-left. Across the lowest 190pt, five hair-thin wavy **staff lines** drift upward with three translucent music notes.

On that canvas sit **borderless white cards** with large continuous corners and a shadow tinted green rather than grey, so they look lit by the canvas. Type is chunky rounded sans throughout — bold, friendly, slightly tight — in a soft charcoal (`#2C2E2A`), never pure black.

The signature is the **figure disc**: instead of photography, each goal, class or track is a pastel gradient circle holding a bold activity glyph in the saturated sibling colour, wrapped by a partial orbit arc and stamped with a small white-ringed badge at lower-left. Four families rotate — leaf, amber, sky, lilac — giving the grid the cheerful sportswear-palette feel of the genre while staying vector.

**Key Characteristics:**
- White cards, 22–26pt continuous radius, no border, shadow `#5E7A14 8% / r16 / y6`
- Figure discs in four pastel families with orbit arc + ringed badge
- One lime gradient capsule (`#B9DE3F` → `#98C61F`) with deep-green label `#24330A` per screen
- Selection shown by a 2.5pt lime stroke plus a lime check coin, never by a fill change

## 2. Color Palette & Roles

### Lime (brand + action)
- **Lime** `#A4CF2B` — selection stroke, progress fill, chart fill. As a gradient (`#B9DE3F` → `#98C61F`, top to bottom) it fills primary buttons, selected chips, selected tab, done-day coins and the peak bar.
- **Lime Deep** `#7FAE12` — text-weight lime: links, the progress numeral, the trend stroke, play glyphs on soft wells.
- **Lime Ink** `#24330A` — the only label colour allowed on lime fills (about 7:1 on Lime). White on lime is forbidden.
- **Lime Soft** `#EAF5CB` — positive delta pills, peak-value bubble, small play wells.

### Neutrals
- **Ink** `#2C2E2A` titles and values; **Secondary** `#6D7267` supporting copy and units; **Tertiary** `#A5AA9D` axis labels and idle tab glyphs.
- **Surface** `#FFFFFF` cards; **Well** `#F0F4E4` bar tracks, idle day dots, neutral pills; **Hairline** `#E4EAD3` 1pt separators inside cards only.

### Pastel families (content colour)
| Family | Tint | Soft | Meaning |
|---|---|---|---|
| Leaf | `#73A61A` | `#E2F2BF` | weight, warm-up, duration |
| Amber | `#EDA21C` | `#FDEDC4` | calories, streak flame, shaping |
| Sky | `#4A97E6` | `#DBECFD` | energy, level, weight delta |
| Lilac | `#8E68DC` | `#EADFFC` | fun, sessions, peak tracks |

Tint sits on its own Soft; Soft never carries text. Families are categorical, not status.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 29pt | 700 | −0.4 | Onboarding question, class title, screen title (26–30) |
| Figure | 46pt | 800 | −1.0 | Hero stat (`214`), unit in 17pt 700 Secondary |
| Section | 19pt | 700 | 0 | Group heads with optional Lime Deep trailing link |
| Card Title | 15.5–17pt | 700 | 0 | Goal names, class names, track titles |
| Button | 18pt | 700 | 0 | Lime capsule label, optional leading glyph |
| Pill | 12.5pt | 600 | 0 | Capsule tags with 11pt bold glyph |

Principles: one family, rounded design, weight does the hierarchy. Sentence case; no all-caps. Centre alignment only on the cover question and goal cards; everything else leads left. Durations use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Progress header**: back chevron, 8pt capsule track `#E3EFC2` with lime gradient fill, counter `1` (20pt 800 Lime Deep) + `/4` (14pt 600 Secondary).
- **Goal card**: 196pt tall white card, 98pt figure disc above a 17pt bold label. Selected adds the 2.5pt lime stroke and a 26pt check coin top-right.
- **Figure disc**: gradient circle (Soft → Soft 35%), orbit arc 1.16× diameter trimmed to 34% at Tint 45%, a small satellite dot, glyph at 56% of diameter in Tint, badge 29% of diameter with 2.5pt white ring offset lower-left.
- **Hero card**: 224pt (fits the two-line title without truncation), 30/26pt radius, lime gradient `#DDF09C` → `#F4FADB`, 1.5pt white inner stroke; copy left in Lime Ink, disc right, dark Lime Ink "Start" capsule (42pt) — the one place a dark button appears.
- **Lime button**: 58pt capsule, lime gradient, inset white 50% stroke, shadow `#7FAE12 35% / r14 / y8`.
- **Tab capsule**: white, 8pt inner padding, 48pt items; selected item flexes wide with glyph + label on lime gradient, idle items are 58pt glyph-only in Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 20pt (rows 12–14pt); gap between cards 14pt; gap before a section head 22pt.
- 2-column grid with 14pt gutters on the cover; horizontal rails bleed to the screen edge with 12pt gaps and 156pt cards.
- Scrolling screens reserve 120pt at the bottom for the tab capsule; the detail screen pins a 58pt CTA row over a canvas-coloured fade.

## 6. Data, Media & Interactive States

- **Week bars**: 24pt-wide capsule tracks in Well, 116pt tall; fills in pale lime `#CFE68A`, the peak day in lime gradient with a Lime Soft value bubble above. Zero days show the empty track only.
- **Ring**: 11pt stroke, round cap, amber gradient on Amber Soft track; value 22pt 800 centred with an 11pt goal caption.
- **Trend line**: 3pt Lime Deep smooth curve, area fill Lime 30% → 0%, a white-ringed 16pt end dot; three axis labels in Tertiary, no gridlines.
- **Media**: no photos or remote images. All imagery is figure discs, SF Symbols and Canvas-drawn waves.

## 7. Do's & Don'ts

**Do**
- Keep the canvas a gradient with the staff waves visible near the bottom of every screen.
- Put Lime Ink on lime fills; reserve Lime Deep for lime-coloured text on white.
- Limit each screen to one lime gradient button.

**Don't**
- Don't use white text on lime, or pure black anywhere.
- Don't add borders or grey shadows to cards; lift is green-tinted and soft.
- Don't use photos, illustrated people, or the reference app's name or mark.
- Don't use red/green status colours or system grouped `List` styling.
