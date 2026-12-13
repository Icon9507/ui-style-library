---
version: alpha
name: Blush Tally
description: "A sweet, tactile habit-tracking style for iOS: a blush-pink canvas that fades to white, candy-pastel habit bars that literally fill from the left as you swipe, a coral-to-pink gradient reserved for the one main action, and rounded type throughout. Progress is never a thin line — it is the whole row changing colour. Gold laurels and four-point sparkles add a small celebratory note."
colors:
  primary: "#F4566F"
  accent: "#FF6A5C"
  light:
    canvas: "#FFF3F5"
    canvas-deep: "#FFE1E6"
    surface: "#FFFFFF"
    ink: "#231A1D"
    secondary: "#7C6C71"
    tertiary: "#B5A6AB"
    hairline: "#F3DCE1"
    rose: "#F4566F"
    coral: "#FF6A5C"
    pink: "#F9578D"
    rose-wash: "#FFE3E8"
    gold: "#CFA247"
    flame: "#FF8A3C"
    bar-salmon: "#FBA590"
    bar-salmon-wash: "#FFE7E0"
    bar-aqua: "#6FD0E6"
    bar-aqua-wash: "#DFF4F9"
    bar-mint: "#79DBB0"
    bar-mint-wash: "#DFF7EC"
    bar-butter: "#FBD46E"
    bar-butter-wash: "#FFF4D2"
    bar-periwinkle: "#9DB2E6"
    bar-periwinkle-wash: "#E6ECFA"
    bar-lilac: "#C8A9EA"
    bar-lilac-wash: "#F1E7FB"
  dark:
    canvas: "#1D1416"
    surface: "#2B1F22"
    ink: "#FBEFF1"
    secondary: "#BBA8AD"
    tertiary: "#7F6D72"
    rose: "#FF6F86"
    rose-wash: "#4A2630"
    gold: "#E0B866"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 42px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  nav: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 700, lineHeight: 1.25 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 500, lineHeight: 1.3 }
rounded:
  bar: 16px
  bar-large: 22px
  heat-cell: 10px
  tile: 20px
  card: 24px
  hero-card: 28px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  stack-gap: 14px
  bar-gap: 8px
  bar-height: 58px
  button-height: 56px
  tab-height: 68px
  bottom-inset: 96px
---

# Design System: Blush Tally (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; dark tokens are a derived fallback.

## 1. Visual Theme & Atmosphere

Blush Tally looks like a tray of macarons on a pink tablecloth. The canvas is a vertical wash from blush `#FFE1E6` at the status bar, through `#FFF3F5`, to pure white at the bottom — warm at the top where the date lives, calm at the bottom where the thumb works. On it sit borderless white cards with a faint rose-tinted shadow, and the star of the system: **the fill bar**.

A fill bar is a habit row that *is* its own progress indicator. The row has a pale wash of its colour; a saturated block of the same hue grows from the left edge to exactly the completed fraction. Drink 77% of your water and 77% of the row is aqua. Finish, and the whole row is solid with a white-on-rose check. Six different pastels stacked 8pt apart give the list its candy-box look.

The only strongly saturated element is the **coral-to-pink gradient** (`#FF6A5C → #F9578D`), kept for the one thing you should press. Type is SF Pro Rounded everywhere. Gold laurels and four-point sparkles appear only in celebratory moments.

**Key Characteristics:**
- Blush gradient canvas `#FFE1E6 → #FFF3F5 → #FFFFFF`; never flat grey
- Fill bars: 58pt tall, 16pt continuous radius, wash background + saturated left fill, no border
- Six bar hues: salmon, aqua, mint, butter, periwinkle, lilac — each with a matching wash
- One gradient per screen: CTA capsule, filter pill, selected segment or the tab bar's plus
- White cards, 24pt radius, shadow tinted rose (`#F4566F` 8% / r18 / y8) instead of black
- Week strip of 32pt date circles: rose-filled when perfect, partial ring when in progress, today in a white capsule with a rose outline
- Floating white tab capsule with a 50pt gradient plus in the middle

## 2. Color Palette & Roles

### Brand & action
- **Rose** `#F4566F`: completed date circles, check badges, selected tab, key percentages, hottest heat cell.
- **Coral → Pink** `#FF6A5C → #F9578D`: the CTA gradient, leading to trailing. Its shadow is rose 32% / r16 / y8.
- **Rose wash** `#FFE3E8`: ring tracks, progress-bar tracks, hero circle.

### Neutrals
- **Ink** `#231A1D` — a plum-black; all titles and values, including text on bars.
- **Secondary** `#7C6C71` — subtitles, unselected chips, captions.
- **Tertiary** `#B5A6AB` — axis labels, future dates, idle tab items.
- **Hairline** `#F3DCE1` — dashed outlines for future days only.

### Habit hues (content colour)
Salmon `#FBA590`/`#FFE7E0` (morning), aqua `#6FD0E6`/`#DFF4F9` (water), mint `#79DBB0`/`#DFF7EC` (movement), butter `#FBD46E`/`#FFF4D2` (reading), periwinkle `#9DB2E6`/`#E6ECFA` (posture), lilac `#C8A9EA`/`#F1E7FB` (sleep) — fill/wash pairs.

### Celebration
- **Gold** `#CFA247`: laurels, sparkles, "perfect day" glyph. Never used for text on white below 13pt bold.
- **Flame** `#FF8A3C`: streak glyph only.

Contrast: Ink on every bar fill ≥ 7:1; Secondary on Surface 4.9:1; white on Rose 3.4:1, so white-on-rose is used only for ≥13pt semibold labels and glyphs.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 42pt | 800 | −1.0 | Product name on the cover |
| Figure | SF Pro Rounded | 46pt | 800 | −1.2 | Hero amount on a habit page |
| Nav | SF Pro Rounded | 20pt | 700 | 0 | Centred "Today" |
| Card Title | SF Pro Rounded | 16pt | 700 | 0 | Card headings, written as a finding |
| Row Title | SF Pro Rounded | 16pt | 600 | 0 | Habit name on a bar |
| Button | SF Pro Rounded | 17pt | 600 | 0 | Gradient capsule label |
| Value | SF Pro Rounded | 14pt | 600 | 0 | `1,150/1,500 ml`, monospaced digits |
| Meta | SF Pro Rounded | 11.5–13pt | 500 | 0 | Row notes, captions |

Principles: everything is rounded; hierarchy comes from weight and size, never from colour alone. All numerals use `.monospacedDigit()`. Card headings state the takeaway ("Best on Mondays"), not the chart type. Sentence case; no all-caps.

## 4. Component & Surface Craft

- **Fill bar**: 58pt × full width, 16pt radius, clipped. Layers: wash → fill rectangle at `width × progress` → content. Content: 22pt emoji, name (16/600) over note (11.5/500, ink 55%), then right-aligned streak badge above the value. At 100% the value becomes a 20pt `checkmark.circle.fill`, white on rose. The fill edge is a hard vertical cut — no gradient, no rounded inner cap.
- **Gradient capsule**: 56pt tall, full capsule, white label, rose glow shadow. One per screen.
- **Card**: white, 24pt continuous radius, 18pt padding, rose-tinted shadow, no stroke.
- **Week strip**: seven equal columns; weekday label (13pt) above a 32pt circle. Today's column sits in a white capsule with a 1.5pt rose 35% outline.
- **Tab capsule**: 68pt tall, 20pt side margins, white, shadow rose 16% / r22 / y10; four items around a 50pt gradient plus.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; vertical stack gap 14pt between blocks; 8pt between fill bars.
- Header band is 44pt; the week strip follows immediately, then chips, then the summary card, then bars.
- Bottom content inset 96pt so the last bar fades under the tab capsule rather than colliding with it.

## 6. Data, Media & Interactive States

- **Ring**: 13pt stroke, rose-wash track, coral→pink arc, round cap, heavy percentage centred.
- **Heat grid**: 7 × 5 rounded cells (30pt tall, 10pt radius) on a five-step rose ramp `#FBEDF0 → #FFD9E0 → #FFB5C2 → #FA8399 → #F4566F`; date numerals turn white from step 3. Today has a 1.8pt ink outline; future days are dashed hairline outlines. All five week rows are always shown, oldest week first, directly under the weekday labels.
- **Big fill bar ticks**: 250 ml tick marks are 8pt tall and sit along the bottom edge of the bar, 7pt up, so they never cross the emoji or the percentage.
- **Weekday bars**: 10pt-radius columns in `#FFC9D2`; only the best day takes the gradient and a rose value label.
- **Empty day**: bars show wash only — the row is never grey or disabled-looking.

## 7. Do's & Don'ts

**Do**
- Let the row itself carry progress; the fill bar replaces progress lines, rings and checkboxes in lists.
- Give every habit one hue and use it for its bar, calendar and tiles.
- Keep ink text on bars — pastels are backgrounds, never text colours.

**Don't**
- Don't use the coral→pink gradient more than once per screen (the tab plus aside).
- Don't add borders or dividers to cards and bars; spacing separates them.
- Don't use grey canvases, black shadows or square corners.
- Don't use system `List`, `Form` or large-title navigation bars.
