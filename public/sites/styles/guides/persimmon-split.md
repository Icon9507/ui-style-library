---
version: alpha
name: Persimmon Split
description: "A sunny, one-action iOS style for photo tools: a full-bleed warm photo cut by a single white before/after divider, bold rounded headlines where two or three words turn vermilion, white sheets with very large corners on a cool pale-grey canvas, and exactly one vermilion-to-amber gradient capsule per screen. Peach and lavender blurred tiles stand in for anything still empty."
colors:
  primary: "#FF5A2B"
  accent: "#FFB545"
  light:
    canvas: "#EEEEF0"
    surface: "#FFFFFF"
    well: "#F1F1F3"
    wash: "#FBE2DA"
    peach: "#FFE3D8"
    lavender: "#E5DCFA"
    hairline: "#E4E4E8"
    ink: "#14181F"
    text: "#2A2F38"
    secondary: "#7C8089"
    tertiary: "#A9ACB3"
    vermilion: "#FF5A2B"
    amber: "#FFB545"
  dark:
    canvas: "#121316"
    surface: "#1D1F24"
    well: "#26282E"
    wash: "#2A1B17"
    peach: "#4A2A1F"
    lavender: "#352F4D"
    hairline: "#2F3138"
    ink: "#F6F4F2"
    text: "#E3E1DF"
    secondary: "#9C9FA8"
    tertiary: "#6B6E77"
    vermilion: "#FF6A3D"
    amber: "#FFBE5C"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 35px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  sheet-title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.0 }
  subhead: { fontFamily: SF Pro Rounded, fontSize: 18.5px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
rounded:
  tile: 20px
  stat-card: 30px
  sheet: 34px
  paywall-sheet: 44px
  capsule: 9999px
spacing:
  margin: 20px
  sheet-margin: 12px
  sheet-padding: 18px
  tile-gap: 10px
  button-height: 56px
  divider-width: 2px
  handle: 22px
---

# Design System: Persimmon Split (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Sunpeel**, a fictional one-tap photo enhancer.

## 1. Visual Theme & Atmosphere

Persimmon Split looks like late-afternoon sun through a window: everything photographic is warm and backlit, everything interface is clean white on a cool pale grey (`#EEEEF0`). The photo glows; the chrome stays out of its way.

The signature is **the split**. A photo runs edge to edge and a 2pt white vertical line cuts it: left of the line the image is soft and washed, right of it the same image is crisp. A 22pt white knob with double chevrons rides the line — the divider is the pitch.

Headlines are **bold rounded sans in near-black with a short phrase switched to vermilion** (`#FF5A2B`); colour is the only emphasis device. Every screen ends in one full-width capsule filled with a vermilion → amber gradient. Empty content is never grey: it becomes a blurred **peach-lavender bloom tile**.

**Key Characteristics:**
- Full-bleed warm photo with a 2pt white before/after divider and 22pt knob
- Rounded bold headlines, ink `#14181F`, with a vermilion `#FF5A2B` phrase
- One gradient capsule CTA per screen (`#FF5A2B → #FF8A3A → #FFB545`), 56pt tall
- White sheets with 30–44pt continuous corners on canvas `#EEEEF0`; no borders
- Lower-case chrome labels: `recent`, `favorites`, `compare`
- Frosted white chips on photos; outlined vermilion check rings in lists
- Peach `#FFE3D8` as the quiet tint: membership pill, inactive bars, ring tracks

## 2. Color Palette & Roles

### Brand heat
- **Vermilion** `#FF5A2B`: highlighted headline words, check rings, selected tile outline, text links, chip labels, the peak value in a chart.
- **Tangerine** `#FF8A3A` / **Amber** `#FFB545`: only as gradient stops and the laurel glyphs. Never as text.
- **Peel gradient**: leading → trailing on CTAs and progress fills; top (amber) → bottom (vermilion) on round icon medallions and the peak bar.

### Neutrals
- **Ink** `#14181F`: headlines, figures, selected segment. **Text** `#2A2F38`: sub-headlines.
- **Secondary** `#7C8089`: captions, units, notes. **Tertiary** `#A9ACB3`: unselected segments, off-peak values.
- **Canvas** `#EEEEF0` behind sheets; **Surface** `#FFFFFF` for sheets and the top bar; **Well** `#F1F1F3` for the segment track and round utility buttons.

### Warm tints
- **Wash** `#FBE2DA`: the page colour a hero photo fades into.
- **Sheet gradient** `#F6DDD2 → #FFF6F1`: the sheet that rises over a photo.
- **Peach** `#FFE3D8`, **Peach-soft** `#FFF1EA`, **Lavender** `#E5DCFA`: tints and bloom tiles only.

Contrast: Ink on Surface 17.6:1. Vermilion on white is 3.2:1 — use it at 14pt semibold or larger, never for body copy.

## 3. Typography & Hierarchy

One family throughout: SF Pro Rounded. Weight does the hierarchy.

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 35pt | 700 | −0.6 | Cover headline, one line |
| Sheet Title | 32pt | 700 | −0.5 | Title on the rising detail sheet |
| Card Title | 26–29pt | 700 | −0.4 | Headline inside a white sheet |
| Figure | 27–31pt | 700 | 0 | `18M+`, `4.8`, `+38%`, `2.4×` |
| Subhead | 16–18.5pt | 600 | 0 | One line under a headline; may use CAPS vermilion keywords |
| Button | 18pt | 600 | 0 | Peel capsule label |
| Segment | 15.5pt | 700 / 600 | 0 | Lower-case tabs |
| Row Title | 15–15.5pt | 700 | 0 | Recipe rows, tool rows, slider labels |
| Caption | 12.5–14pt | 500–600 | 0 | Units, notes, metadata |

Principles: headlines centred on cover and sheets, left-aligned in data cards. Chrome is lower case; headlines sentence case. Counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Split photo**: crisp layer + a copy with blur ≈ 2.2% of width, saturation 0.78 and an 8% white veil, masked left of the divider. Divider 2pt white; knob 22pt white between heavy 11pt double chevrons.
- **Peel button**: capsule, 56pt, gradient fill, 1.2pt inner stroke fading white 55% → 5%, shadow `vermilion 28% / r16 / y8`.
- **Frosted chip**: capsule 32pt, white 72%, 1pt white stroke, vermilion glyph + label.
- **Top bar**: white, flush to the status bar. Row 1: `gearshape` + peach membership pill + caption. Row 2: segment track (well, 4pt inset, white selected capsule) and a 44pt well circle button.
- **White sheet**: 34pt radius, 12pt from screen edges, 16–20pt padding, no stroke, no shadow.
- **Stat ring**: 62pt outer diameter including its 9pt stroke (53pt path + 4.5pt inset) so it never bleeds past the card padding; the figure beside it stays on one line (8pt gap, −0.5 tracking, may scale to 80%).
- **Photo tile**: square, 20pt radius. Selected = 3pt vermilion inner stroke + 22pt check disc with white ring. Processed = white 85% `HD` badge, bottom-left.
- **Proof card**: white, 26pt radius, halves split by a 1pt hairline; a 54pt gradient medallion + figure, and stars over a figure between laurels.
- **Rising sheet**: top corners 44pt, warm gradient fill, upward shadow `#7A2A26 25% / r24 / y−6`; a white reassurance pill sits above the CTA.

## 5. Layout, Spacing & Rhythm

- Margins: 20pt on photo-led screens, 12pt around sheets, 24pt inside the rising sheet.
- Cover: photo takes the top 68% and dissolves into the wash; headline, subhead, proof card and CTA stack at 5 / 20 / 14pt gaps.
- Feed: 3-column grid, 10pt gutters; headline centred below; CTA pinned to the sheet bottom. The stack is tightened (8pt minimum gaps, 7pt between recipe rows) so the top bar and sheet sit fully inside the safe area.
- Detail: photo 52% of height, sheet 54.5% so it overlaps by its corner radius.

## 6. Data, Media & Interactive States

- **Bars**: 26pt capsules, max 96pt tall. Off-peak bars are flat peach; the single peak bar gets the vertical gradient and a vermilion value. No axes or gridlines.
- **Ring**: 9pt stroke, peach track, amber → vermilion fill with round cap; the figure sits beside it.
- **Progress rows**: 7pt capsule on a well track; the leading row uses the gradient, the rest `#FFC3A8`.
- **Sliders**: 8pt white track, gradient fill, 22pt white knob, value in vermilion.
- **Deltas**: vermilion `arrow.up.right` + secondary sentence. No red/green; vermilion means "better".
- **Pressed**: CTA scales to 0.98. **Disabled**: peach fill, white 70% label.
- **Empty**: bloom tiles replace photos; the first carries a white bold `plus`.

## 7. Do's & Don'ts

**Do**
- Show the divider wherever a photo is the hero; keep the left side visibly soft.
- Colour a short phrase of each headline vermilion and leave the rest ink.
- Keep one gradient capsule per screen and put it last.
- Use warm, backlit imagery — oranges, straw, sand, dusk violet.

**Don't**
- Don't use the gradient for text, small icons, or more than one button.
- Don't add borders or heavy shadows to white sheets.
- Don't use grey placeholders or cool blue photos.
- Don't capitalise chrome labels or switch to a non-rounded face.
- Don't introduce a second accent hue; lavender is a background tint only.
