---
version: alpha
name: Scallop Aura
description: "A joyful, soft-edged iOS style for self-discovery apps: concentric scalloped rings in saturated candy gradients (teal, amber, pink, cherry) blooming around an off-white scalloped core, floating on a pastel sky-to-lilac aurora. Type is heavy rounded black ink; actions are solid near-black rounded rectangles. Colour lives only in the blooms and data fills — chrome stays ink, paper and white."
colors:
  primary: "#151515"
  accent: "#EE1740"
  light:
    canvas: "#F6F5F2"
    paper: "#F2F2F0"
    surface: "#FFFFFF"
    well: "#ECEBE7"
    hairline: "#E7E5E1"
    ink: "#151515"
    secondary: "#6B6A70"
    tertiary: "#A5A4AB"
    teal: "#27C4CC"
    mint: "#A8F0BC"
    sky: "#BFE4FF"
    amber: "#FFA216"
    peach: "#FFB58A"
    coral: "#FF6A5C"
    cherry: "#EE1740"
    pink: "#FF8BDD"
    lilac: "#F7C6FF"
    violet: "#C9A2FF"
    lemon: "#FFE066"
  dark:
    canvas: "#121114"
    paper: "#1D1C20"
    surface: "#1F1E23"
    well: "#2A292F"
    hairline: "#33323A"
    ink: "#F4F3F0"
    secondary: "#A09FA8"
    tertiary: "#6D6C75"
    teal: "#27C4CC"
    mint: "#7FD99A"
    sky: "#5FA8E0"
    amber: "#FFA216"
    peach: "#F29A6B"
    coral: "#FF6A5C"
    cherry: "#F0294F"
    pink: "#F56FD0"
    lilac: "#C99AE0"
    violet: "#9C78E6"
    lemon: "#F2CF4A"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 66px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -3px }
  display: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.2px }
  hero: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  section: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.15 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  button: 22px
  row: 26px
  card: 30px
  hero: 34px
  sheet: 40px
  chip: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  row-gap: 12px
  card-gap: 14px
  section-gap: 28px
  button-height: 64px
  tab-height: 64px
  scallop-lobes: 10
  scallop-depth: 4.5%
---

# Design System: Scallop Aura (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is **mellow**, a five-minute-a-day self-discovery journal.

## 1. Visual Theme & Atmosphere

Scallop Aura feels like a sticker sheet that learned to breathe. The hero object is **the bloom**: four or five concentric rings whose edges are not circles but soft scallops — a sine wobble of about ten lobes — each filled with a two- or three-stop saturated gradient, nested around an off-white scalloped core (`#F2F2F0`). The rings are phase-shifted against one another, so their waves never line up and the whole thing reads as hand-cut paper layers rather than a target.

Behind the bloom is an **aurora**: sky blue (`#BFE4FF`) at the top melting into lilac at the bottom, with heavily blurred mint, lemon and violet glows. Inner screens calm down to a warm paper canvas (`#F6F5F2`) with a faint haze behind the header.

Everything that is not a bloom is deliberately plain: one near-black ink, one solid ink button, pure white cards. *Colour is feeling, ink is structure.*

**Key Characteristics:**
- Concentric scalloped rings (10 lobes, 4.5% depth, phase-shifted per ring) in candy gradients
- Off-white scalloped core `#F2F2F0` that holds the wordmark, a score, or a glyph
- Pastel aurora background on cover and hero areas; warm paper `#F6F5F2` elsewhere
- Heavy rounded display type, ink only, tracking −1 to −3
- Solid ink CTA: 64–66pt tall, 22pt continuous radius, white 17pt semibold label
- White cards at 26–34pt radius, near-invisible shadow, no borders
- Mini blooms (50–60pt) as avatars, mood chips and list badges
- Floating white tab capsule; the selected tab expands into an ink pill

## 2. Color Palette & Roles

### Ink & structure
- **Ink** `#151515`: all headlines, the wordmark, CTA fill, selected tab and segment, glyphs inside cores.
- **Secondary** `#6B6A70`: dates, meta lines, body paragraphs on white.
- **Tertiary** `#A5A4AB`: non-peak data labels only.

### Surfaces
- **Canvas** `#F6F5F2` — inner-screen background.
- **Paper** `#F2F2F0` — bloom cores; slightly cooler than canvas so the core reads as an object.
- **Surface** `#FFFFFF` — cards, rows, tab capsule, the detail sheet.
- **Well** `#ECEBE7` — bar tracks, duration chips, secondary square button.

### Bloom colours (content only)
Rings are always gradients built from adjacent candy pairs: **teal → mint → sky**, **amber → peach → coral**, **lilac → pink**, **cherry → coral → pink**, plus **violet** and **lemon** for alternates. The warmest ring (cherry) sits closest to the core; the coolest (teal/violet) sits outermost and dissolves into the aurora.

### Accent discipline
- Candy colour never fills a button and never colours text.
- Tinted chips: candy colour at ~70% with an ink label (lemon streak, mint delta, lilac category).
- One peak element per chart takes cherry → pink; the rest stay peach → lilac.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 66pt | 800 | −3 | Lowercase product name in the cover core |
| Display | SF Pro Rounded | 34–38pt | 800 | −1.2 to −1.6 | Screen titles, result name |
| Figure | SF Pro Rounded | 32–46pt | 800 | −1 to −2 | Scores inside cores, tile numerals |
| Section | SF Pro Rounded | 22pt | 700 | 0 | "Quick mood", "Picked for you" |
| Row title | SF Pro | 16.5pt | 600 | 0 | List rows |
| Button | SF Pro | 17pt | 600 | 0 | CTA label |
| Body | SF Pro | 15.5pt | 400 | 0 | Result paragraph, 4pt extra leading |
| Chip | SF Pro | 12.5pt | 600 | 0 | Capsule chips, 28pt tall |

Principles: rounded-heavy for emotion, plain SF for information. Sentence case; lowercase wordmark.

## 4. Component & Surface Craft

- **Bloom**: `r(θ) = R · (1 + 0.045 · sin(10θ + φ))`, φ advancing ~1.1 rad per ring. Ring diameters step evenly from 100% to the core scale (32–50%). Each ring carries a faint shadow so layers feel stacked.
- **Ink button**: full-width, 64pt, 22pt continuous radius, optional trailing 14pt bold arrow. Paired secondary is a same-height square in Well with an ink glyph.
- **Hero card**: 34pt radius, sky → lilac fill, bloom bleeding off the right edge, white 75% chip at top, hero text and a compact 46pt ink button at the bottom-left.
- **Practice row**: white, 26pt radius, 14pt padding; 60pt mini bloom with a 12pt ink glyph in its core, title + meta, Well duration chip.
- **Mood chip**: 50pt mini bloom, lobe count rises with mood (6 → 12); selected = 2pt ink ring.
- **Tab capsule**: floating, 28pt side margins, white, shadow `black 10% / r24 / y10`; selected item grows to fill and turns ink with a white label; others are 58pt glyph-only in Secondary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt inside the detail sheet); card padding 20pt; row gap 12pt; card gap 14pt; section gap 26–28pt.
- Cover: bloom centre sits ~42pt above screen centre; core diameter ≈ 83% of screen width; CTA inset 36pt per side with the sign-in line 20pt beneath, on a lilac haze that fades the rings out.

## 6. Data, Media & Interactive States

- **Balance bloom**: a 150pt bloom with the composite score in its core; the four dimensions are read from the labelled bars beside it, which reuse the ring gradients in ring order.
- **Bars**: 8–12pt capsules on a Well track, gradient fill left → right, value in bold ink at the trailing edge.
- **Mood week**: seven scallops on a shared centre line, diameter mapped to the score and every value labelled above; the peak day is cherry → pink with bold labels.
- **Pressed**: scale 0.97 on buttons and rows.
- **Media**: no photography; scallops, gradients and SF Symbols only.

## 7. Do's & Don'ts

**Do**
- Phase-shift every ring so the waves interlock instead of stacking.
- Keep the core off-white and nearly empty; it is the calm centre.
- Let the bloom bleed past its container and clip it.

**Don't**
- Don't use perfect circles for rings, or spiky stars — the wobble is shallow (≤ 8%).
- Don't colour buttons, text or tab icons; chrome is ink, white and paper only.
- Don't add borders to cards or use system `List` / grouped styles.
- Don't show more than one full-size bloom per screen.
