---
version: alpha
name: Rosehip Meadow
description: "A warm, editorial award-travel iOS style: cream canvas, a serif for titles and destinations, SF Pro for everything functional, one hot rosehip pink for actions, and two soft gradients — sunrise (peach to rose) and meadow (sage to teal) — on tiles, tags and painted landscape heroes. Crisp 5pt corners; the tab bar marks the current tab with a thin pink top line."
colors:
  primary: "#F5245F"
  accent: "#3C8C80"
  light:
    canvas: "#FFFCF7"
    surface: "#FFFFFF"
    well: "#F1EEE9"
    hairline: "#E3DFD9"
    ink: "#2E2A25"
    text: "#1F1D1A"
    secondary: "#74787A"
    tertiary: "#A9ACAD"
    rose-tint: "#FFE3EA"
    peach: "#FBC48C"
    sage: "#CFE3D6"
    teal: "#3C8C80"
  dark:
    canvas: "#1A1715"
    surface: "#24201D"
    well: "#2E2925"
    hairline: "#3B3531"
    ink: "#F5F0E8"
    text: "#F2EDE6"
    secondary: "#A3A6A7"
    tertiary: "#6F7273"
    rose-tint: "#4A1E2B"
    peach: "#E9A974"
    sage: "#2C3F37"
    teal: "#7FC4B4"
typography:
  title: { fontFamily: New York, fontSize: 34px, fontWeight: 400, lineHeight: 1.1 }
  destination: { fontFamily: New York, fontSize: 50px, fontWeight: 400, lineHeight: 1.0 }
  section: { fontFamily: New York, fontSize: 19px, fontWeight: 500, lineHeight: 1.2 }
  hero: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.02, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.1 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
rounded:
  tag: 3px
  button: 5px
  image: 5px
  tile: 8px
  card: 12px
  search: 9999px
  capsule: 9999px
spacing:
  margin: 20px
  tile-gap: 12px
  card-padding: 16px
  card-gap: 12px
  section-gap: 24px
  button-height: 52px
  search-height: 60px
---

# Design System: Rosehip Meadow (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The showcase product is **Alba**, a fictional app that finds flights you can book with points.

## 1. Visual Theme & Atmosphere

Rosehip Meadow reads like a travel magazine that happens to be a tool. The canvas is a warm cream (`#FFFCF7`), and the page is mostly empty: a serif title, a few bordered white cards, and one loud colour. That colour is **rosehip pink** (`#F5245F`) — it fills the primary button, marks the selected tab and the best price, and appears nowhere else as a flat fill.

Warmth comes from two gradients. **Sunrise** runs peach `#FBC48C` → coral `#F58C7F` → rose `#F0527F`; **meadow** runs sage `#CFE3D6` → `#74B0A1` → teal `#3C8C80`. They appear as a pair of equal tiles and in the **painted landscape**: a Canvas-drawn scene of five overlapping ridges, each darker than the last, with a haze band in every valley, a sun glow and a row of cypress silhouettes (omitted wherever a headline sits over the scene, so type never collides with the trees). The landscape is the hero image and the destination card — there are no photographs.

Shapes are crisp: 5pt on buttons and imagery, 8pt on tiles, 12pt on data cards. Only the search field and small outlined actions are capsules.

**Key Characteristics:**
- Cream canvas `#FFFCF7`; white cards with a 1pt `#E3DFD9` border and no shadow
- Serif (New York) for the wordmark, centred screen titles, section heads, airport codes and destination names; SF Pro for all controls and data
- One flat accent: rosehip `#F5245F` for the primary button, selected states and the winning price
- Sunrise and meadow gradients as a matched pair of tiles; sunrise also fills tags, the banner and the hero capsule
- Painted layered-hill landscape with valley haze as the only imagery
- 5pt-radius full-width buttons, 52pt tall: rose for the main action, espresso `#2E2A25` for the secondary
- Flat white tab bar; the selected tab is pink with a 2pt pink line on the bar's top edge


## 2. Color Palette & Roles

### Ink
- **Text** `#1F1D1A`: serif titles, row titles, figures.
- **Ink** `#2E2A25`: icons, outlined capsule strokes, the espresso secondary button.
- **Secondary** `#74787A`: a cool grey for supporting lines.
- **Tertiary** `#A9ACAD`: unselected segment labels, axis letters, route arrows.

### Surfaces
- **Canvas** `#FFFCF7`: every screen background.
- **Surface** `#FFFFFF`: cards, search capsule, tab bar, sticky action bar.
- **Well** `#F1EEE9`: segmented control track, empty bar tracks, "no seats" days.
- **Hairline** `#E3DFD9` (1pt): card borders, dividers, the base rule under underline tabs.

### Accent discipline
- **Rosehip** `#F5245F`: one primary button per screen, selected tab, selected underline, matched price, the peak bar in a chart, the border of the chosen option.
- **Rose tint** `#FFE3EA`: icon circles, quiet "watching" tags, the selected option's wash at 35%.
- **Sunrise gradient**: left tile of a pair, filled tags, the notice banner, the hero capsule, the selected day.
- **Meadow gradient**: right tile of a pair only. **Teal** `#3C8C80` on its own is the positive signal (nonstop, seat found, growth) — never green.

Contrast: Text on Canvas 16.4:1; Secondary on Surface 4.5:1; white on Rosehip 3.9:1, so rose buttons use 17pt semibold or larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Title | New York | 34pt | 400 | 0 | Centred screen title |
| Destination | New York | 50 / 30pt | 400 | 0 | City name over a landscape, white |
| Section | New York | 19pt | 500 | 0 | Sentence-case group heads |
| Hero | SF Pro | 40pt | 700 | −0.8 | Two-line promise on the hero, white |
| Figure | SF Pro | 24 / 19pt | 700 | 0 | Balances and point prices, tabular |
| Button | SF Pro | 17pt | 600 | 0 | Full-width actions |
| Body / Meta | SF Pro | 14.5 / 13pt | 400 | 0 | Supporting lines |
| Tag | SF Pro | 10.5pt | 700 | +0.6 | Uppercase tags only |

Principles: the serif names places and pages; the sans states facts and prices. Serif is regular weight at large sizes — never bold. Point prices use `.monospacedDigit()`. Uppercase is reserved for 18pt-tall tags.

## 4. Component & Surface Craft

- **Search capsule**: white, 60pt tall, shadow `#6B4A2E 14% / r12 / y4`; magnifier, route in 17pt medium, a single-line 13.5pt secondary line of date • cabin • travelers (never wraps).
- **Hero**: 262pt tall landscape, 5pt radius, bold white sans headline and a 48pt sunrise capsule with a rose glow beneath it.
- **Gradient tile pair**: two equal tiles, 8pt radius, 12pt gap; a 34pt translucent white icon circle, a bold white figure and a 13.5pt label.
- **Alert card**: white, 8pt radius, 16pt padding. Serif route, tag on the right, a 14-segment availability strip (6pt tall), a hairline, then program and price. Matched cards take a rose border at 55%.
- **Buttons**: 52pt tall, 5pt radius. Rose is primary; espresso is secondary and may sit beside it at a fixed 104pt width.
- **Tab bar**: flat white, upward shadow `black 6% / r10`; four line icons at 22pt with 11pt labels; selected tab is rose with a 2pt line across its full cell width at the top edge.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; tile and card gap 12pt; card padding 16pt; section gap 24–26pt.
- Horizontal carousels start at the 20pt margin and let the next card peek 30–50pt past the right edge.
- Detail: the landscape bleeds under the status bar (356pt) and the itinerary card overlaps it by 34pt.
- A sticky action bar replaces the tab bar on detail screens; never show both.

## 6. Data, Media & Interactive States

- **Bars**: 12 monthly columns, top corners 3pt, coral-to-peach vertical gradient at 75% opacity; the peak month is solid rose with a rose value label above and a bold rose axis letter. Three faint gridlines, no y-axis labels.
- **Availability strip**: Well = no seats, peach = economy only, rose = seats in the watched cabin.
- **Deltas**: teal text on a 60% sage chip with an up-right arrow.
- **Landscapes**: four palettes (green dawn, rose dusk, blush mist, sea teal); same ridge geometry, different seed. A bottom scrim of black 18–32% keeps white text readable.

## 7. Do's & Don'ts

**Do**
- Keep rosehip to one filled button per screen and let gradients carry the rest of the warmth.
- Pair sunrise with meadow; a sunrise tile alone looks unfinished.
- Set every screen title and place name in the serif, regular weight.
- Keep button and image corners at 5pt so the search capsule stays the only large pill.

**Don't**
- Don't use photographs, stock imagery or emoji; destinations are painted landscapes.
- Don't add shadows to bordered cards — only the search capsule and the overlapping itinerary card float.
- Don't round buttons into capsules or cards past 12pt.
- Don't use red or green for status; use rose for "act now" and teal for "good".
