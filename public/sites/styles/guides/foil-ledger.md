---
version: alpha
name: Foil Ledger
description: "A collector's portfolio style on true black: a sea-glass teal area chart that glows up from the floor like stage light, a rounded geometric sans for headlines and money, one teal word highlighted per headline, and a single slab of marigold yellow reserved for the next action. Cards are the only colourful objects — everything else is black, charcoal and teal."
colors:
  primary: "#52D3B8"
  accent: "#F8C52A"
  dark:
    canvas: "#040605"
    surface: "#0F1413"
    raised: "#181E1D"
    dock: "#121716"
    hairline: "#242C2A"
    teal: "#52D3B8"
    teal-mid: "#2E9C8A"
    teal-deep: "#17544B"
    teal-night: "#0A2A26"
    yellow: "#F8C52A"
    yellow-ink: "#1B1503"
    text: "#F5F8F7"
    secondary: "#9BA8A4"
    tertiary: "#5E6A67"
    loss: "#F2706A"
    card-stock: "#E9E4D2"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 39px, fontWeight: 800, lineHeight: 1.08, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 42px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.5px }
  tab-head: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  panel-head: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  row: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.3 }
  delta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 3.2px }
  dock: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bar: 4px
  button: 12px
  panel: 14px
  dock-item: 13px
  dock: 18px
  card: 7%
  pill: 9999px
spacing:
  margin: 16px
  text-margin: 20px
  panel-padding: 16px
  panel-gap: 14px
  row-padding-v: 9px
  button-height: 54px
  dock-height: 60px
  chart-height: 190px
---

# Design System: Foil Ledger (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Foil Ledger treats a binder of trading cards the way a brokerage treats a portfolio, and it looks the part: a **true-black room** (`#040605`) lit by one colour. That colour is a sea-glass **teal** (`#52D3B8`) that does three jobs and no others — it draws the chart, it marks a gain, and it highlights exactly one word in a headline.

The signature move is the **floor glow**. On showcase screens a radial wash of deep teal (`#17544B` → `#0A2A26` → clear) rises from behind the hero object, then fades back to black before it reaches the bottom edge. The same idea repeats in miniature in every area chart: a 2pt teal line with a fill that starts at 62% teal and dissolves to nothing, so the data seems to emit light rather than sit on a surface.

Against all this cool darkness sits one warm object: a **marigold slab button** (`#F8C52A`, near-black label, 12pt radius — deliberately a slab, not a capsule). Yellow is the "go" colour and appears at most twice per screen: the primary button and one small text affordance (Skip, an eyebrow, a bell).

The cards themselves are the only place full colour is allowed. Each is drawn in code: cream card stock, a two-stop gradient art window with a line motif, and a diagonal foil sheen. They are fanned, tilted in 3D or shrunk to 34pt row thumbnails, and always cast a heavy black shadow.

**Key Characteristics:**
- True-black canvas `#040605`; charcoal panels `#0F1413` with a 0.5pt `#242C2A` hairline, 14pt radius
- Teal floor glow behind hero objects; never a flat coloured background
- Rounded geometric sans (SF Pro Rounded 700–800) for headlines, money and buttons; SF Pro for rows
- One teal word per headline; the rest stays white
- Marigold slab CTA, 54pt tall, 12pt radius, soft yellow under-glow
- Area chart: 2pt teal line, teal-to-clear fill, white end dot ringed in teal, no axes or gridlines
- White capsule marks the selected time range; teal 2.5pt underline marks the selected top tab
- Floating dock: charcoal 18pt-radius bar, selected item is a deep-teal rounded tile
- Wide-tracked teal micro-caps (tracking 2.6–3.2) for brand line and set names

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#040605` — every screen's base. Slightly green-black so teal sits naturally on it.
- **Surface** `#0F1413` — list panels, stat tiles.
- **Raised** `#181E1D` — secondary square buttons, the currency chip.
- **Dock** `#121716` — tab dock and circular nav buttons (85% opacity over glow).
- **Hairline** `#242C2A` at 0.5pt — panel borders and row separators; separators start after the thumbnail.

### Teal family (data + gain)
- **Teal** `#52D3B8`: chart strokes, positive deltas, highlighted headline word, links ("View All"), the first allocation segment.
- **Teal Mid** `#2E9C8A`: second allocation segment only.
- **Teal Deep** `#17544B`: selected dock tile, glow core.
- **Teal Night** `#0A2A26`: tag backgrounds ("In binder ×1", "+49.9%"), glow falloff, promo panel gradient start.

### Yellow (action)
- **Marigold** `#F8C52A`: primary button fill, Skip / next arrow, active page dot, one eyebrow or highlighted stat. Label on yellow is **Yellow Ink** `#1B1503`, never white.

### Text
- **Text** `#F5F8F7` headlines, row titles, prices. **Secondary** `#9BA8A4` descriptions and sublabels. **Tertiary** `#5E6A67` timestamps, counts, inactive month letters.
- **Loss** `#F2706A` only for negative deltas and negative bars. It never appears as a fill larger than a 13pt bar.

Contrast: Text on Canvas 19:1; Secondary on Surface 7.4:1; Teal on Canvas 10.6:1; Yellow Ink on Marigold 11.8:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 39pt | 800 | −0.6 | Cover headline, two centred lines |
| Figure | SF Pro Rounded | 42pt | 800 | −0.8 | Portfolio value, total return |
| Title | SF Pro Rounded | 31pt | 800 | −0.5 | Card name on detail |
| Tab Head | SF Pro Rounded | 19pt | 700 / 500 | 0 | Overview / Returns switch |
| Panel Head | SF Pro Rounded | 16pt | 700 | 0 | "Most Valuable", "Price by condition" |
| Button | SF Pro Rounded | 18pt | 700 | 0 | Slab CTA |
| Lede | SF Pro | 17pt | 400 | 0 | Cover supporting copy, centred |
| Row | SF Pro | 14.5pt | 600 | 0 | Item names; prices at 700 |
| Meta | SF Pro | 12pt | 400 | 0 | Condition, set number, counts |
| Delta | SF Pro | 12–14pt | 600 | 0 | Signed change, teal or loss |
| Eyebrow | SF Pro | 10.5–11.5pt | 700 | +1.4 to +3.2 | Brand line, set name, promo tag |
| Dock | SF Pro | 10.5pt | 600 | 0 | Dock labels |

Principles: money is always rounded-heavy with `.monospacedDigit()`. All-caps appears only in wide-tracked eyebrows, never in buttons or headings. Headlines are centred on showcase screens and left-aligned on working screens.

## 4. Component & Surface Craft

- **Foil card**: aspect 1 : 1.4, corner radius 7% of width, cream stock `#E9E4D2`, 6% inner padding. Art window takes 62% of height with a gradient + Canvas line motif and a white diagonal sheen in screen blend. Below: name in rounded heavy, two faint rule lines, mono set number, a sparkle glyph. 0.5pt white 35% edge; shadow `black 55% / r 8% / y 5%`.
- **Card fan**: three cards; outer two 128pt wide rotated ±16° about their bottom edge and pushed ±84pt, centre card 150pt on top. A blurred teal ellipse sits under the fan.
- **Slab button**: 54pt tall, 12pt continuous radius, marigold fill, shadow `yellow 28% / r18 / y8`. On cover it is inset 56pt per side so it reads as an object, not a bar.
- **Panel**: surface fill, 14pt radius, hairline. Header row (panel head + tertiary note), rows at 9pt vertical padding, optional centred teal "View All".
- **Holding row**: 34pt card thumbnail (fixed 1:1.4 stock, art window + two rule lines, no text) · name + meta · right-aligned price over delta.
- **Top switch**: two rounded titles with a 2.5pt teal capsule under the active one; currency chip (30pt capsule, teal coin glyph) right-aligned.
- **Range picker**: six evenly spaced labels; active is a 44×34 white capsule with black text.
- **Dock**: floats 18pt from the sides, 5pt inner padding, items 50pt tall; selected item gets a teal-deep 13pt-radius tile and filled glyph.
- **Ticker pill**: 36pt capsule, 22pt teal circle with up-right arrow, name in white, change in teal.
- **Nav circles**: 40pt, dock colour at 85%, hairline ring.

## 5. Layout, Spacing & Rhythm

- Panels use a 16pt screen margin; free text and big figures use 20pt.
- Panel gap 14pt; figure → chart 14pt; chart → range picker 14pt; picker → first panel 22pt.
- The main chart runs **full bleed**, from the left edge to its end dot (8pt shy of the right edge), 190pt tall. Charts inside panels bleed to the panel's bottom corners.
- Cover order, top to bottom: wordmark, headline, lede, card fan (flexible space above and below), ticker pill, slab button, pager row (Skip · dots · arrow).
- Detail keeps a sticky action bar: 54pt square bell button + slab button over a canvas fade.
- Bottom content inset ≥ 100pt so the dock never covers a row; a canvas-coloured scrim fades in 24pt above the dock and is opaque beneath it, so scrolled content never ghosts through.

## 6. Data, Media & Interactive States

- **Area chart**: no axes, no grid, no labels. The line may step sharply — value jumps are part of the story. End point is an 8pt white dot with a 2pt teal ring.
- **Sparklines**: 54×22, 1.8pt stroke, teal for up and loss red for down, no fill.
- **Monthly bars**: 13pt wide, 4pt radius, diverging from a 1pt hairline baseline; gains teal at 42%, the highlighted month at 100%; losses red at 80% below the line.
- **Allocation**: one 14pt segmented bar with 3pt gaps (teal, teal-mid, marigold, grey), followed by a legend table with value and share.
- **Deltas**: always signed (`+17.2%`, `−1.7%`), semibold, coloured; never wrapped in a coloured box except the hero percentage tag on teal-night.
- **Ownership**: a 7pt teal dot leads the row you own; others get a hairline-grey dot.
- **Pager**: 8pt dots in `#B9C2BF`; active dot stretches to a 20×8 marigold capsule.
- **Pressed**: slab scales to 0.97 and loses its glow; rows flash Raised.

## 7. Do's & Don'ts

**Do**
- Keep the canvas black and let teal light come from behind or beneath objects.
- Highlight one word per headline in teal and leave the rest white.
- Reserve marigold for the single next action and one small companion affordance.
- Let cards be the only multicolour elements on screen, and give them real shadows.
- Show money in rounded heavy, monospaced digits, with a signed delta directly beneath.

**Don't**
- Don't use teal as a button fill or yellow as a data colour for gains.
- Don't add gridlines, axis labels or legends to the hero chart.
- Don't use capsule-shaped primary buttons — the slab's 12pt radius is part of the identity.
- Don't lighten panels beyond `#181E1D` or add blur/glass materials.
- Don't use red for anything but a negative number.
