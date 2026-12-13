---
version: alpha
name: Apricot Stencil
description: "A sunny, friendly iOS style for a tracing and sketching app: cream-white canvas with an apricot glow in the top-left corner, borderless white cards floating on warm shadows, pure black line-art stencils as the only imagery, and one glossy apricot capsule with a black bold label as the single call to action. Rounded heavy display type gives it a soft, craft-table voice."
colors:
  primary: "#18130D"
  accent: "#FBAF4F"
  light:
    canvas: "#FFFDF8"
    surface: "#FFFFFF"
    apricot: "#FBAF4F"
    apricot-deep: "#F0922B"
    apricot-glow: "#FFD08A"
    wash: "#FFE7C6"
    wash-soft: "#FFF3E0"
    well: "#F6F1E8"
    hairline: "#EFE9DE"
    ink: "#18130D"
    text: "#3A332A"
    secondary: "#8C857B"
    tertiary: "#B9B2A7"
  dark:
    canvas: "#17130E"
    surface: "#231E17"
    apricot: "#FBAF4F"
    apricot-deep: "#FFB95E"
    apricot-glow: "#FFD08A"
    wash: "#4A3518"
    wash-soft: "#33271A"
    well: "#2E2820"
    hairline: "#3A332A"
    ink: "#FBF6EC"
    text: "#E4DCCE"
    secondary: "#A39A8C"
    tertiary: "#6E665B"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 42px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.9px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 52px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.6px }
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  hero: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  cta: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.3px }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 28px
  template-card: 30px
  card: 32px
  art-card: 36px
  cta: 9999px
  chip: 9999px
spacing:
  margin: 16px
  text-margin: 22px
  card-padding: 20px
  card-gap: 14px
  section-gap: 26px
  cta-height: 62px
  tab-height: 62px
---

# Design System: Apricot Stencil (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **limn**, an AR tracing app.

## 1. Visual Theme & Atmosphere

Apricot Stencil feels like a clean sheet of drawing paper under a warm desk lamp. The canvas is cream-white (`#FFFDF8`), and a soft apricot radial glow leaks in from the top-left corner on every screen — the lamp. Everything else is white cards with no borders, lifted by a warm brown-tinted shadow, never a grey one.

The imagery is the product: **black line-art stencils**. Round-capped ink strokes on pure white, with no fills, no gradients and no photography inside a template card. Because the art is monochrome, the single colour in the system — apricot — reads loud and clear wherever it appears.

The signature move is **the glossy apricot capsule**: a full-width pill, 62–66pt tall, apricot `#FBAF4F` with a diagonal lighter sheen (`#FFD08A`) crossing its right third, a black bold label and an apricot glow shadow underneath. There is exactly one per screen. Supporting touches: **brush-swipe corners** on the hero card and a **dotted ghost line** for untraced strokes.

**Key Characteristics:**
- Cream canvas `#FFFDF8` with a top-left apricot radial glow (`#FFD08A` 62% → clear, 460pt radius)
- Black line-art stencils: 2.4–3.6pt strokes, round caps and joins, no fill
- One glossy apricot capsule CTA per screen, black 19pt bold label, apricot glow shadow
- Rounded heavy (SF Pro Rounded 800) for display titles, figures and the lowercase wordmark
- Classic full-width white tab bar with a 0.5pt hairline; selected item is ink, others tertiary

## 2. Color Palette & Roles

### Ink
- **Ink** `#18130D`: line art, headlines, CTA labels, selected tab, icons. A warm near-black, never `#000`.
- **Secondary** `#8C857B`: metadata, "See All", units.

### Surfaces
- **Canvas** `#FFFDF8` — the only screen background.
- **Surface** `#FFFFFF` — cards, heart badges, circular nav buttons, tab bar, slider knob.
- **Well** `#F6F1E8` — tracks (ring, slider, skill bars), empty-day bars, off toggle chips.
- **Hairline** `#EFE9DE` (0.5pt) — tab bar top edge and row separators only. Cards never have borders.

### Apricot ramp
- **Apricot** `#FBAF4F`: CTA fill, today's bar, AR corner brackets, current-step ring.
- **Apricot Deep** `#F0922B`: wordmark, small glyphs, filled heart, chevrons, deltas. Use for anything small that must hold contrast on white.
- **Apricot Glow** `#FFD08A`: CTA sheen band, gradient starts, canvas glow.
- **Wash** `#FFE7C6` / **Wash Soft** `#FFF3E0`: past-day bars, on-state chips, status pills, thumbnail backgrounds.

Contrast: Ink on Apricot 9.6:1 (CTA labels are always ink, never white); Ink on Canvas 17.6:1; Apricot Deep is for glyphs and short numerals of 12pt semibold or larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 42pt | 800 | −1.2 | Onboarding headline, one line |
| Title | SF Pro Rounded | 32pt | 800 | −0.9 | Screen title, template name |
| Figure | SF Pro Rounded | 52 / 34pt | 800 | −1.6 / −0.8 | Stat numerals; unit in SF Pro 14–17 semibold secondary |
| Wordmark | SF Pro Rounded | 27pt | 800 | −0.6 | Lowercase product name in Apricot Deep |
| Hero | SF Pro | 25pt | 700 | −0.6 | Hero card statement, two lines |
| Section | SF Pro | 21 / 19pt | 700 | −0.4 | Category heads with a filled glyph; card heads |
| CTA | SF Pro | 19pt | 700 | −0.3 | Capsule label, ink |
| Body | SF Pro | 16.5pt | 400 | 0 | Onboarding copy, centred, line spacing +3 |
| Meta | SF Pro | 12.5–13.5pt | 400 | 0 | "Easy · 6 min", dates |

Principles: rounded heavy is reserved for the big friendly moments (titles, numbers, wordmark); everything functional is plain SF Pro. Sentence case throughout, no all-caps. Numerals in rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Glossy capsule CTA**: full capsule, 62pt (66pt on onboarding). Fill is a top-left → bottom-right gradient: apricot to 52%, glow at 68%, apricot again from 84%. Shadow `apricot 42% / r16 / y8`. Optional leading glyph (21pt bold, e.g. `plus.circle.fill`) or a trailing chevron pinned 24pt from the right edge.
- **Template card**: 158×158 white square, 30pt radius, art inset 26pt, heart badge 11pt from the top-right. Name (15 semibold) and meta (12.5 secondary) sit below the card on the canvas, 6pt indented.
- **Hero card**: 32pt radius, 18pt side padding, 30pt top. Statement left, a 104×72 photo thumbnail (20pt radius, 2.5pt white keyline) right, CTA beneath. Brush-swipe corners top-left (−28°) and top-right (34°). Each swipe is three overlapping apricot strokes with no white gaps between them.
- **Heart badge**: white circle with shadow `ink 10% / r5 / y2`; outline heart in ink, filled heart in Apricot Deep.
- **AR art card**: 36pt radius, 306pt tall, a 210pt Wash Soft circle offset behind the art, rounded corner brackets in Apricot (3.5pt, 26pt arms) inset 20pt.
- **Tab bar**: full-width white, 0.5pt hairline on top, four items, 22pt glyphs with 11pt labels.

## 5. Layout, Spacing & Rhythm

- Cards sit 16pt from the screen edge; loose text (titles, section heads) sits at 22pt, so text optically aligns with card content rather than card edges.
- Card padding 18–20pt; gap between stacked cards 14pt; section head to previous block 24–28pt; head to its row 14pt.
- Horizontal rows scroll edge to edge with 20pt leading inset and 14pt gaps, always showing a cropped third card as a scroll cue.
- A detail screen pins its CTA above the home indicator over a canvas fade; other screens end in the tab bar.

## 6. Data, Media & Interactive States

- **Trace progress**: the stencil's full path renders as a dotted ink ghost (15% opacity, round dots), and the traced portion is drawn solid on top via path trim. Progress is always paired with a text pill ("62% traced").
- **Ring**: 10pt stroke, Well track, Apricot Glow → Apricot Deep gradient, round cap, rounded bold percentage centred.
- **Day bars**: 26pt-wide capsules, height 2.6pt per minute. Past days Wash, today Apricot with bold ink labels, empty days an 8pt Well pill. Value labels sit above each bar.
- **Step cards**: 104pt white squares showing the stencil trimmed to that step. Done = Apricot Deep check badge; current = 2.5pt Apricot ring and an "Up next" caption; locked = plain.
- **Pressed**: scale to 0.97; no colour change. Deltas are never red or green.

## 7. Do's & Don'ts

**Do**
- Keep stencil art pure black line on white; let apricot be the only colour around it.
- Use exactly one glossy capsule per screen, always with an ink label.
- Show untraced strokes as dotted ghosts so progress reads without numbers.
- Use Apricot Deep, not Apricot, for small glyphs and numerals on white.

**Don't**
- Don't put white text on apricot; contrast fails and the look turns generic.
- Don't add borders or hairlines to cards; elevation comes from shadow alone.
- Don't introduce a second hue for categories, status or charts.
- Don't fill or colour the line art inside template cards.
