---
version: alpha
name: Laurel Vitals
description: "A warm, award-like iOS health style: blush dawn canvas with a butter glow top-left and a rose glow on the right, heavy black numerals embraced by a pair of amber-to-peach laurel branches, white cards with a coral-tinted shadow, and one full-width coral capsule as the only loud action. Every important number is presented like a small trophy."
colors:
  primary: "#FF4B4B"
  accent: "#F28A1E"
  light:
    canvas: "#FFF5F2"
    surface: "#FFFFFF"
    well: "#FDEBE6"
    hairline: "#F4E2DC"
    ink: "#111111"
    text: "#2A2422"
    secondary: "#6F6562"
    tertiary: "#B8ADA9"
    coral: "#FF4B4B"
    coral-deep: "#E8383B"
    coral-soft: "#FFE1DD"
    amber: "#F28A1E"
    amber-soft: "#FFEFD6"
    peach: "#FBD49A"
    butter: "#FFF1B5"
    rose: "#FFC9DD"
    rose-ink: "#E2568A"
    rose-soft: "#FFE3EE"
  dark:
    canvas: "#1A1211"
    surface: "#261B19"
    well: "#30221F"
    hairline: "#3B2A26"
    ink: "#FFF6F3"
    text: "#EDE0DB"
    secondary: "#A8999A"
    tertiary: "#73625F"
    coral: "#FF5F5A"
    coral-deep: "#FF7A72"
    coral-soft: "#4A2220"
    amber: "#F7A040"
    amber-soft: "#45301A"
    peach: "#C99A5C"
    butter: "#4A3F1C"
    rose: "#4A2636"
    rose-ink: "#FF8DB4"
    rose-soft: "#42222F"
typography:
  trophy: { fontFamily: SF Pro, fontSize: 76px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2.5px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.8px }
  display: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1.0px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  label: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 24px
  card: 28px
  hero-card: 32px
  bar: 12px
  chip: 9999px
  button: 9999px
  dock: 9999px
spacing:
  margin: 20px
  button-margin: 22px
  card-padding: 20px
  tile-padding: 16px
  card-gap: 12px
  section-gap: 26px
  button-height: 62px
  dock-height: 64px
  laurel-gap: 14px
---

# Design System: Laurel Vitals (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Laurel Vitals looks like the first ten minutes of a good morning. The canvas is a blush off-white (`#FFF5F2`) that is never flat: a **butter glow** (`#FFF1B5`) blooms from the top-left corner and a **rose glow** (`#FFC9DD`) drifts in from the right edge about a quarter of the way down, both dissolving into near-white by mid-screen.

The signature move is **the laurel**: every number that matters is centred between two mirrored branches of plump leaves that shade from amber (`#F28A1E`) at the base to peach (`#FBD49A`) at the tip. The number itself is SF Pro Heavy in near-black with tight negative tracking; a medium-weight caption sits directly underneath.

Action is reserved for one colour. **Coral** (`#FF4B4B`) fills the full-width capsule button, the selected tab, today's bar and the pulse trace. Everything else is white cards, warm greys and soft pastel icon discs.

**Key Characteristics:**
- Blush canvas `#FFF5F2` with butter (top-left) and rose (right) radial glows fading to white
- Mirrored laurel branches, amber → peach, embracing heavy black numerals
- White cards, 24–32pt continuous radius, 0.5pt `#F4E2DC` hairline, coral-tinted shadow `#E8553F 7% / r20 / y10`
- One coral capsule per screen: 62pt tall, white 18pt bold label, glow shadow `coral 28% / r18 / y10`
- Floating white tab dock; the selected item expands into a coral capsule with a label

## 2. Color Palette & Roles

### Ink & text
- **Ink** `#111111`: headlines, all figures, selected segment label.
- **Text** `#2A2422`: captions under trophy numbers, row labels.
- **Secondary** `#6F6562`: card titles, explanatory copy, dates.
- **Tertiary** `#B8ADA9`: units, trust row, axis labels, idle tab glyphs.

### Surfaces
- **Canvas** `#FFF5F2` plus the two glows — the only background.
- **Surface** `#FFFFFF` — cards, round nav buttons, tab dock, segment thumb.
- **Well** `#FDEBE6` — segmented-control track.
- **Hairline** `#F4E2DC` (0.5pt) — card borders, row separators, chart gridlines.

### Accent discipline
- **Coral** `#FF4B4B` / **Coral deep** `#E8383B`: primary button, selected tab, today's bar, pulse trace, heart-rate glyph. Coral-soft `#FFE1DD` is its chip and disc background.
- **Amber** `#F28A1E` / **Peach** `#FBD49A`: the laurel, HRV series, insight eyebrow, positive-change chip (on `#FFEFD6`), inactive bars (peach at 75%).
- **Rose ink** `#E2568A` on `#FFE3EE`: sleep and breathing only.
- No green, no blue. "Good" is expressed by amber and by laurel, never by a traffic light.

Contrast: Ink on Canvas 17.6:1; Secondary on Surface 5.6:1; white on Coral 3.4:1, so button labels are always ≥18pt bold. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Trophy | SF Pro | 64–78pt | 800 | −2.0 to −2.6 | The one laurel-framed number per screen |
| Figure | SF Pro | 54pt | 800 | −1.8 | Chart-card average |
| Display | SF Pro | 36pt | 700 | −1.0 | Cover headline, centred, 2 lines |
| Title | SF Pro | 32–34pt | 700 | −0.9 | Screen title / greeting |
| Section | SF Pro | 20pt | 700 | −0.4 | Group heads |
| Button | SF Pro | 18pt | 700 | 0 | Coral capsule label |
| Body | SF Pro | 15–16pt | 400 | 0 | Explanations, line spacing +3 |
| Label | SF Pro | 14–15pt | 600 | 0 | Card titles in secondary |
| Chip | SF Pro | 12pt | 600 | 0 | Capsule tags |

Principles: weight does the hierarchy, not colour. Sentence case everywhere, no all-caps. Units are always smaller, semibold and tertiary, baseline-aligned to the figure. Chart numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Laurel branch**: Canvas-drawn. Six leaf pairs along a "("-shaped stem plus a tip leaf; outer leaves full size rotated ~45° outward, inner leaves 74% size rotated ~35° inward. Branch box is 0.46 × height; the right branch is the left one mirrored. Colour interpolates amber → peach from base to tip.
- **Laurel stat**: branch · content · branch in a centred row, 4–14pt gap. Heights: 124–132pt hero, 104pt in-card, 62–76pt compact.
- **Coral capsule**: full width minus 22pt margins, 62pt tall, vertical gradient `#FF5A55 → #FF4B4B`, optional leading SF Symbol at 16pt bold.
- **Card**: white, continuous radius (32 hero / 28 standard / 24 tile), 0.5pt hairline, coral-tinted shadow. Padding 20 (tiles 16).
- **Vital tile**: 30pt icon disc + label, figure + unit, 24pt sparkline in the tile's tint (2.2pt round stroke), one-line tertiary note.
- **Insight card**: no border; diagonal gradient `#FFF4D6 → #FFE9E2`, 40pt amber disc with white sparkles, amber eyebrow, 16pt semibold sentence, chevron.
- **Tab dock**: floating white capsule, 8pt inner padding, 28pt side margins; idle items are tertiary glyphs, the selected one is a 48pt coral capsule with white glyph + 14pt bold single-line label that never truncates (fixed to its ideal width).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; coral button margin 22pt; card gap 12pt; section gap 26pt.
- Cover is a single centred column: wordmark → headline → hero laurel → two compact laurels → trust row → button, separated by flexible space so it breathes on any height.
- Bottom content inset ≥ 110pt to clear the floating dock or the pinned button.
- **Bottom fade**: on scrolling screens whose content runs past the fold (Today, Heart rate detail), a 170pt canvas-tinted scrim (`#FFFAF8`, 0 → 94% by 42% → 100%) sits between the content and the dock / pinned button, so cards dissolve instead of colliding with the floating control.
- Exactly one hero laurel per screen; compact laurels may accompany it but never outnumber two.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 12pt continuous radius, peach gradient for past days; today is coral gradient with a coral-deep value label and ink weekday letter.
- **Sparklines / trends**: smooth cubic line, 2.2–2.4pt round stroke in the metric's tint; trend tiles add a tint 22% → 0% area fill.
- **Pulse trace**: repeating ECG-style polyline, 2.4pt, gradient amber → coral, over four 0.5pt hairline gridlines.
- **Range bar**: 12pt capsule gradient butter → peach → coral with a 24pt white thumb holding a 10pt ink dot; three tertiary anchors below.

## 7. Do's & Don'ts

**Do**
- Frame the single most important number on each screen with the laurel pair.
- Keep both background glows; the canvas should feel lit from the top-left.
- Let coral appear in one button and one data highlight per screen.

**Don't**
- Don't use pure white or grey as the screen background.
- Don't introduce green, blue or purple status colours.
- Don't put laurels around text, icons or buttons — numbers only.
- Don't use system `List`/`Form` styling, large nav bars or all-caps eyebrows.
