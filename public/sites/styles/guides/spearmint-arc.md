---
version: alpha
name: Spearmint Arc
description: "A dark, instrument-bench iOS style: green-black canvas with a faint engineering grid, heavy white grotesque headlines that turn spearmint for exactly one phrase, a segmented cents arc with a fading radial needle as the recurring data motif, one warm Canvas-drawn wooden headstock as the only non-green object, and a left-to-right mint gradient capsule for the single primary action."
colors:
  primary: "#5FD49B"
  accent: "#F4C152"
  dark:
    canvas: "#0E1110"
    surface: "#191D1C"
    raised: "#242928"
    segment: "#363C3A"
    segment-center: "#4A514F"
    hairline: "#2C3230"
    ink: "#FFFFFF"
    text: "#E4E8E6"
    secondary: "#98A19D"
    tertiary: "#5E6663"
    mint: "#5FD49B"
    mint-deep: "#3BA877"
    mint-wash: "#15291F"
    on-mint: "#0B1F15"
    amber: "#F4C152"
    wood-light: "#C9752F"
    wood-dark: "#8E4319"
    cream: "#F2DCB8"
    steel: "#C9CCC6"
typography:
  display: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.5px }
  hero-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.7px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  note: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  cta: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.7px }
  gauge-label: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
  tab-number: { fontFamily: SF Mono, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  badge: 6px
  outline-pill: 10px
  art: 12px
  tile: 16px
  card-small: 18px
  card: 22px
  hero: 24px
  capsule: 9999px
spacing:
  margin: 18px
  card-padding: 16px
  card-gap: 12px
  section-gap: 30px
  gauge-stroke: 11px
  grid-step: 30px
  cta-height: 58px
  dock-height: 66px
---

# Design System: Spearmint Arc (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Stillpitch**, a fictional guitar tuner and tab library.

## 1. Visual Theme & Atmosphere

Spearmint Arc looks like a luthier's bench at night: almost everything is a green-leaning black (`#0E1110`), and the only light in the room is one cool spearmint LED (`#5FD49B`). A faint 30pt engineering grid (white at 3.5%) fades in across the lower two-thirds of every screen.

The signature is the **cents arc**: an 80° sweep cut into nine butt-capped grey segments with tick labels from −20 to +20, a white triangle riding above it, and a 3pt needle that drops radially from the arc and dissolves into nothing. Whichever segment the needle sits in turns mint. The same arc reappears on the stats screen as the weekly average drift — it is the brand's one chart shape.

A Canvas-drawn **wooden headstock** (burnt orange to walnut, cream binding, steel posts) rises from the bottom of the tuner — the only warm object in a cool, flat system. Headlines are heavy white SF Pro with **exactly one phrase recoloured mint**. Selection is never a tint: it is a **black tile with a 1pt mint outline**.

**Key Characteristics:**
- Green-black canvas `#0E1110` with a 30pt hairline grid, masked to fade in from 28% → 62% of screen height
- Segmented cents arc: 9 segments, 11pt stroke, 0.9° gaps, mint on the active segment, radial needle fading mint → clear
- One spearmint accent `#5FD49B`; amber `#F4C152` only for stars and out-of-tolerance values
- Two-line bold headline with a single mint phrase; no nav bars, no large titles
- Primary CTA: 58pt capsule, horizontal gradient `#3BA877 → #62D69D`, soft mint glow
- Selected state: black fill + 1pt mint stroke (tuning card, meta chip, current chord)

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0E1110` — the only background; never pure black except inside selected tiles.
- **Surface** `#191D1C` — cards, stat tiles, chart containers.
- **Segment** `#363C3A` / **Segment-center** `#4A514F` — arc segments, inactive bars, staff bar lines.

### Text
- **Ink** `#FFFFFF` — headlines, figures, titles.
- **Text** `#E4E8E6` — values, fret numbers ahead of the playhead.
- **Secondary** `#98A19D` — artists, units, gauge labels, captions.

### Accent discipline
- **Mint** `#5FD49B` — the one highlighted headline phrase, active segment and needle, the active string, played fret numbers, progress, trailing section links, selected outlines.
- **Amber** `#F4C152` — rating stars and drift beyond ±4 cents. Never a button.

Contrast: Ink on Canvas 19.0:1; Mint on Canvas 10.3:1; Secondary on Surface 6.4:1; On-mint on Mint 9.3:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 29pt | 700 | −0.5 | Two-line screen headline with one mint phrase |
| Hero title | SF Pro | 32pt | 700 | −0.7 | Song title over artwork |
| Figure | SF Pro | 46pt | 700 | −1.0 | `±2.4` drift; unit in 17pt 500 secondary |
| Note | SF Pro | 40pt | 700 | 0 | Detected pitch; octave in 18pt 600 secondary |
| Section | SF Pro | 20pt | 700 | 0 | Section heads, paired with a 14pt mint link |
| Row title | SF Pro | 17pt | 600 | 0 | Song and tuning names |
| CTA | SF Pro | 18pt | 600 | 0 | Gradient capsule label |
| Body / Meta | SF Pro | 15 / 14pt | 400 | 0 | Artists, captions, lyric line (italic) |

Principles: weight does the hierarchy — 700 for what you read first, 400–500 for the rest. The 11pt 600 eyebrow (+0.7 tracking) is the only all-caps role; fret numbers are SF Mono 13.5pt 600. Every number uses `.monospacedDigit()`; cents use the `¢` sign.

## 4. Component & Surface Craft

- **Cents arc**: centre sits one radius below the top inset; radius = (width/2 − 40) / sin 40°, so the ±20 end labels sit fully inside the frame. Segment bounds `−20, −16, −12, −7, −3, +3, +7, +12, +16, +20`. Labels 28pt outside the arc; white triangle 9–20pt outside; needle 3pt, round cap, 128pt long (78pt in the compact card).
- **Headstock**: single Canvas, 372pt tall, bleeding off the bottom edge. Cream 3pt binding, seven faint grain strokes, six steel posts (24pt, bevel gradient), six strings that run post → nut → off-screen, the active string drawn mint.
- **String buttons**: 44pt circles at 40pt from each edge, aligned to post rows. Idle = Raised + grey letter; tuned = Mint-wash + 1.5pt mint ring; active = solid mint, On-mint letter, 9pt halo at 16%.
- **Cards**: Surface fill, 22pt continuous radius, 16pt padding, no border and no shadow. The one "continue" card earns a 1pt mint outline at 55%.
- **Selected tile**: black fill + 1pt mint stroke; label turns mint.
- **CTA capsule**: 58pt, gradient left → right, shadow `mint 22% / r18 / y8`. The floating bar behind it fades to solid canvas within its top 20%, so scrolled content never shows beside the buttons.
- **Hero artwork**: black scrim 0% at 25% height → 60% at 62% → 85% at the bottom, keeping the title legible over the sound-hole disc.
- **Dock**: floating capsule, 66pt, fill `#1D2221`, 1pt white 7% stroke, shadow `black 50% / r22 / y10`; four items, selected in mint, the rest tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; card gap 12pt; section gap 30pt; section head to content 14pt.
- Headline starts 10–14pt below the status bar — there is no navigation bar on any screen.
- Tuner stack, top to bottom: headline → instrument row (24pt) → arc (206pt) → note readout → headstock pinned to the bottom.

## 6. Data, Media & Interactive States

- **Week bars**: 22pt wide, 7pt radius, 132pt plot scaled to 50 min. Days under goal = Segment; goal met = `#2F5B47`; today = mint vertical gradient with its value above. Goal is a dashed 1pt tertiary line.
- **Drift by string**: diverging 6pt capsule around a 2×14pt white centre tick; within ±4¢ mint, beyond it amber, with the string letter and value recoloured to match.
- **Tab staff**: six 1pt lines, bar lines every four beats, numbers knocked out on a Surface-coloured 14pt box. Numbers behind the playhead are mint; ahead are Text. Playhead is a 2pt mint line fading at both ends.

## 7. Do's & Don'ts

**Do**
- Recolour exactly one phrase per headline in mint, and make it the phrase that carries the meaning.
- Reuse the segmented arc for any tolerance or accuracy reading instead of inventing a ring or donut.
- Mark selection with black fill + mint outline.

**Don't**
- Don't introduce a second accent hue, a red error colour, or mint-tinted card backgrounds.
- Don't add shadows to cards — depth comes from the three-step surface ladder.
- Don't use photographs, system `List`/`Form` styling, or a large-title navigation bar.
