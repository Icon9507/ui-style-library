---
version: alpha
name: Oxblood Crate
description: "A record-shop-at-midnight iOS style: grainy charcoal canvas, oversized compressed poster type printed in oxblood red, one embossed ivory slab as the only bright object, section heads that sit on a thin red rule, and a tab bar whose top edge swells around a raised ivory shutter. Sleeves and discs are drawn, never photographed; money is always set in the poster face."
colors:
  primary: "#EFE6D2"
  accent: "#D8402F"
  dark:
    canvas: "#141312"
    surface: "#1F1D1B"
    raised: "#292624"
    bar-top: "#262321"
    bar-bottom: "#191716"
    hairline: "#35302C"
    red: "#D8402F"
    oxblood: "#7A2A24"
    oxblood-deep: "#4A1F1C"
    ivory: "#EFE6D2"
    ivory-deep: "#CDBFA2"
    on-ivory: "#161412"
    text: "#F5F0E6"
    secondary: "#A39C90"
    tertiary: "#6E675E"
    gain: "#9DBF8E"
    wood: "#8A5630"
    wax: "#0A0A0A"
typography:
  wordmark: { fontFamily: SF Pro Compressed, fontSize: 204px, fontWeight: 900, lineHeight: 1.0 }
  figure: { fontFamily: SF Pro Compressed, fontSize: 92px, fontWeight: 900, lineHeight: 0.9 }
  title: { fontFamily: SF Pro Compressed, fontSize: 44px, fontWeight: 900, lineHeight: 1.0 }
  headline: { fontFamily: SF Pro Compressed, fontSize: 36px, fontWeight: 800, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Compressed, fontSize: 30px, fontWeight: 800, lineHeight: 1.0 }
  price: { fontFamily: SF Pro Compressed, fontSize: 26px, fontWeight: 800, lineHeight: 1.0 }
  button: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  stamp: { fontFamily: SF Pro Condensed, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  stamp: 3px
  banner: 4px
  chip: 4px
  card: 6px
  slab: 6px
  sleeve: 4px
  shutter: 9999px
spacing:
  margin: 16px
  card-padding: 14px
  row-padding: 12px
  section-gap: 26px
  head-rule-gap: 8px
  slab-height: 72px
  tab-height: 60px
  shutter-size: 78px
  shutter-lift: 30px
---

# Design System: Oxblood Crate (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Oxblood Crate looks like the back room of a record shop after closing: a charcoal wall (`#141312`) with visible paper grain, a gig poster printed in one red ink, and a single cream price tag catching the light. Nothing is glossy and nothing glows. Depth comes from print texture and from objects — a disc, a sleeve, a wooden shelf edge — overlapping each other the way they do in a crate.

The signature move is **poster type against one ivory slab**. Headlines, section heads and every dollar figure are set in a compressed heavy face, tall and tight, as if screen-printed. Section heads are red (`#D8402F`) and sit on a 1pt oxblood rule (`#7A2A24`). Against all that dark, there is exactly one bright surface per screen: an embossed ivory slab (`#EFE6D2`) carrying the primary action in near-black ink. The same ivory returns in the round shutter button that rises out of the tab bar, whose red top edge curves up around it.

**Key Characteristics:**
- Charcoal canvas `#141312` with a deterministic speckle grain layer over the whole screen
- Compressed heavy poster type for wordmark, headlines, section heads and all prices
- Red `#D8402F` for section heads, the chart line and the top decade bar; oxblood `#7A2A24` for rules and stamps
- One embossed ivory slab per screen (72pt, 6pt radius, top-light bevel, grain, hard drop shadow)
- Section head = red poster title + small chevron + 1pt oxblood rule beneath
- Tab bar with a swelling red top edge and a 78pt raised shutter (dark ring, ivory face)
- Drawn media only: Canvas vinyl discs with grooves and conic sheen, procedural printed sleeves

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#141312`: the only background, always under grain.
- **Surface** `#1F1D1B`: cards, tiles, unselected chips, circular icon buttons.
- **Bar** `#262321 → #191716`: tab bar and bottom action bar gradient.
- **Hairline** `#35302C` (0.5pt): card borders, row separators, dashed chart grid.

### Ink
- **Red** `#D8402F`: section heads, screen title on Value, chart stroke, peak bar, negative deltas, the 2pt cap on the value card.
- **Oxblood** `#7A2A24`: head rules, tab bar edge, stamp borders, non-peak bars.
- **Oxblood Deep** `#4A1F1C`: banner fill, stamp fill, low end of the range bar.
- **Ivory** `#EFE6D2` → `#CDBFA2`: the slab, the shutter face, selected chip / grade / range segment, price figures.
- **On-Ivory** `#161412`: any glyph or label printed on ivory.

### Text
- **Text** `#F5F0E6` for titles and values; **Secondary** `#A39C90` for artists and captions; **Tertiary** `#6E675E` for catalog numbers, axis labels and idle tabs.

### Signals
- **Gain** `#9DBF8E`: positive deltas only — a small triangle and percentage, or one filled tag on the Value screen. Never a button.
- Losses reuse Red. Flat is Tertiary.

Red is display ink only (≥ 24pt), never body copy.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Wordmark | SF Pro Compressed | 204pt | 900 | Cover hero, bled off the left edge, red gradient + grain |
| Figure | SF Pro Compressed | 92pt | 900 | Collection total on Value |
| Title | SF Pro Compressed | 44–50pt | 900 | Screen and record titles, all caps |
| Headline | SF Pro Compressed | 36pt | 800 | Cover promise line, single line, leading-aligned; scales down to fit inside the 16pt margins |
| Section | SF Pro Compressed | 30pt | 800 | Red section heads, title case |
| Price | SF Pro Compressed | 24–34pt | 800 | Every dollar amount in rows, cards, tiles |
| Button | SF Pro | 18–22pt | 700 | Slab labels |
| Row Title | SF Pro | 16pt | 600 | Record names, spec values |
| Body / Meta | SF Pro | 15 / 13pt | 400 | Banner copy, artist · year |
| Stamp | SF Pro Condensed | 12–15pt | 700 | Grade chips, match stamp, range segments |

Principles: poster face shouts, SF Pro explains. Money is never set in the regular width. Use `.width(.compressed)` for display and `.width(.condensed)` for stamps; `.monospacedDigit()` on regular-width numerals. All caps only for screen titles and stamps.

## 4. Component & Surface Craft

- **Ivory slab**: full width minus 16pt margins, 72pt tall (58pt in an action bar), 6pt radius. Fill gradient `#F6EFDF → #EFE6D2 → #CDBFA2` top to bottom, light grain, 1.5pt bevel stroke from white 90% to `#8F8468`, shadow `black 60% / r10 / y6`. Icon + label in On-Ivory.
- **Section head**: red Section title, 13pt bold chevron in Tertiary, then either an ellipsis or a 13pt Secondary note at the trailing edge; 8pt below, a 1pt Oxblood rule.
- **Oxblood banner**: 66pt, 4pt radius, gradient `#5C2420 → #4A1F1C`, heavy grain, outline glyph + two lines of ivory body.
- **Stamp / grade chip**: 20pt tall, 3pt radius, Oxblood Deep fill, 0.75pt Oxblood border, ivory condensed bold.
- **Shelf row**: 58pt sleeve, title / artist · year / chip + catalog number, trailing price in poster face with a delta beneath; 0.5pt hairline under each row.
- **Tab bar**: 60pt, bar gradient; top edge is a 1.25pt Oxblood stroke that rises 26pt in a smooth bump across the centre 140pt. Four tabs, selected in Text, idle in Tertiary.
- **Shutter**: 78pt dark gradient ring, 2pt black inner groove, 60pt ivory radial face, camera glyph in On-Ivory; lifted 30pt above the bar.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; section gap 26pt; 14–16pt between a head rule and its content.
- Cover: hero block 304pt bleeding under the status bar, then headline, slab, banner, and two section heads; the second head is allowed to slide under the tab bar. Only the wordmark and disc bleed past the screen edges (clipped inside the hero); everything below the hero keeps the 16pt margin.
- Lists run edge to margin with hairline separators — no enclosing card.
- Bottom inset ≥ 130pt so content clears the bar and the raised shutter.

## 6. Data, Media & Interactive States

- **Vinyl disc**: `#0A0A0A` body, 0.6pt groove rings at alternating 3.5% / 7% white with a silent band every ninth ring, two-wedge conic sheen, dead-wax ring at 42% radius, coloured label at 34.5% with radial shading and three printed bars, spindle hole in canvas colour.
- **Sleeve art**: five procedural prints (rising sun, diagonal bands, corner arcs, dot matrix, typographic block) in a three-colour palette per record, with print speckle and a diagonal light-to-shade wash. Sleeves carry no live text — the printed bars stand in for type, so nothing is ever overlaid on them.
- **Value chart**: 2.5pt Red smooth line, area fill Red 34% → 0%, four dashed hairline gridlines, ivory end dot with an 18pt halo.
- **Decade bars**: 14pt tall, 2pt radius, Surface track; Oxblood fill, Red for the peak only.
- **Deltas**: triangle + percentage; Gain green up, Red down, Tertiary "Flat".

## 7. Do's & Don'ts

**Do**
- Keep exactly one ivory slab per screen; let the shutter be its only echo.
- Set every price in the compressed face, in ivory.
- Put a 1pt oxblood rule under every section head.
- Let discs overlap sleeves and sleeves overlap edges — objects should feel stacked.

**Don't**
- Don't round corners past 6pt or use capsules (the shutter is the single circle).
- Don't use red for body text or for buttons.
- Don't add blur, glass or glow; shadows are hard and black.
- Don't use photographs or remote images; all media is drawn.
