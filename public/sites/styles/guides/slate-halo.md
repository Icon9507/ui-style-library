---
version: alpha
name: Slate Halo
description: "A dark-led instrument style: night-slate canvas opened by a petrol dawn wash, charcoal glass cards with a cool top lift, and a slender high-contrast serif figure sitting under twin hairline arcs. Colour never fills anything — steel, sage and clay only name a state as a word, a hairline or a faint left-edge bleed, and exactly one serif sentence per screen says what the numbers mean."
colors:
  primary: "#F4F3F1"
  accent: "#6FB4D4"
  light:
    canvas: "#F4F2ED"
    surface: "#FBFAF7"
    glass: "#ECEAE5"
    wash-top: "#BFDCE8"
    hairline: "#1B1A1E12"
    keyline: "#1B1A1E0D"
    ink: "#1B1A1E"
    secondary: "#6A696F"
    tertiary: "#96959B"
    state-optimal: "#2F7FA3"
    state-good: "#2F8A71"
    state-care: "#B0664E"
    best: "#B8963F"
  dark:
    canvas: "#18171C"
    surface: "#212025"
    surface-lift: "#272B31"
    glass: "#2C2B2F"
    wash-top: "#1A749D"
    wash-mid: "#1F4D63"
    hairline: "#FFFFFF12"
    keyline: "#FFFFFF0D"
    glass-rim-top: "#FFFFFF33"
    glass-rim-bottom: "#FFFFFF0D"
    ink: "#F4F3F1"
    secondary: "#A9A8AD"
    tertiary: "#86858B"
    state-optimal: "#6FB4D4"
    state-good: "#62B9A1"
    state-care: "#D3947F"
    best: "#D2B56B"
typography:
  hero-figure: { fontFamily: Didot, fontSize: 84px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -1.5px }
  card-figure: { fontFamily: Didot, fontSize: 50px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -0.8px }
  sentence: { fontFamily: Didot, fontSize: 34px, fontWeight: 400, lineHeight: 1.15, letterSpacing: -0.3px }
  sentence-long: { fontFamily: Didot, fontSize: 31px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.2px }
  orb-figure: { fontFamily: Didot, fontSize: 22px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.2px }
  card-value: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.2px }
  title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.3, letterSpacing: 0px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.45, letterSpacing: 0px }
  state-word: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  state-label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.76px }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  pill-label: 4px
  row: 16px
  card: 22px
  panel: 22px
  button: 9999px
  tab-capsule: 9999px
  orb: 9999px
spacing:
  margin: 16px
  card-padding: 14px
  card-gap: 10px
  row-gap: 8px
  section-gap: 24px
  button-height: 44px
  orb-size: 50px
  tab-height: 62px
---

# Design System: Slate Halo (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Slate Halo reads like a fine instrument on a night windowsill. The page is night slate `#18171C`; the lead screen opens with a petrol dawn wash (`#1A749D` → `#1F4D63`) dissolving into slate by mid-screen. Everything else is charcoal glass: cards `#212025` with a cool top lift (`#272B31`) and a white 5% keyline.

The signature anchor is **the twin arc**: a 4pt white arc with a 1.5pt steel companion inside, dot ticks outside, a slender serif figure beneath or within. Small pictures are drawn, never filled.

Colour is vocabulary, not decoration: steel, sage and clay appear only as a state word, hairline, or 20% left-edge tint. Each screen gets exactly **one serif sentence** turning numbers into a verdict.

**Key Characteristics:**
- Dark-led primary mode `#18171C`; light (bone `#F4F2ED`) is a mapped secondary
- Petrol dawn wash on the lead screen only
- Cards `#212025` r22, white 5% keyline, top lift `#272B31`; no shadows
- Twin arc: 4pt white + 1.5pt steel `#6FB4D4` inner, dot ticks, 84pt serif figure
- Serif for figures + one sentence; SF Pro Regular/Medium for the rest
- State colour only as word / hairline / left-edge tint
- Glass controls `#2C2B2F`, white 20% → 5% rim; 44pt circles and capsules
- Floating 62pt glass tab capsule + separate 50pt `+` orb
- One 6pt gold dot `#D2B56B` may mark a personal best

## 2. Color Palette & Roles

### Ink
- **Ink** `#F4F3F1`: figures, sentence, titles, values, selected tab. 16.5:1 on canvas.
- **Secondary** `#A9A8AD`: body, card titles, units, legends. 8.0:1.
- **Tertiary** `#86858B`: axis, unselected tabs, scale ends. 5.0:1 — metadata only.
- **Hairline** white 7%: row separators, gridlines, bar tracks.

### Surfaces
- **Canvas** `#18171C` — every screen; lead screen adds the wash.
- **Surface** `#212025` — cards, panels; lift `#272B31` over the top 40%.
- **Glass** `#2C2B2F` — buttons, tab bar, orbs; 0.75pt rim white 20% → 5%.
- **Keyline** white 5%, 0.75pt — every card and row.
- Light: tokens in front matter; state hues deepened to keep ≥4.5:1.

### Accent discipline
- **Steel** `#6FB4D4` optimal / thriving, inner arc: 7.9:1 on surface.
- **Sage** `#62B9A1` good / steady: 7.6:1.
- **Clay** `#D3947F` needs care: 6.9:1.
- **Gold** `#D2B56B`: one 6pt personal-best dot per screen.
- Row tint: hue 20% → 0% over the left 60%. Never a solid fill.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | Didot | 84pt | 400 | −1.5 | Arc / ring score |
| Card Figure | Didot | 50pt | 400 | −0.8 | Card figure; unit SF 12 |
| Sentence | Didot | 34pt | 400 | −0.3 | Centred verdict |
| Sentence Long | Didot | 31pt | 400 | −0.2 | Two-line verdict |
| Orb Figure | Didot | 22pt | 400 | 0 | Orb metrics |
| Section | SF Pro | 20pt | 400 | −0.2 | Group head + glyph |
| Card Value | SF Pro | 20pt | 400 | −0.2 | Word values |
| Title | SF Pro | 15pt | 500 | 0 | Nav / card / row title |
| Body | SF Pro | 15pt | 400 | 0 | Paragraph, ≤3 lines |
| State Word | SF Pro | 14pt | 400 | 0 | State in hue |
| State Label | SF Pro | 11pt | 500 | +16% | Capitals |
| Meta | SF Pro | 12pt | 400 | 0 | Legend, axis |
| Tab | SF Pro | 10pt | 500 | 0 | Tab labels |

Principles: serif only for figures and the sentence. Sans Regular/Medium only, never Bold. Sans numerals `.monospacedDigit()`. Chinese: PingFang SC Light for the sentence, Regular elsewhere; figures stay serif. Capitals only on state labels.

## 4. Component & Surface Craft

- **Twin-arc hero**: 300pt arc over ~150°, 4pt white round cap; 1.5pt steel arc 10pt inside; 0.5pt polar grid white 6%; 3pt dot ticks outside. 84pt figure below, then state label, then Today / 7-day legend.
- **Detail ring**: 150pt, 4pt white progress + 1.5pt steel inner track; figure inside, sage state label beneath.
- **Metric orbs**: 4 × 50pt glass circles; glyph over 22pt serif number; 12pt caption below.
- **Metric card**: ≈179×145pt, r22, 14pt padding. Title 15/500 secondary + chevron; state word 4pt below; serif figure bottom-left; sparkline bottom-right.
- **Illustration card**: same frame; hairline drawing bleeds to the edge; value bottom-left in Card Value.
- **State row**: 52pt, r16, glass + left-edge tint; 36pt orb glyph, title + state label, tertiary chevron.
- **List panel**: r22; 57pt rows, title / state word, 2pt bar + meta.
- **Buttons**: glass capsules 44pt, 18pt h-padding, 15/500 ink, optional `+`; icon buttons 44pt circles; paired icons share a 70×44 capsule.
- **Nav bar**: centred 15/500 title, 44pt glass circles.
- **Tab bar**: floating 62pt glass capsule, 12pt gap to a 50pt `+` orb; 3 items; selected = filled glyph + ink, others tertiary.
- **Segment**: text tabs; selected = ink label + 1pt underline.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; card padding 14pt; card gap 10pt; list row gap 8pt; section gap 24pt.
- Hero: orbs 16pt below nav, arc 40pt below, sentence 60pt below legend, body 12pt, button 20pt.
- Bottom inset ≥ 100pt to clear the tab bar.
- One focal object per screen; rhythm on 4pt multiples.

## 6. Data, Media & Interactive States

- **Line chart**: 1pt white polyline, 4pt vertex dots, latest a 9pt hollow ring; dashed min/max hairlines with tertiary labels; weekday axis tertiary, today ink 500. No fill.
- **Sparklines**: 1pt secondary, 4pt white endpoint.
- **Bars**: 2pt, ink on white 10% track.
- **Strands**: 6pt ribbons, hue 35%, 8pt blur, 32pt glass bead.
- **Empty**: Card Value in secondary, illustration at 50%.
- **Selected**: ink label + filled glyph or 1pt underline; never a coloured fill.
- **Pressed**: white 8% overlay, scale 0.97.

## 7. Do's & Don'ts

**Do**
- Make the twin arc or ring the single focal object.
- Write one serif sentence per screen stating the verdict.
- Draw pictures from 0.7–1.5pt hairlines and one lit rim.
- Name state with colour as a word, hairline, or 20% left-edge tint only.
- Keep controls as glass circles and capsules with gradient rims.

**Don't**
- Never use filled colour blocks or coloured buttons.
- Never use bold weights; Regular and Medium only.
- Never draw thick rings; the 4pt lead stroke is the maximum.
- Never set two serif sentences on one screen.
- Never use saturated charts or drop shadows; depth is haze and line weight.
- Never put white cards in the dark appearance.
- Don't let the petrol wash or gold dot appear more than once per screen.
