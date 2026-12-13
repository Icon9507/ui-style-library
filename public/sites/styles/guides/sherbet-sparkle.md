---
version: alpha
name: Sherbet Sparkle
description: "A friendly, light iOS style for a calorie and macro diary: a near-white canvas washed with four faint aurora tints, a peach blob that holds a flat ink-outlined illustration and a scatter of gold four-point sparkles, rounded geometric type in charcoal, and big 18pt-radius slab buttons — charcoal for the main action, mist grey for the quiet one."
colors:
  primary: "#2A2A28"
  accent: "#6B6FE0"
  light:
    canvas: "#FCFBFA"
    surface: "#FFFFFF"
    mist: "#EEF0F3"
    slate: "#C9CDD6"
    hairline: "#DCDCDE"
    ink: "#2A2A28"
    text: "#3A3A38"
    secondary: "#77777A"
    tertiary: "#A9ABB0"
    indigo: "#6B6FE0"
    tangerine: "#F26A3D"
    gold: "#F0A020"
    leaf: "#58B881"
    panel-peach: "#FFE3C4"
    panel-peach-deep: "#FBCFA0"
    panel-blush: "#F4E3E2"
    panel-fog: "#DDE0E3"
    panel-mint: "#DDF0E4"
    panel-lilac: "#E9E3F7"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  panel-figure: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.4px }
  button: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 500, lineHeight: 1.0 }
  panel-label: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 500, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
rounded:
  segment: 9999px
  chip: 10px
  bar: 10px
  picker: 16px
  slab: 18px
  panel: 18px
  dock: 22px
  card: 24px
spacing:
  margin: 24px
  card-padding: 18px
  panel-frame: 6px
  panel-padding: 12px
  card-gap: 12px
  section-gap: 16px
  slab-height: 62px
  dock-height: 62px
  segment-gap: 4px
---

# Design System: Sherbet Sparkle (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The showcase product is **Morsel**, a fictional calorie and macro diary.

## 1. Visual Theme & Atmosphere

Sherbet Sparkle is the feeling of a clean kitchen counter in morning light. The canvas is almost white (`#FCFBFA`), but never flat: four very faint radial tints — peach top-left, lilac top-centre, mint bottom-left, periwinkle right — bleed in from the edges like sherbet melting into milk. Working screens run the wash at 70%.

The emotional centre is the **peach blob**: two overlapping tilted ellipses in `#FFE3C4` holding one flat illustration with 3pt charcoal outlines and a tangerine hero colour, surrounded by seven or so **gold four-point sparkles** in mixed sizes.

Type is **SF Pro Rounded in charcoal** (`#2A2A28`, never pure black). Actions are **slabs**: 62pt tall, 18pt continuous radius, full width. Charcoal slab = go; mist slab = the quiet alternative; a white hairline square holds "back".

Content is framed, not floated: the **panel card** is a white hairline frame with its label on top and a tinted inner panel below, like a labelled specimen tray. There are almost no shadows; the 1pt hairline does the separating.

**Key Characteristics:**
- Near-white canvas `#FCFBFA` with four faint aurora radials (peach / lilac / mint / periwinkle)
- Peach blob `#FFE3C4` + flat ink-outlined illustration + scattered gold `#F0A020` four-point sparkles
- SF Pro Rounded everywhere; charcoal `#2A2A28` ink, bold figures with tight negative tracking
- Slab buttons: 62pt tall, 18pt radius; charcoal primary, mist `#EEF0F3` secondary, white hairline square for back
- Panel cards: white 24pt-radius hairline frame, 6pt inset, label on top, 18pt-radius tinted panel inside
- Segmented capsule progress bars: indigo `#6B6FE0` filled, slate `#C9CDD6` empty, 4pt gaps

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#2A2A28`: headlines, figures, primary slab fill, selected tab pill, illustration outlines, trend line.
- **Text** `#3A3A38`: row values and stat lines.
- **Secondary** `#77777A`: units, captions, helper copy, unselected tabs.
- **Tertiary** `#A9ABB0`: axis labels, future days, goal denominators.

### Surfaces
- **Canvas** `#FCFBFA` under the aurora wash — the only page background.
- **Surface** `#FFFFFF`: card frames, chips, dock, back button.
- **Mist** `#EEF0F3`: secondary slab, range picker well, empty meter tracks.
- **Hairline** `#DCDCDE` at 1pt: every frame edge and row divider.

### Panel tints (content backgrounds only)
Blush `#F4E3E2`, fog `#DDE0E3`, mint `#DDF0E4`, lilac `#E9E3F7`, peach `#FFE3C4`. Adjacent panels use different tints; text on tints is Ink.

### Accents
- **Indigo** `#6B6FE0`: progress segments, protein, "today" bar, positive badges.
- **Tangerine** `#F26A3D`: illustration hero colour, fat, over-goal bars, weight delta.
- **Gold** `#F0A020`: sparkles, carbs, the inline "Support →" text link, today's dot.

Contrast: Ink on Canvas 13.9:1; Ink on any panel tint ≥ 10:1; Secondary on Surface 4.6:1. Gold is decorative or large-text only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 34pt | 700 | −0.8 | Lowercase product name on the cover |
| Display | SF Pro Rounded | 36pt | 700 | −0.6 | Cover promise, two centred lines |
| Figure | SF Pro Rounded | 52pt | 700 | −1.5 | Calories left |
| Title | SF Pro Rounded | 30pt | 700 | −0.5 | Screen titles, greeting |
| Panel Figure | SF Pro Rounded | 24–26pt | 700 | −0.4 | Number inside a tinted panel |
| Button | SF Pro Rounded | 19pt | 500 | 0 | Slab labels |
| Panel Label | SF Pro Rounded | 16pt | 500 | 0 | Label on top of a panel card |
| Body | SF Pro Rounded | 15–16pt | 500 | 0 | Ingredient names, links |
| Meta | SF Pro Rounded | 13–14pt | 500 | 0 | Units, times, captions |

Principles: two weights only — bold for what you read first, medium for the rest. Sentence case; no all-caps.

## 4. Component & Surface Craft

- **Slab button**: 62pt tall, 18pt continuous radius, full width, no shadow. Primary = Ink fill + white label; secondary = Mist fill + Ink label. Stacked with a 10pt gap.
- **Back square**: 62×62pt, white, 1pt hairline, 18pt radius, `arrow.left`; sits left of a primary slab with a 10pt gap.
- **Panel card**: white frame, 24pt radius, 1pt hairline, 6pt inner inset. Label row (16pt medium, centred, or leading with a trailing meta) then an 18pt-radius tinted panel. Panel content is anchored bottom-leading (figure + caption) with a glyph top-trailing.
- **Segmented bar**: equal capsules, 5–6pt tall, 4pt gaps; used for onboarding steps and the calorie budget.
- **Dock**: floating white bar, 22pt radius, hairline, shadow `black 6% / r18 / y8`, 40pt side margins. Selected item expands into an Ink pill with glyph + label; others are glyph-only in Secondary.
- **Sparkle**: four quad curves pinched to the centre; sizes 7–20pt, always gold, always in odd-numbered loose clusters.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; cards 12pt apart; sections 16pt apart.
- Working screens: left-aligned title, one hero card, then a grid; bottom inset ≥ 110pt for the dock.
- Detail: segmented step bar pinned at the very top, bottom action row (square + slab) in place of the dock.

## 6. Data, Media & Interactive States

- **Bars**: fully rounded 10pt columns, 10pt gaps. Slate = past days, indigo = today, tangerine = over goal. Goal is a 1pt dashed Ink 35% line with its value at the right edge.
- **Trend line**: 2.5pt Ink stroke with smooth curves; latest point is a 9pt tangerine dot with a white ring.
- **Empty slot**: lilac panel with a 40pt Ink plus tile, a one-line prompt and two small sparkles.
- **Disabled slab**: Slate fill with a white label. **Pressed**: scale 0.98, no colour change.
- **Illustration**: flat fills, 3pt Ink outlines, round joins; no gradients, no photos.

## 7. Do's & Don'ts

**Do**
- Keep the aurora wash barely there; if you notice it first, it is too strong.
- Give every illustration a peach blob and an odd number of sparkles.
- Put labels on top of tinted panels, never inside coloured headers.
- Use the segmented bar for anything with steps or a budget.

**Don't**
- Don't use pure black, drop shadows on cards, or gradients inside components.
- Don't colour buttons — slabs are charcoal, mist or white only.
- Don't introduce a fourth data colour; gold, indigo and tangerine cover everything.
- Don't use system `List`, grouped forms or a standard tab bar.
