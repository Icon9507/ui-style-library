---
version: alpha
name: Mossy Spoon
description: "A warm, toy-like kitchen companion style for iOS: oat-cream canvas, deep forest-green serif headlines, chunky rounded-sans labels, and white cards that sit on a thicker bottom 'lip' so every surface feels pressable. A lidded-pot mascot speaks through a tailed bubble; sage marks selection, apricot marks today."
colors:
  primary: "#1F4D40"
  accent: "#F2A65A"
  light:
    canvas: "#F9F5EB"
    surface: "#FFFFFF"
    border: "#E7E0CE"
    track: "#EAE4D4"
    forest: "#1F4D40"
    forest-deep: "#12352B"
    sage: "#D7E2D4"
    sage-soft: "#E9EFE3"
    leaf: "#7FB069"
    ink: "#2E2418"
    secondary: "#6F6455"
    tertiary: "#A79E8C"
    apricot: "#F2A65A"
    apricot-soft: "#FBE6CB"
    apricot-ink: "#9A5A12"
  dark:
    canvas: "#141A17"
    surface: "#1D2521"
    border: "#2E3833"
    track: "#28312C"
    forest: "#8FCDB6"
    forest-deep: "#5FA48C"
    sage: "#26382F"
    ink: "#F4EFE2"
    secondary: "#B5AD9C"
    tertiary: "#7D776A"
    apricot: "#F2A65A"
    apricot-soft: "#40301A"
    apricot-ink: "#F6C98C"
typography:
  display: { fontFamily: New York, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.7px }
  question: { fontFamily: New York, fontSize: 22px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  card-title: { fontFamily: New York, fontSize: 21px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  figure: { fontFamily: New York, fontSize: 32px, fontWeight: 700, lineHeight: 1.0 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tile: 13px
  thumb: 16px
  bubble: 18px
  card: 20px
  card-large: 24px
  hero: 28px
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  card-gap: 13px
  section-gap: 18px
  border-width: 1.5px
  lip: 3px
  lip-large: 4px
  button-lip: 5px
  button-height: 56px
  tab-height: 64px
---

# Design System: Mossy Spoon (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is canonical.

## 1. Visual Theme & Atmosphere

Mossy Spoon looks like a wooden toy kitchen: soft and sturdy. The canvas is an oat-cream (`#F9F5EB`) that never turns white. Everything that can be touched is a **white card with a 1.5pt sand border (`#E7E0CE`) and a thicker bottom lip** — the same border colour repeated 3–4pt lower, so the card reads as a physical key resting on the table. No drop shadows; the lip is the only depth.

One colour carries the brand: **forest green (`#1F4D40`)**. It sets every headline and fills buttons, progress and bars. Its pale partner, **sage (`#D7E2D4`)**, is the selection state and the illustration backdrop. **Headlines and questions are bold serif in forest**; **everything else is bold rounded sans in warm brown-black (`#2E2418`)**.

The product speaks through **Pip**, a small forest-green lidded pot with a cream face, blush cheeks and a two-leaf sprout. Pip always sits left of a white **tailed speech bubble**. Food is drawn, not photographed: top-down plates of circles and ellipses on a tinted tile.

**Key Characteristics:**
- Oat-cream canvas `#F9F5EB`; white cards, 1.5pt `#E7E0CE` border, 3–4pt same-colour bottom lip, zero shadows
- Bold serif (New York 700) in forest `#1F4D40` for titles and questions; SF Pro Rounded 600–700 for all UI text
- Chunky primary button: forest fill on a `#12352B` 5pt lip, 20pt radius, 56pt tall, white rounded-bold label
- Selected card = sage fill + forest border + forest lip + 24pt forest check disc on the right
- Mascot + tailed speech bubble as the header of onboarding steps and as inline tips
- Emoji in a 42pt cream tile leads option rows; SF Symbols only for chrome
- Apricot `#F2A65A` once per screen for "today"; floating lipped tab bar with a sage selected tile

## 2. Color Palette & Roles

### Brand & action
- **Forest** `#1F4D40`: serif headlines, primary button, progress fill, ring and bar fills, checkbox on, selected border, emphasised inline words.
- **Forest Deep** `#12352B`: the lip under any forest surface; mascot lid and handles.
- **Sage** `#D7E2D4` / **Sage Soft** `#E9EFE3`: selected state fill, selected tab tile, hero illustration backdrop and its inner halo.
- **Leaf** `#7FB069`: mascot sprout, secondary ranked bars. Never text.

### Surfaces
- **Canvas** `#F9F5EB` — the only page background; also the fill of unselected inner tiles and time chips.
- **Surface** `#FFFFFF` — cards, bubbles, chips, circular icon buttons.
- **Border** `#E7E0CE` — every 1.5pt outline, every neutral lip, row dividers.
- **Track** `#EAE4D4` — unfilled progress, ring track, empty-day stubs.

- **Ink** `#2E2418` labels; **Secondary** `#6F6455` meta; **Tertiary** `#A79E8C` dates, chevrons, unselected tabs.

### Accent discipline
- **Apricot** `#F2A65A` marks *today* (the current bar, the reminder bell, the streak flame). Tags use **Apricot Soft** `#FBE6CB` with `#9A5A12` text.
- **Tomato** `#E4633A`, **Butter** `#F6D776`, **Blush** `#F4B9A7` exist only inside illustrations. No blue anywhere.

Contrast: Forest on Canvas 9.0:1; Secondary on Surface 5.7:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 31pt | 700 | −0.7 | Screen title, recipe name (max 2 lines), forest |
| Question | New York | 22pt | 700 | −0.4 | Mascot question inside a bubble, forest |
| Card Title | New York | 21pt | 700 | −0.3 | Featured recipe name, ink |
| Figure | New York | 24–32pt | 700 | 0 | Ring numeral, stat tiles |
| Button | SF Pro Rounded | 18pt | 700 | 0 | Chunky button label |
| Row Title | SF Pro Rounded | 16.5–17pt | 700 | 0 | Option rows, recipe rows |
| Section | SF Pro Rounded | 16pt | 700 | 0 | Card headings in ink |
| Body / Bubble | SF Pro Rounded | 15 / 14.5pt | 500–600 | 0 | Helper line, mascot tips |
| Meta | SF Pro Rounded | 13pt | 600 | 0 | Time, servings, source, dates |
| Tag / Tab | SF Pro Rounded | 11–11.5pt | 700 | 0 | Capsule tags, tab labels |

Principles: serif is always bold, forest or ink. Sans never drops below 500 weight. Sentence case everywhere; numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Lipped card**: white, 20pt continuous radius (24pt for large cards), 1.5pt border, a border-coloured copy offset 3pt (4pt large) beneath. Padding 14–16pt.
- **Option row**: 68pt lipped card; 42pt emoji tile (13pt radius, canvas fill) + bold title + 13pt secondary line. Selected: sage fill, forest border and lip, trailing 24pt forest check disc.
- **Chunky button**: 56pt, 20pt radius, forest on a 5pt forest-deep lip. Disabled: sage fill, `#9DB3A7` label.
- **Speech bubble**: white, 18pt radius, 1.5pt border, a 16pt rotated-square tail on the left edge pointing at Pip; 16pt/14pt padding. No lip.
- **Pip**: 46–72pt; dot eyes, or closed arcs when giving a tip. Never cropped or tinted.
- **Circle icon button / chips**: 34–44pt white disc or 36pt capsule, 1.5pt border, 2pt lip; active chip = forest with white label.
- **Tab bar**: floating lipped card, 22pt radius, four 52pt cells; selected = 16pt-radius sage tile, forest glyph.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (22pt on onboarding steps); card gap 13pt; section gap 16–18pt.
- Onboarding: back disc + 8pt progress capsule → mascot and bubble → helper line → option stack → chunky button pinned 8pt above the home indicator.
- Content screens open with a tertiary date line over a serif Display title.
- Lists fade into the canvas behind the tab bar (110pt gradient, fully opaque from its midpoint and extended through the bottom safe area).
- Hero art (halo circle, dish) is attached as overlays on the sage panel so oversized decoration never inflates the panel; badges and captions stay inside its 14pt inset.
- Filter chips and stat labels are single-line; shorten the copy rather than wrap.

## 6. Data, Media & Interactive States

- **Ring**: 13pt forest stroke on track, round cap, serif numeral centred.
- **Bars**: each bar is a mini chunky button — 10pt radius, forest on a 3pt forest-deep lip, minute value above. Today is apricot on `#C97F2E`. Planned days: dashed outline; skipped: 12pt track stub.
- **Ranked bars**: 9pt capsules on track; first row forest, the rest leaf at 75%.
- **Dish art**: white bordered plate, coloured inner disc, noodle swirls from trimmed circle strokes, ellipse toppings.
- **Checklist**: 24pt box, 8pt radius; on = forest with white check; amounts right-aligned.
- **Pressed**: the face translates down by the lip height and the lip disappears; no opacity change.

## 7. Do's & Don'ts

**Do**
- Give every tappable surface a border and a bottom lip in the same colour family as its fill.
- Let Pip ask or advise through a bubble at most once per screen.
- Use sage for "chosen" and apricot for "today" only.

**Don't**
- Don't add drop shadows, blurs or glass materials; the lip is the only depth cue.
- Don't use pure white as a page background or grey as a card fill.
- Don't use photographs or third-party logos; draw food, use emoji or SF Symbols.
- Don't use thin weights, all-caps eyebrows, or system `List`/`Form` styling.
