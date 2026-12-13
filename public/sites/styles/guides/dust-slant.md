---
version: alpha
name: Dust Slant
description: "A loud, poster-first running style: a blazing orange sheet with stacked hot-magenta runner silhouettes, bone-white compressed black italic capitals that lean into the wind, and a near-black data bay underneath. Everything that measures effort is a parallelogram — bars, chips, segments, buttons all lean the same way. Two heats (orange, magenta), one neutral (bone), one void (ink)."
colors:
  primary: "#FF4B0A"
  accent: "#FF2E93"
  dark:
    canvas: "#0A0A0A"
    panel: "#171614"
    poster: "#FF4B0A"
    poster-streak: "#FF6A1F"
    poster-burn: "#B32A00"
    silhouette: "#FF2E93"
    bone: "#F6F1E7"
    text: "#F6F1E7"
    secondary: "#8D8A84"
    tertiary: "#5E5C58"
    track: "#2B2A28"
    hairline: "#272624"
    on-poster-ink: "#0A0A0A"
    icon-well: "#8A2D0C"
typography:
  poster: { fontFamily: SF Pro Compressed, fontSize: 78px, fontWeight: 900, lineHeight: 0.82, letterSpacing: 0px, fontStyle: italic }
  mega-figure: { fontFamily: SF Pro Compressed, fontSize: 124px, fontWeight: 900, lineHeight: 0.85, fontStyle: italic }
  hero-figure: { fontFamily: SF Pro Compressed, fontSize: 96px, fontWeight: 900, lineHeight: 0.9, fontStyle: italic }
  screen-title: { fontFamily: SF Pro Compressed, fontSize: 46px, fontWeight: 900, lineHeight: 0.95, fontStyle: italic }
  card-figure: { fontFamily: SF Pro Compressed, fontSize: 38px, fontWeight: 900, lineHeight: 1.0, fontStyle: italic }
  stat: { fontFamily: SF Pro Condensed, fontSize: 22px, fontWeight: 900, lineHeight: 1.0, fontStyle: italic }
  wordmark: { fontFamily: SF Pro Compressed, fontSize: 17px, fontWeight: 900, letterSpacing: 2px, fontStyle: italic }
  body: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 800, lineHeight: 1.0 }
  label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.2 }
  caption: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 600, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  poster-bottom: 38px
  card: 22px
  hero-card: 26px
  slant: 0px
  icon: 9999px
  start: 9999px
spacing:
  margin: 22px
  section-gap: 14px
  card-padding: 14px
  chip-gap: 4px
  bar-gap: 5px
  slant-lean: 7px
  start-button: 96px
---

# Design System: Dust Slant (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Dust Slant is a race-day poster pinned over a black timing board. The upper part of a screen is a sheet of **blazing orange** (`#FF4B0A`) crossed by faint lighter speed streaks, with **hot-magenta runner silhouettes** (`#FF2E93`) stacked three deep at 45%, 70% and 100% opacity. Over it sits bone-white type in **compressed black italic capitals**, stacked with negative line spacing and a hard, blur-less burnt-orange offset shadow.

Below the poster the screen drops to **ink** (`#0A0A0A`), the data bay. Numbers are spoken there in the same leaning voice, and every quantity is drawn as a **parallelogram**. The lean is the system's grammar: bars, chips, segments, progress tracks and the primary action all tilt the same direction, so even a static screen reads as moving forward.

**Key Characteristics:**
- Orange poster sheet with only its bottom corners rounded (38pt), bleeding under the status bar
- Three overlapping magenta `figure.run` silhouettes, largest in the centre, never outlined
- Compressed black italic capitals in bone `#F6F1E7`; hard offset shadow `#B32A00` 50%, x4 / y4, radius 0
- Ink `#0A0A0A` data bay; panels are `#171614` at 22pt radius with no border and no shadow
- Slanted parallelograms for bars, chips, segmented controls, progress and buttons

## 2. Color Palette & Roles

### Heat
- **Orange** `#FF4B0A`: the poster sheet, filled bars, units (`KM`), the selected tab, the active filter chip, the record tile.
- **Streak** `#FF6A1F` at 55%: diagonal speed streaks inside the poster only.
- **Burn** `#B32A00`: the offset shadow under poster type.
- **Magenta** `#FF2E93`: silhouettes on the poster; in data, the single highlighted mark per chart (current week, fastest split, latest point) and coach voice.

### Neutrals
- **Ink** `#0A0A0A`: canvas, and text on bone or orange fills.
- **Panel** `#171614`: feed cards, pace card, coach note, quiet record tiles.
- **Bone** `#F6F1E7`: all primary type, the START disc, solid chips and the primary action. Never pure white.
- **Bone opacity ladder**: 90% body, 70% section labels, 55% eyebrow labels, 50% captions, 40% axis labels, 14–8% empty bars and tracks, 12% hairlines.

### Discipline
Orange and magenta only touch on the poster. In the data bay orange is the default mark colour and magenta appears once per module. No status greens, reds or blues.

Contrast: Bone on Ink 18.2:1; Ink on Orange 6.1:1; Ink on Bone 17.6:1; Bone on Orange is display-size only (≥ 13pt semibold).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Style | Use |
|---|---|---|---|---|---|
| Poster | SF Pro Compressed | 78pt | 900 | Italic, caps | Three-line slogan, line spacing −14 |
| Mega Figure | SF Pro Compressed | 124pt | 900 | Italic | Run distance on the detail poster |
| Hero Figure | SF Pro Compressed | 96pt | 900 | Italic | Month total on ink |
| Screen Title | SF Pro Compressed | 46pt | 900 | Italic, caps | `CLUB FEED`, `RECORDS` |
| Card Figure | SF Pro Compressed | 38–58pt | 900 | Italic | Distances in cards and the weekly bay |
| Stat | SF Pro Condensed | 15–26pt | 900 | Italic | Pace, time, heart rate, counts |
| Body | SF Pro | 13pt | 500–600 | Upright | Sub-lines, coach copy |
| Chip | SF Pro | 12pt | 800 | Upright | Slant chips, segments |
| Label / Caption | SF Pro | 11 / 10pt | 700 / 600 | Upright | Eyebrows, units, dates |

Principles: Latin display text and numerals are always compressed black italic; Chinese copy is upright SF Pro heavy and never faux-slanted. English headlines are all caps. Units sit on the figure's baseline at roughly a quarter of its size in orange.

## 4. Component & Surface Craft

- **Poster sheet**: orange fill, five streaks (skew 0.5), silhouettes, bottom fade; clipped to 38pt bottom corners. As a card (challenge) it uses 26pt on all corners with two silhouettes pushed right.
- **Slant chip**: bone parallelogram with a fixed 7pt lean, 13pt h / 6pt v padding, ink 12pt heavy label. Variants: orange (active filter), bone 10% (inactive), magenta (delta).
- **Icon well**: 42pt circle (ink 45% on poster, bone 10% on ink), 16pt bold bone glyph.
- **START disc**: 96pt bone circle, ink 24pt slab label, halo ring 9pt outside.
- **Panel card**: `#171614`, 22pt continuous radius, 14pt padding, borderless.
- **Record tile**: parallelogram (10pt lean), panel fill; the newest record flips to orange with ink text.
- **Primary action**: 54pt-tall bone parallelogram (14pt lean) with an ink slab label; the secondary sits beside it as a 76pt orange parallelogram, 6pt apart so the leans interlock.
- **Tab bar**: five glyph + label items on ink above a 1pt bone-12% rule; selected is orange, others bone 45%. No capsule, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; vertical gap between modules 14pt; chips and segments sit 4pt apart so their slanted edges nest.
- Cover: poster takes all remaining height (about 70%), data bay hugs the bottom. Detail: poster is fixed at 276pt. Feed and stats have no poster — a 46pt slab title starts 4pt under the safe area.
- Display text may overlap silhouettes; it must never overlap icon wells or chips.

## 6. Data, Media & Interactive States

- **Slant bars**: parallelogram columns, skew 0.3 of width. Filled = orange; rest days = 8pt stub in bone 14%; the current period = magenta; older history = orange 45%.
- **Split rows**: 13pt-tall horizontal parallelograms on a bone-8% track, km index left, pace right in condensed italic; fastest row turns magenta in both bar and figure.
- **Progress**: 10pt slanted track (ink 35% on poster) with bone fill.
- **Trend line**: 4pt orange stroke with square caps and mitre joins — angular, never smoothed — over 1pt bone-8% rules; latest point is a 12pt magenta dot ringed in bone.
- **Pressed**: scale 0.97 and drop the offset shadow to x2 / y2. **Disabled**: bone 14% fill, bone 40% label.

## 7. Do's & Don'ts

**Do**
- Keep one shout per screen and set it in compressed black italic caps.
- Lean every measuring shape the same direction (top edge shifted right).
- Reserve magenta in data for the single best or latest mark.

**Don't**
- Don't use pure white, grey cards with borders, or blurred drop shadows.
- Don't round the ends of bars or use capsule buttons — the START disc is the only round control besides icon wells.
- Don't italicise or compress Chinese text, and don't set body copy in the display face.
- Don't place orange panels on the orange poster, or more than one poster surface on a screen.
