---
version: alpha
name: Squiggle Plates
description: "A loud-but-tidy cooking style: pure white canvas, heavy black grotesque headlines in Title Case, ingredients shown as specimens on pale grey circular plates with a ring edge, top-down dishes on concrete-grey rounded tiles, and loose hand-drawn ink doodles (squiggles, curl arrows, a sprout mascot, handwritten notes) that wander between them. Every screen resolves in one full-width solid black capsule with an uppercase label. Colour comes only from the food, plus one mustard highlight."
colors:
  primary: "#0B0B0B"
  accent: "#F2C230"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    plate: "#F3F4F4"
    ring: "#DDDFE0"
    hairline: "#E7E8E9"
    concrete-a: "#DCDEDF"
    concrete-b: "#C9CCCE"
    ink: "#0B0B0B"
    text: "#1C1C1C"
    secondary: "#6B6D6F"
    tertiary: "#A6A8AA"
    mustard: "#F2C230"
  dark:
    canvas: "#0B0B0B"
    surface: "#161616"
    plate: "#1E1F20"
    ring: "#34363A"
    hairline: "#2A2B2D"
    concrete-a: "#3A3C3E"
    concrete-b: "#2C2E30"
    ink: "#FFFFFF"
    text: "#EDEDED"
    secondary: "#A0A2A4"
    tertiary: "#6C6E70"
    mustard: "#F2C230"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -1.1px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.12, letterSpacing: -1.0px }
  figure: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.4px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.4px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25, letterSpacing: -0.3px }
  lede: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.5 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.45 }
  cta: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.5px }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  note: { fontFamily: Noteworthy, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  plate: 9999px
  capsule: 9999px
  chip: 9999px
  tile-small: 16px
  tile: 22px
  tile-hero: 30px
  card: 24px
  bar: 9px
spacing:
  margin: 24px
  hero-margin: 16px
  plate-size: 84px
  plate-size-small: 74px
  plate-row-step: 102px
  tile-gap: 10px
  card-padding: 18px
  section-gap: 26px
  cta-height: 54px
  chip-height: 38px
  ring-width: 1.5px
  doodle-stroke: 1.6px
---

# Design System: Squiggle Plates (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Squiggle Plates looks like a food stylist's flat-lay that somebody cheerful has drawn all over with a fine-liner. The canvas is **pure white** — no tint, no gradient, no card chrome — so the three kinds of object on it can each be very distinct: **heavy black type**, **photographic food on grey**, and **loose ink doodles**.

The signature move is the **specimen plate**: every ingredient sits alone on an 84pt pale grey circle (`#F3F4F4`) with a 1.5pt ring (`#DDDFE0`), shot from directly above, with a small soft contact shadow. Plates are arranged in a staggered 3–2–3–2 honeycomb, never a tidy grid, and the gaps between them are where the doodles live: a little squiggle, a curl arrow, a three-stroke spark, a handwritten aside, and **Pip**, a line-drawn sprout with its arms in the air. Doodles are 1.6pt black strokes with round caps, never filled, never coloured.

Cooked dishes get the second surface: a **concrete-grey rounded tile** (`#DCDEDF → #C9CCCE`, faint speckle) with a top-down plate that may sit off-centre and crop against the tile edge. Headlines are Title Case in an 800-weight grotesque with tight tracking; every screen ends in one **full-width black capsule** with an uppercase label.

## 2. Color Palette & Roles

### Ink
- **Ink** `#0B0B0B`: headlines, doodles, CTA capsule fill, selected chip, chart bars, step numerals, selected tab.
- **Text** `#1C1C1C`: lede and method copy.
- **Secondary** `#6B6D6F`: meta lines, counts, axis labels, eyebrows.
- **Tertiary** `#A6A8AA`: unselected tab items only.

### Surfaces
- **Canvas / Surface** `#FFFFFF`: the only page background; outlined chips, round icon buttons, chart card.
- **Plate** `#F3F4F4`: specimen plates, meta pills, the light figure card, quiet info cards.
- **Ring** `#DDDFE0` (1.5pt): plate edge and every outlined control. **Hairline** `#E7E8E9` (1pt): row separators and the tab bar top edge.
- **Concrete** `#DCDEDF → #C9CCCE` diagonal: photo tiles only.

### Accent discipline
- **Mustard** `#F2C230`: one highlight per screen — the best bar in a chart, the count badge inside the black list bar.
- **Food colours** (tomato `#D9321F`, herb `#4F8F3A`, lemon `#F2CF2E`, aubergine `#2C1838`, turmeric `#A9571A`) appear only inside plates and dishes. They are content, not UI.
- No semantic red/green; "good" is said with a doodle, not a colour.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 800 | −1.1 | Screen headline, Title Case, 2 lines |
| Title | SF Pro | 30pt | 800 | −1.0 | Recipe name on detail |
| Figure | SF Pro | 38pt | 800 | −1.4 | Stat numerals, monospaced digits |
| Section | SF Pro | 20pt | 800 | −0.4 | "In This Pack", "You'll Need", "Method" |
| Row Title | SF Pro | 16.5pt | 700 | −0.3 | Recipe rows, step names |
| CTA | SF Pro | 16pt | 800 | +0.5 | UPPERCASE capsule labels |
| Eyebrow | SF Pro | 12pt | 800 | +0.6 | UPPERCASE pack label on detail |
| Note | Noteworthy Bold | 17–18pt | 700 | 0 | Handwritten asides beside doodles |

Principles: weight does the hierarchy, not colour — 800 for anything named, 400–500 for anything explained. Uppercase is reserved for the CTA and one eyebrow.

## 4. Component & Surface Craft

- **Specimen plate**: circle, Plate fill, 1.5pt Ring, ingredient occupies the middle 60%, contact shadow black 10% offset 2–3% down-right. Sizes 84pt (cover), 74pt (rows of four), 58–64pt (inline). Caption below: name 14/700, quantity 12/500 Secondary.
- **Concrete tile**: continuous radius 16 (66pt thumbnail), 22 (mosaic), 30 (hero). Dish fills 84–94% of the short side and may be offset so it crops.
- **Black capsule CTA**: 54pt tall, full width minus 24pt margins, Ink fill, white label, optional 15pt glyph left of the label.
- **Chips**: 38pt capsules; selected = Ink fill/white text, others = white + Ring. Meta pills use Plate fill + Ring.
- **Doodles**: `Squiggle`, `CurlArrow`, `Sparks`, `Scribble` (wordmark underline) and `Pip`. They sit *behind* plates and *over* tiles, rotate freely, and may overlap an edge by 6–12pt.
- **Tab bar**: flat white, 1pt Hairline top edge, four items; selected is Ink at heavy weight, others Tertiary. No capsule, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; hero tiles pull out to 16pt so they feel bigger than the text column.
- Headline starts 8–26pt below the safe area; lede 12pt below; first visual 14–18pt below that.
- Section gap 26pt; section heading to content 14pt; list rows 12pt vertical padding with a hairline inset 80pt.
- The CTA is pinned to the bottom safe area with 10pt above; secondary link text sits 14pt beneath it on the cover.
- On the feed, the floating list capsule sits on a white fade (transparent → Canvas over ~18pt) so scrolling rows dissolve before the capsule instead of peeking out between it and the tab bar.
- Handwritten notes never tuck behind a plate: the cover note sits clear of the last plate's rim, in the right-hand gutter.

## 6. Data, Media & Interactive States

- **Bar chart**: solid Ink columns, 9pt continuous radius, 24pt per unit, value label 13/800 above, week label 10.5/600 Secondary below. No axes, no gridlines. The single best column is Mustard and gets a handwritten "best week yet!" with a curl arrow.
- **Figure cards**: a pair, 24pt radius — one Ink with white numerals, one Plate with Ring. Numeral 38/800, two-line caption 13.5/500.
- **Ingredient usage**: plates, not bars — four 74pt plates with a count caption.
- **Pressed**: capsules scale to 0.97; plates gain a 2.5pt Ink ring. **Selected**: Ink fill inversion. **Disabled**: Plate fill, Tertiary label.

## 7. Do's & Don'ts

**Do**
- Give every ingredient its own plate and keep the ring visible.
- Let doodles be imperfect: tilt notes, overlap edges, vary stroke direction.
- Keep one black capsule per screen and make it the widest thing on the page.
- Let food supply all the colour; spend mustard once.

**Don't**
- Don't tint the canvas, add card shadows, or use blur materials.
- Don't set headlines lighter than 800 or in all caps.
- Don't use red/green status colours, emoji food, or system `List` styling.
