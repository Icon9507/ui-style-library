---
version: alpha
name: Petal Glance
description: "A dreamy widget-gallery iOS style: a periwinkle-to-lilac-to-blush wash that melts into a cool off-white canvas, frosted white-glass tiles floating in the haze, sticker-like widgets in cream and rose, rounded bold headlines, and one electric indigo-to-cyan gradient capsule as the only loud action. A butter-yellow offer pill floats above a plain white tab bar."
colors:
  primary: "#2F7BFF"
  accent: "#F4708E"
  light:
    canvas: "#F5F6FB"
    surface: "#FFFFFF"
    well: "#ECEEF6"
    hairline: "#E2E4EE"
    ink: "#24252D"
    secondary: "#6C6F7D"
    tertiary: "#A7AAB8"
    wash-periwinkle: "#A9B2FF"
    wash-lilac: "#CDC6FF"
    wash-blush: "#FFCFE0"
    rose: "#F4708E"
    rose-soft: "#FFE3EA"
    sticker-cream: "#FFF8F4"
    cta-indigo: "#4A3CFF"
    cta-blue: "#2F7BFF"
    cta-cyan: "#1FD6F2"
    mint: "#86D9C6"
    teal: "#4FBFB0"
    butter: "#FFD966"
    honey: "#F7B93B"
  dark:
    canvas: "#14151C"
    surface: "#1E2029"
    well: "#282A35"
    hairline: "#30323E"
    ink: "#F3F4FA"
    secondary: "#A3A6B5"
    tertiary: "#6D7080"
    wash-periwinkle: "#3B4290"
    wash-lilac: "#514A8C"
    wash-blush: "#7A4762"
    rose: "#FF86A1"
    rose-soft: "#4A2531"
    sticker-cream: "#2A2428"
    cta-indigo: "#5A4DFF"
    cta-blue: "#3D86FF"
    cta-cyan: "#2BDCF5"
    mint: "#5FB7A4"
    teal: "#3A9C8F"
    butter: "#E8C255"
    honey: "#D99C28"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.3px }
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  clock: { fontFamily: New York, fontSize: 70px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 28px, fontWeight: 700, lineHeight: 1.0 }
  title: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 700, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 700, lineHeight: 1.0 }
  sticker-label: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  chip: 14px
  frost-tile: 18px
  widget: 20px
  card: 22px
  hero-card: 26px
  sheet: 28px
  stage: 32px
  phone: 42px
  pill: 9999px
spacing:
  margin: 20px
  grid-gap: 12px
  card-padding: 16px
  sheet-padding: 20px
  section-gap: 24px
  chip-height: 42px
  cta-height: 56px
---

# Design System: Petal Glance (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Petal Glance looks like a sticker sheet left on a windowsill at dusk. Every screen opens with **the wash**: a vertical gradient from periwinkle (`#A9B2FF`) through lilac (`#CDC6FF`) and blush (`#FFCFE0`) that dissolves into a cool off-white canvas (`#F5F6FB`) with no seam. It is tall on showcase screens (560pt on the cover) and short on working screens (300–340pt), so the lower half always reads as calm product UI.

Two materials sit on top. In the haze: **frost tiles** — white 32% with a 1pt white rim, holding white glyph widgets like ghosts of a home screen. On the canvas: **solid white cards** lifted by a lavender-tinted shadow, no borders. The heroes are **sticker widgets**: cream bodies, rose type, rose-soft numeral cells, grouped on a translucent tray as if peeled off a phone.

Colour energy is rationed: the page is pastel and the single saturated object is the **indigo → blue → cyan capsule** with a frosted arrow disc.

**Key Characteristics:**
- Periwinkle → lilac → blush wash fading into canvas; never a hard header edge
- Frost tiles: white 32% fill, 1pt white 70% rim, 18pt radius, white glyphs only
- Sticker widgets: cream `#FFF8F4` body, rose `#F4708E` ink, rose-soft cells
- One gradient CTA capsule per screen, 56pt tall, arrow in a 36pt white-28% disc
- White cards with shadow `#5A5FA8 8% / r12 / y6`, no hairline
- Butter → honey offer pill floating above a flat white 5-item tab bar

## 2. Color Palette & Roles

### Wash & surfaces
- **Periwinkle / Lilac / Blush**: background wash only, always in that top-to-bottom order.
- **Canvas** `#F5F6FB` rests under the wash; **Surface** `#FFFFFF` is cards, sheets, tab bar.
- **Well** `#ECEEF6`: segmented and progress tracks. **Hairline** `#E2E4EE` (0.5pt): widget thumbnails only.

### Ink
- **Ink** `#24252D` for headlines and values (never pure black); **Secondary** `#6C6F7D` for subtitles; **Tertiary** `#A7AAB8` for axis labels, idle tabs, footnotes.

### Action & accent
- **CTA gradient** `#4A3CFF → #2F7BFF → #1FD6F2`: the primary button and half the wordmark. Flat **Blue** `#2F7BFF`: selected tab, growth pills, "Free" tag.
- **Rose** `#F4708E`: sticker ink, clock, "today" bar, selected swatch ring. Emotional accent, never a button fill.
- **Butter → Honey**: offer pill and battery-pal face, with deep brown `#3D2C05` text.
- **Mint → Teal** and **lavender** `#B6B0F7 → #D6B8F0`: lock-screen tile fills with white glyphs.

Contrast: Ink on Canvas 14.6:1; Secondary on Surface 5.1:1; white on CTA blue 4.0:1 at 18pt semibold. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 30pt | 700 | Cover headline, screen titles |
| Wordmark | SF Pro Rounded | 27pt | 800 | Lowercase brand, half ink / half gradient |
| Clock | New York | 70pt | 700 | Lock-screen time in rose |
| Title | SF Pro Rounded | 25pt | 700 | Widget name on detail |
| Section | SF Pro Rounded | 19pt | 700 | "Popular Widgets", "Lock Screen" |
| Button | SF Pro Rounded | 18pt | 600 | CTA label, centred |
| Body | SF Pro | 15.5pt | 400 | Cover subtitle, line spacing +3 |
| Chip | SF Pro Rounded | 13.5pt | 700 | Category chips, tinted like the glyph |
| Sticker label | SF Pro Rounded | 10.5pt | 800 | "SUMMER" — the only all-caps text |
| Tab | SF Pro | 10.5pt | 500 | Tab bar labels |

Principles: rounded names, plain explanations. Serif italic is a garnish for hand-written captions (≤12.5pt), never for UI.

## 4. Component & Surface Craft

- **Gradient CTA**: 56pt capsule, centred white label, trailing 36pt disc with bold `arrow.right`; shadow `#2F7BFF 32% / r16 / y10`.
- **Category chip**: 42pt tall, 14pt radius, white 80%; 26pt tinted glyph badge + label in the same tint.
- **Widget shell**: 20pt radius, 0.5pt hairline, shadow `#5A5FA8 10% / r10 / y6`. Small = one square cell; medium = two cells plus the gap.
- **Sticker countdown**: caps label + heart over three equal rose-soft cells with heavy rose numerals and tiny unit captions.
- **Tray**: 7pt padding, white 55%, white rim, shadow `#8A5C8F 22% / r18 / y12`; overlaps the phone's lower third and is wider than it.
- **Score card**: 26pt radius, diagonal `#7C8BFF → #B79BFF → #FF9EC0`, 96pt ring with 10pt white stroke.
- **Option sheet**: white, 28pt radius; size picker is a Well capsule with a white selected capsule.
- **Tab bar**: flat white, five items; selected Blue, rest Tertiary; no top hairline.

## 5. Layout, Spacing & Rhythm

- Margin 20pt; grid gap 12pt; three-column cell = (width − 40 − 24) / 3.
- Section header 24pt below the previous block, content 12pt below the header; cards stack with 12pt gaps.
- Cover order: two ghost rows of frost tiles bleeding off both edges → phone + tray (330pt) → headline → subtitle → 4 page dots → CTA inset 54pt.
- Bottom stack: tab bar, 12pt gap, offer pill inset 40pt per side.

## 6. Data, Media & Interactive States

- **Bars**: 18pt capsules, cyan → blue at 85%; today's bar turns pink → rose with a rose value label and bold weekday.
- **Share rows**: 42pt gradient glyph tile, title + count, 5pt progress capsule reusing the tile's gradient.
- **Imagery**: drawn locally — dune landscape, pale tulips, polaroid frames rotated −5°. No remote images.
- **Selected**: swatch gets a 2pt rose ring and white checkmark; segment gets a white capsule; pager uses an 18pt pill among 6pt dots.

## 7. Do's & Don'ts

**Do**
- Let the wash dissolve fully before dense content begins.
- Keep exactly one gradient CTA per screen, with its arrow disc.
- Use rose for feelings (clock, countdown, today) and blue for actions.
- Put white rims on everything translucent; the rim sells the frost.

**Don't**
- Don't draw hairlines on white cards — shadow only.
- Don't use pure black or neutral grey; tint everything toward lavender.
- Don't add a second saturated gradient beside the CTA.
- Don't use all caps outside sticker labels.
