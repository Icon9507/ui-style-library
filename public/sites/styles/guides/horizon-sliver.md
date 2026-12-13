---
version: alpha
name: Horizon Sliver
description: "A dark-only countdown style: near-black midnight cards over a sky that turns with the hour, navy through violet and rose to an amber horizon band. Each card holds one tapered, comet-like sliver of lit arc with a tiny eight-ray star marking now, while a deep cobalt panel carries the list of moments. Colour belongs to time, not chrome: every moment owns one hue for its clock time, and a single red-orange is reserved for the live countdown."
colors:
  primary: "#FFFFFF"
  accent: "#D05808"
  light:
    canvas: "#E9EDF5"
    surface: "#F7F9FC"
    panel: "#DCE6F4"
    hairline: "#0007101A"
    ink: "#000710"
    text: "#000710A3"
    tertiary: "#00071066"
    caption: "#6E8A12"
    countdown: "#C24E06"
    time-cyan: "#1F86B8"
    time-gold: "#A87A0E"
    time-orange: "#C2611A"
    time-violet: "#6F47C2"
  dark:
    canvas: "#000710"
    surface: "#01050D"
    glow-cool: "#062652"
    glow-warm: "#4D332A"
    glow-warm-hot: "#D08A48"
    panel: "#104078"
    panel-deep: "#0C2F6B"
    horizon: "#F2B878"
    hairline: "#FFFFFF1A"
    rim: "#FFFFFF12"
    ink: "#FFFFFF"
    text: "#FFFFFFA3"
    tertiary: "#FFFFFF66"
    caption: "#D0E870"
    countdown: "#D05808"
    time-cyan: "#70C8F0"
    time-gold: "#F2C75C"
    time-orange: "#F2954A"
    time-violet: "#B790F5"
    time-rose: "#F4A3B5"
    sliver-amber: "#E8A858"
    sliver-blue: "#70B8E0"
typography:
  countdown: { fontFamily: SF Pro Display, fontSize: 44px, fontWeight: 300, lineHeight: 1.0, letterSpacing: 0.5px }
  summary: { fontFamily: SF Pro Display, fontSize: 28px, fontWeight: 300, lineHeight: 1.05, letterSpacing: 0px }
  lead: { fontFamily: SF Pro Display, fontSize: 22px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.2px }
  sub-line: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 300, lineHeight: 1.3, letterSpacing: 0px }
  caption: { fontFamily: SF Pro Expanded, fontSize: 13px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.6px }
  label: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 400, lineHeight: 1.25, letterSpacing: 0px }
  clock: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  meridiem: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.2px }
  value: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 1.25, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  axis: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  day-chip: { fontFamily: SF Pro Text, fontSize: 8px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  day-chip: 9999px
  bell: 9999px
  nav-button: 9999px
  panel: 18px
  glance: 22px
  card: 22px
  hero-sheet: 22px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 12px
  row-height: 48px
  bell: 26px
  nav-button: 32px
  ring: 86px
  section-gap: 24px
---

# Design System: Horizon Sliver (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A night sky watched through a window. Midnight navy-black page (`#000710`); near-black cards (`#01050D`) each catch one corner glow — deep blue `#062652` when cool, amber `#4D332A` → `#D08A48` when warm. Hero screens show the sky itself: navy → violet → rose → an amber band `#F2B878` at the horizon, faint 1pt stars, following the hour.

Signature: **the sliver** — one tapered comet arc per card, amber → white → blue → nothing, a tiny eight-ray star just outside it marking *now*; laid flat, slivers become a log. Second device: **the day ring**, 24 hours graded white → amber → blue with a red dot for now. Everything else is quiet: one small grotesque, nothing Bold, white at three strengths.

**Key Characteristics:**
- Dark only; cards `#01050D` r22, 0.5pt white-7% rim, one corner glow
- One tapered sliver per card, 6–10pt head to hairline tail
- Lists on cobalt `#104078` → `#0C2F6B`, rows 46–50pt, 26pt bells
- Clock times are the only coloured text, one hue per moment
- Lime `#D0E870` expanded captions, tracked +12%
- Live countdown is the sole red-orange `#D05808`, Light 44
- No Bold, no large titles, no filled charts

## 2. Color Palette & Roles

Primary mode: **dark, single-mode**. `light` tokens are only for system fallbacks (widgets, share images); the app never ships a light appearance.

### Ink
- **Ink** `#FFFFFF`: lead lines, row labels, units.
- **Text** white 64%: sub-lines, settings values, column labels.
- **Tertiary** white 40%: dates, `Up next`, axis ticks, arc endpoint times.
- **Hairline** white 10% (separators); **Rim** white 7% (0.5pt card outline).

### Surfaces
- **Canvas** `#000710`; **Surface** `#01050D` for every card.
- **Glow**: radial from one corner, ~65% of card width, ≤ 55% opacity.
- **Cobalt panel** `#104078` (top) → `#0C2F6B` (bottom), r18 (r22 when it is a card's lower half or the hero sheet).
- **Sky**: `#0B1240` → `#2A2470` → `#7A3D6E` → `#F2B878` band → `#000710`.

### Accent discipline
- **Time hues** (text only): cyan `#70C8F0` morning, gold `#F2C75C` wind-down, orange `#F2954A` lights out, violet `#B790F5` deep night, rose `#F4A3B5` spare.
- **Countdown** `#D05808` (`#F0642A` thin); also the ring's now-dot.
- **Caption lime** `#D0E870`: screen captions only.
- Contrast: Ink/Surface 20.6:1; 64% white ≈ 9:1; gold on cobalt ≈ 6.8:1; 40% white never on interactive labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Countdown | SF Pro Display | 44pt | 300 | +0.5 | Live countdown, red-orange |
| Summary | SF Pro Display | 28pt | 300 | 0 | Stat figures; units 60% size |
| Lead | SF Pro Display | 22pt | 400 | −0.2 | `Lights out` hero line |
| Sub-line | SF Pro Text | 14pt | 300 | 0 | Relative time, 64% |
| Caption | SF Pro Expanded | 13pt | 500 | +12% | Lime screen caption, title case |
| Label | SF Pro Text | 14pt | 400 | 0 | Row labels, card titles |
| Clock | SF Pro Text | 15pt | 500 | 0 | Row times, time hue |
| Meridiem | SF Pro Text | 10pt | 500 | +0.2 | `AM`/`PM` at two-thirds of clock size |
| Value | SF Pro Text | 13pt | 400 | 0 | Settings values, 64% white |
| Meta | SF Pro Text | 11pt | 400 | 0 | Dates, `Up next`, 40% white |
| Axis | SF Pro Text | 10pt | 400 | 0 | Chart ticks, arc endpoint times |
| Day chip | SF Pro Text | 8pt | 500 | 0 | Repeat-day letters |

Principles: largest non-numeric text 22pt; nothing above 500; `.monospacedDigit()` on all numbers. **Chinese**: PingFang SC Regular / Light; captions PingFang SC Medium, +8%; numerals stay SF Pro.

## 4. Component & Surface Craft

- **Hero sky**: caption top-left, lead + sub-line + meta at 4pt gaps; full-width sliver at ~45% height, Axis endpoint times, star + `Now`. Cobalt sheet r22 anchored above home indicator, shadow `black 40% / r24 / y10`.
- **Square pair**: 2 × 168×156pt, 12pt gap; centred Label + Meta; sliver in lower 60%. Warm card: amber glow, all-amber sliver, gold title.
- **Wide glance**: ~130pt; 86pt ring, hairline at 38%, 4 rows at 24pt.
- **Tall glance**: upper 130pt cool sliver card; lower half the cobalt list, flush, sharing r22 corners.
- **List row** (46–50pt): Label left, Clock in its hue, 12pt gap, 26pt bell. Armed = white fill, `#01050D` glyph; unarmed = white 10%, 40% glyph. Separators inset 12pt.
- **Settings card**: rows 41pt; Value right, 64% (active may take its hue).
- **Nav chrome**: no nav bar, no tab bar. Detail: 32pt back circle (white 10%) left, centred lime caption, 32pt white bell right. Feed: caption left, meta date right.

## 5. Layout, Spacing & Rhythm

- Margin 16pt; card padding 16pt; gap 12pt; section gap 24pt.
- Caption 24pt below status bar; first card 20pt below caption. Rows 48pt (46–50).
- Bottom inset ≥ 50pt (34 safe area + 16); lists end with 32pt air.
- 4pt grid; at most four glance cards per screen.

## 6. Data, Media & Interactive States

- **Sliver**: head 6–10pt → tail 0.5pt, `#E8A858` → `#FFFFFF` → `#70B8E0` → clear, glow blur 8pt @40%. Star 14pt, 4pt outside.
- **Day ring**: 86pt, 10pt angular-gradient stroke, round caps; 5pt red-orange now-dot inside.
- **Sliver log**: 18pt row pitch; 3pt sliver bedtime → wake, blue end-dot; axis `9 PM … 9 AM`; dotted verticals at midnight/target wake. Today: star, dotted line, hollow dots.
- **Drift card**: two comparison slivers; delta in violet, right.
- **Repeat chips**: 16pt; on = gold fill, dark letter; off = white-30% outline.
- **Pressed**: row +white 6%, buttons scale 0.97; bell arms with 0.2s white fill.
- **Empty**: one card, dim dashed sliver, one sub-line; no sky.

## 7. Do's & Don'ts

**Do**
- Give each moment one hue, reused on every screen.
- Taper every sliver to nothing; star just outside it.
- Lists on cobalt; sky only behind heroes and glance stacks.
- One soft shadow over the sky, none on the ground.
- Figures Light/Regular, tabular, AM/PM at two-thirds size.

**Don't**
- Don't draw a sliver of even width, or two arcs in one card.
- Don't use filled areas or bar charts.
- Don't set bold or large titles.
- Don't use a time hue as a button or background; no lime outside captions.
- Don't put sky behind long lists or text on the amber band.
- Don't ship a light appearance.
- Don't use red-orange beyond the countdown and now-dot.
