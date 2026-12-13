---
version: alpha
name: Mirror Shelf
description: "A dark, showroom-quiet iOS style for a comic reader: a pure black stage where saturated poster-like covers stand upright on a gloss floor and fade into their own mirror image. A fanned cover-flow carries the hero moments; everything around it is neutral iOS-dark chrome — heavy white SF headlines, grey copy, charcoal rounded-rect pills, grouped charcoal list cards — with system blue as the single interface accent. The covers supply all the colour; the UI supplies none."
colors:
  primary: "#FFFFFF"
  accent: "#0A84FF"
  dark:
    stage: "#000000"
    surface: "#1C1C1E"
    raised: "#2C2C2E"
    pill: "#333336"
    tabbar: "#0B0B0C"
    hairline: "#FFFFFF1A"
    text: "#FFFFFF"
    body: "#D6D6DB"
    secondary: "#9C9CA3"
    tertiary: "#636368"
    bar-idle: "#58585C"
    issue-red: "#D3222B"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.8px }
  stage-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.12, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 48px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  section: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  stage-body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  row: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.25 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 500, lineHeight: 1.0 }
  cover-title: { fontFamily: SF Pro Compressed, fontSize: 26% of cover width, fontWeight: 900, lineHeight: 1.0 }
rounded:
  cover: 3.5% of width
  bar: 5px
  segment: 9px
  pill: 14px
  list-card: 14px
  tile: 16px
  card: 20px
  circle-button: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  row-height: 50px
  pill-height: 50px
  circle-button: 40px
  shelf-gap: 16px
  section-gap: 28px
  mirror-gap: 1.5px
  tab-height: 56px
---

# Design System: Mirror Shelf (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Foldout**, a DRM-free comic reader and store.

## 1. Visual Theme & Atmosphere

Mirror Shelf feels like a comic shop after closing: the lights are off, and the covers are lit on a black glass counter. 

The signature move is **the mirror stage**. A cover never floats and never sits in a card: it stands upright on an invisible gloss floor, and directly beneath it — after a 1.5pt gap — is its vertically flipped image, fading from about 42% opacity to nothing. In hero moments five covers fan out as a cover-flow: the centre one faces you at full size, neighbours shrink to 87% and 76%, turn 18° and 26° toward the centre, and dim under a black veil.

Everything that is not a cover is deliberately plain iOS-dark: heavy white SF Pro headlines centred under the stage, grey explanatory copy, charcoal rounded-rectangle pills, grouped charcoal list cards with hairlines. **System blue (`#0A84FF`) is the only interface colour** — selected tab, links, the progress bar, today's bar.

**Key Characteristics:**
- Covers at a 1 : 1.52 ratio, 3.5% corner radius, 0.5pt white-14% edge, a dark spine band on the left 9%
- Mirror reflection under every standing cover: flipped copy, 1.5pt gap, opacity 42% → 0 over 16–42% of cover height
- Fanned cover-flow of 5: scale 1 / 0.87 / 0.76, Y-rotation 0° / 18° / 26°, black veil 0 / 26% / 48%
- Heavy (800) white SF Pro headlines, tight tracking, centred on stage screens and left-aligned on list screens
- Charcoal pills `#333336`, 14pt continuous radius, 50pt tall, white medium label — never capsules
- Grouped list cards `#1C1C1E`, 14pt radius, 50pt rows, hairlines inset to the label
- One accent: system blue; one solid white pill allowed per screen for the primary read action

## 2. Color Palette & Roles

### Stage & surfaces
- **Stage** `#000000`: every screen background. The reflection only works on true black.
- **Surface** `#1C1C1E`: grouped list cards, stat cards, the continue-reading card, segmented track.
- **Pill** `#333336`: buttons, progress track, square icon buttons.
- **Hairline** white 10%, 0.5pt: row separators, tab bar top edge, fact dividers.

### Type
- **Text** `#FFFFFF`: headlines, row labels, figures.
- **Body** `#D6D6DB`: long-form synopsis only.
- **Secondary** `#9C9CA3`: stage copy, metadata, row values, list glyphs.
- **Tertiary** `#636368`: unselected tabs, chevrons, counters, idle bar labels.

### Accent discipline
- **Blue** `#0A84FF`: selected tab, text links ("See All", creator names), section chevrons, progress fill, today's bar, the delta chip (blue on blue 16%). Never a button fill.
- **White solid pill**: black label on `#FFFFFF`, used once — the primary "Continue" action on a detail screen.
- **Issue red** `#D3222B`: lives only inside cover art as the issue-number block.
- **Cover palettes** are content, not UI. Each cover takes two flat saturated colours plus one ink. Charts must not borrow them: data series step from blue through blue-grey to greys.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 800 | −0.8 | Left-aligned screen titles |
| Stage Title | SF Pro | 30pt | 800 | −0.6 | Centred two-line headline under the cover-flow |
| Figure | SF Pro | 48pt | 800 | −1.2 | Hero stat, monospaced digits |
| Section | SF Pro | 22pt | 700 | 0 | Group heads with a blue chevron or link |
| Stage Body | SF Pro | 17pt | 400 | 0 | Centred grey copy, 3–4 lines |
| Row / Pill | SF Pro | 17pt | 400 / 500 | 0 | List rows, button labels |
| Body | SF Pro | 16pt | 400 | 0 | Synopsis, +4 line spacing |
| Meta | SF Pro | 13pt | 500–600 | 0 | Eyebrows, progress captions, card labels |
| Cover Title | SF Pro Compressed | 26% of width | 900 | 0 | Mastheads on covers, hard 1.2% offset shadow |

Principles: one family, two voices — weight 800 for anything you would shout, 400 for anything you would explain. Sentence case in the UI; all-caps is reserved for type printed *on* covers. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Standing cover (MirrorCover)**: cover, 1.5pt gap, flipped copy clipped to its top slice and masked by a top-to-bottom gradient (42% → 15% at 45% → 0). Reflection depth: 42% of cover height on the hero stage, 26–34% on detail and small shelves, 16% in feed rows where text follows.
- **Cover-flow**: five standing covers in a z-stack, centre 204pt wide. Offsets ±52% and ±86% of the centre width; side covers are dropped so all bases share one floor line.
- **Cover art**: flat Canvas illustration (planet, sunburst, waves, skyline, eye, cat, halftone bolt, ridges).
- **Pill button**: `#333336`, 14pt continuous radius, 50pt tall, 17pt medium white label.
- **Continue card**: surface, 20pt radius, 16pt padding; 96pt cover left (no reflection inside cards), blue eyebrow, heavy title, 4pt blue progress on a pill-grey track, 36pt inline "Resume" pill.
- **Grouped list**: surface, 14pt radius, 50pt rows; 30pt glyph column in secondary grey, label, right-aligned count, tertiary chevron; hairline inset 60pt.
- **Tab bar**: near-black `#0B0B0C` 96%, 0.5pt hairline on top, five items, 21pt filled glyphs with 10pt labels; selected blue, others tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 16–18pt; shelf gap 16pt; section gap 28–30pt.
- Stage screens split vertically: top 55% is the cover-flow and its reflection, bottom 45% is headline, copy and one pill. Nothing overlaps the reflection except its own fade.
- Detail screens centre a single 176pt standing cover with a blurred glow of its second cover colour (30% opacity, 70pt blur) behind it — the only place colour leaves a cover.

## 6. Data, Media & Interactive States

- **Bars**: 22pt wide, 5pt radius, max 112pt tall. Today is blue; past days `#58585C`; future days are 6pt stubs in `#2C2C2E` with an en dash label. Values sit above each bar in 11pt.
- **Composition bar**: 10pt tall, 2pt gaps, 3pt radius, ordered blue → blue-grey → grey → dark grey, with a two-column legend grid (7pt dot, 13pt label, right-aligned bold percentage) so no genre name ever truncates.
- **Progress**: 4pt capsule, blue on pill-grey, caption row "Page 14 of 32 · 9 min left".

## 7. Do's & Don'ts

**Do**
- Stand covers on the floor: every free-standing cover gets its reflection.
- Let covers carry the colour; keep chrome to black, charcoal, white and blue.

**Don't**
- Don't put a reflection inside a card, or text on top of the bright part of one.
- Don't use capsule buttons or tinted button fills; pills are charcoal rounded rects.
- Don't tint the stage, add vignettes, or use dark grey instead of true black.
