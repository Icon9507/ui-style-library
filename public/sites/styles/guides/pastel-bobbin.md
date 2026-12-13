---
version: alpha
name: Pastel Bobbin
description: "A soft, craft-table iOS style for a beginner sewing course: cool off-white canvas, oversized pastel gradient cards outlined in a 2pt white piping, hand-drawn fabric objects sitting at the bottom of each card, translucent ink tag chips, and one confident coral capsule for the primary action. Progress is never a plain bar — it is a row of running stitches that turn coral as you sew."
colors:
  primary: "#F0604F"
  accent: "#E8772E"
  light:
    canvas: "#F4F6F3"
    surface: "#FFFFFF"
    well: "#ECEFEB"
    hairline: "#E3E6E2"
    ink: "#1C1C1E"
    secondary: "#6B6F6C"
    tertiary: "#A4A8A5"
    coral: "#F0604F"
    coral-top: "#F46D5C"
    coral-wash: "#FDE9E6"
    coral-soft: "#F9CFC8"
    laurel: "#E8772E"
    gold: "#F2B93B"
    lilac-top: "#F3E8FC"
    lilac-bottom: "#E2D3F6"
    lilac-deep: "#7B5BA8"
    sky-top: "#E2F3FB"
    sky-bottom: "#C9E5F5"
    sky-deep: "#3F7896"
    blush-top: "#FEE7E9"
    blush-bottom: "#FACFD5"
    blush-deep: "#B0506A"
    butter-top: "#FDF4D6"
    butter-bottom: "#F8E4A8"
    butter-deep: "#8C6A14"
    mint-top: "#E2F5E8"
    mint-bottom: "#C6E9D2"
    mint-deep: "#3C7A56"
    peach-top: "#FEECDD"
    peach-bottom: "#FBD6BA"
    peach-deep: "#A65A2A"
typography:
  display: { fontFamily: New York, fontSize: 37px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.8px }
  title: { fontFamily: New York, fontSize: 31px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  card-title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.45 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  pastel-card: 30px
  white-card: 26px
  tile: 22px
  thumb: 16px
  sheet-top: 32px
  chip: 9999px
  button: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-margin: 16px
  card-padding: 20px
  card-gap: 14px
  section-gap: 24px
  chip-height: 30px
  button-height: 58px
  tab-height: 64px
  piping: 2px
---

# Design System: Pastel Bobbin (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode only.

## 1. Visual Theme & Atmosphere

Pastel Bobbin looks like a tidy cutting table in morning light. The canvas is a cool off-white with a breath of green (`#F4F6F3`), and on it lie **big pastel cards** — lilac, sky, blush, butter, mint, peach — each a gentle top-to-bottom gradient finished with a **2pt pure white piping** and a wide, faint shadow. The piping is what makes the cards feel sewn rather than printed: every pastel surface, from a 128pt mosaic tile to a supply chip, carries it.

Each card holds one finished object drawn in flat, saturated fabric colours, resting on a blurred floor shadow in the lower two thirds. Above it: a bold sans title, translucent ink chips naming the skills, and a grey glass play badge.

Colour is abundant but calm, so action gets a single loud voice: **coral** (`#F0604F`). It fills the 58pt capsule button, marks today, and threads through the signature **stitch progress** — a dashed line of running stitches where finished stitches are coral and ends in a white-ringed knot. Serif (New York semibold) is reserved for the three or four moments that should feel personal: the cover promise, the greeting, a project name.

**Key Characteristics:**
- Cool off-white canvas `#F4F6F3`; never pure white as a background
- Pastel gradient cards, 30pt continuous radius, 2pt white piping, shadow `black 7% / r14 / y6`
- One flat fabric illustration per card, bottom-weighted, with a blurred floor shadow
- Coral capsule CTA, 58pt tall, subtle vertical gradient and a coral glow shadow
- Stitch progress: 2.4pt dashes `[7, 6]`, coral done / Ink 14% remaining, 9pt knot
- Floating white tab capsule; selected tab sits in a coral-wash pill

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#1C1C1E`: titles, figures, selected filter pill fill.
- **Secondary** `#6B6F6C`: descriptions, dates, counters.
- **Tertiary** `#A4A8A5`: unselected tabs, inactive bar values.
- **Surface** `#FFFFFF`: white cards, tab capsule, filter pills, piping.

### Action
- **Coral** `#F0604F` (gradient from `#F46D5C`): primary button, today's bar, completed steps, stitch progress, selected tab.
- **Coral wash** `#FDE9E6`: selected tab pill. **Coral soft** `#F9CFC8`: past days in the bar chart.

### Pastel families
Six families — lilac, sky, blush, butter, mint, peach — each defined in the front matter as `top` → `bottom` gradient stops plus a `deep` tone for small text and icons on that pastel. Pastels are surfaces only. Text on a pastel is Ink, or that family's Deep for small meta; never coral on blush.

- **Laurel** `#E8772E` wreaths and **Gold** `#F2B93B` stars appear only beside a social-proof or streak figure.

Contrast: Ink on Canvas 15.6:1; Secondary on Surface 5.2:1; each Deep on its own pastel ≥ 4.5:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 37pt | 600 | −0.8 | Cover promise, centred, 2 lines |
| Title | New York | 30–32pt | 600 | −0.6 | Greeting, screen title, project name |
| Figure | SF Pro | 54pt | 700 | −1.5 | Streak number between laurels |
| Card Title | SF Pro | 22pt | 700 | −0.3 | Project name on a pastel card |
| Section | SF Pro | 17–19pt | 700 | 0 | Group headings |
| Body | SF Pro | 15.5pt | 400 | 0 | Descriptions, line spacing +3.5 |
| Chip | SF Pro | 14pt | 500 | 0 | Skill tags |

Principles: serif greets, bold sans labels, regular sans explains. Sentence case for copy, Title Case for project names and skill chips. All counters and durations use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Project card**: pastel gradient, 30pt radius, white piping. Top row (20pt padding): title + chip row on the left, 38pt play badge (Ink 26% circle, white glyph) on the right. Illustration 158pt tall, inset 30pt. Footer: clock + `20 min · 5 steps` left, level right, both in the family's Deep.
- **White card**: `#FFFFFF`, 26pt radius, no border, shadow `black 5% / r12 / y5`. Holds charts, lists and the continue strip.
- **Coral button**: full-width capsule, 58pt, white label with a trailing arrow or play glyph, shadow `coral 32% / r16 / y8`. One per screen.
- **Step row**: 30pt dot — coral with a white check (done), white with a 2pt coral ring and coral number (current), Well with Secondary number (upcoming) — joined by a vertical dashed stitch; a duration pill on the right, coral for the current step.
- **Tab capsule**: floating, 20pt side margins, white, 0.5pt hairline, shadow `black 10% / r20 / y8`; four items, selected in coral inside a coral-wash pill.

## 5. Layout, Spacing & Rhythm

- Text aligns to a 20pt margin; cards run wider at 16pt so the piping almost touches the screen edge.
- Cover: three rows of 128pt tiles, offset horizontally and bled off the top and sides, fading into the canvas; copy centred beneath; button pinned to the bottom.
- Detail: a 376pt full-bleed pastel hero; the illustration spans the full width and sits low enough that its bottom edge tucks behind the content sheet (never a visible crop line); the sheet overlaps the hero by 30pt with a 32pt top radius in canvas colour.
- Stat tiles: labels always reserve two lines so the three tiles in a row share one height.
- Scrolling content ends with ≥ 120pt of bottom padding so nothing hides behind the tab capsule or CTA.

## 6. Data, Media & Interactive States

- **Stitch progress**: the only progress indicator. 12pt tall, dashes `[7, 6]`, round caps; value shown by coral dashes ending in a knot. Never animate the dash phase.
- **Bars**: 26pt-wide columns, 9pt radius, on a 104pt scale; past days Coral soft, today solid Coral with a bold weekday label; value printed above each bar.
- **Illustrations**: drawn in Canvas from ellipses, rounded squares and Bézier loops; saturated mid-tones, white dots or stripes as print, white dashed stitching (1.6pt, `[5, 4.5]`) as detail, one blurred shadow at 13% black beneath.

## 7. Do's & Don'ts

**Do**
- Give every pastel surface its white piping.
- Keep one illustration per card and let it breathe in the lower two thirds.
- Keep coral for the one thing to do next.

**Don't**
- Don't put two coral buttons on one screen, or use coral as a card fill.
- Don't use photos, emoji or SF Symbols as card artwork.
- Don't use solid progress bars, rings or system `List` styling.
