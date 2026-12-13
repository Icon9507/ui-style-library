---
version: alpha
name: Lime Ledge
description: "A bright, toy-solid iOS style for collection trackers: pure white canvas, friendly rounded sans, and every surface built as a 'ledge' — a white tile with a 2pt pale-grey outline and a thicker bottom edge, like a keycap seen from the front. Exactly one tile per screen lights up in lime wash with a lime outline, money is written in leaf green, and the only dark object is a near-black slab button with its own black ledge."
colors:
  primary: "#222321"
  accent: "#A5F23A"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    edge: "#E3E5E1"
    track: "#E9EBE7"
    ink: "#1D1E1C"
    secondary: "#8B8E88"
    tertiary: "#B4B7B1"
    lime: "#A5F23A"
    lime-edge: "#8ADB1E"
    lime-wash: "#F1FDDD"
    lime-tile: "#E6FAC6"
    leaf: "#55AE12"
    leaf-deep: "#3F8A08"
    button: "#222321"
    button-edge: "#000000"
  dark:
    canvas: "#121311"
    surface: "#1B1C1A"
    edge: "#2E302C"
    track: "#2A2C28"
    ink: "#F3F5F0"
    secondary: "#9A9D96"
    tertiary: "#6A6D66"
    lime: "#A5F23A"
    lime-edge: "#6FB814"
    lime-wash: "#1F2A10"
    lime-tile: "#2A3A14"
    leaf: "#9BE63A"
    leaf-deep: "#B9F26E"
    button: "#F3F5F0"
    button-edge: "#B4B7B1"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 38px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.0 }
  row: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 500, lineHeight: 1.2 }
  row-value: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  tile-value: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.2 }
  sub: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 500, lineHeight: 1.25 }
  label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  icon-tile: 10px
  chip: 13px
  row: 16px
  card: 20px
  hero: 22px
  button: 20px
  progress: 9999px
spacing:
  margin: 22px
  row-height: 54px
  tile-height: 58px
  list-row-height: 74px
  row-gap: 9px
  tile-gap: 10px
  ledge-depth: 3px
  button-ledge-depth: 4px
  outline: 2px
  button-height: 58px
---

# Design System: Lime Ledge (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The showcase product is **Waxmint**, a fictional vinyl-record collection tracker.

## 1. Visual Theme & Atmosphere

Lime Ledge feels like a tray of clean white keycaps on a white desk. The canvas is pure `#FFFFFF` and nothing floats: there are no blurred shadows on UI surfaces. Depth comes from one trick, repeated everywhere — the **ledge**. Each tile is a white rounded rectangle with a 2pt pale-grey outline (`#E3E5E1`) and a second copy of the same shape, filled with the outline colour, sitting 3pt lower.

Colour is rationed. One tile per screen is "on": its fill turns lime wash (`#F1FDDD`) and its outline and lip turn full lime (`#A5F23A`). Money and gains are written in a deeper **leaf green** (`#55AE12`), and one word of each headline is tinted the same green. The single heavy object is the **slab button** — near-black `#222321` with a pure-black 4pt lip — always pinned at the bottom.

Type is SF Pro Rounded throughout. The only rich colour beyond lime belongs to content: Canvas-drawn record sleeves in mid-century palettes.

**Key Characteristics:**
- Pure white canvas; depth from outline + bottom lip, never from blur
- Ledge tile: 2pt `#E3E5E1` outline, 3pt lip, 16–22pt continuous radius
- Exactly one lime-active tile per screen (`#F1FDDD` fill, `#A5F23A` outline and lip)
- 34pt lime-tint icon tile (`#E6FAC6`, leaf glyph) leading every row; solid lime with white glyph when active
- Leaf-green heavy figures for prices; one green word per headline
- Near-black slab button with black lip, 58pt tall, 20pt radius

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#1D1E1C`: headlines, row values, tile values, selected tab glyph.
- **Secondary** `#8B8E88`: subtitles, row labels in their resting state, tile captions.
- **Tertiary** `#B4B7B1`: back arrow, axis years, unselected tabs, catalogue metadata.
- **Button** `#222321` on **Button edge** `#000000`: the slab button and the selected filter chip.

### Surfaces
- **Canvas / Surface** `#FFFFFF` — background and tile fill are the same white; the outline separates them.
- **Edge** `#E3E5E1` — every outline, every lip, the tab bar rule.
- **Track** `#E9EBE7` — progress and bar-chart tracks.

### Lime system
- **Lime** `#A5F23A`: active outline and lip, progress fill, active icon tile, chart area tint, "New" capsule, selected tab keycap.
- **Lime edge** `#8ADB1E`: the lip under lime fills (progress, bars, tab keycap) and the chart stroke.
- **Lime wash** `#F1FDDD`: fill of the active tile only.
- **Lime tile** `#E6FAC6`: resting icon tiles and small tag capsules.
- **Leaf** `#55AE12` / **Leaf deep** `#3F8A08`: text on white and on lime tile respectively — prices, positive deltas, the tinted headline word.

Losses are never red: a falling value uses Secondary grey with a down-right arrow. Leaf is reserved for 13pt bold and larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 31pt | 700 | −0.4 | Screen headline, one word in Leaf |
| Figure | SF Pro Rounded | 35–38pt | 800 | −0.8 | Prices and collection value, Leaf |
| Title | SF Pro Rounded | 26pt | 700 | −0.3 | Item name on detail |
| Button | SF Pro Rounded | 19pt | 700 | 0 | Slab button label, white |
| Row | SF Pro Rounded | 17pt | 500 | 0 | Row label, Secondary (600 Ink when it is a statement) |
| Row value | SF Pro Rounded | 17pt | 700 | 0 | Trailing value, Ink or Leaf |
| Tab | SF Pro Rounded | 11.5pt | 700 / 500 | 0 | Tab labels |

Principles: two weights do the work — 500 for labels, 700 for values. Sentence case everywhere; the only all-caps is the tiny wordmark and sleeve artwork type.

## 4. Component & Surface Craft

- **Ledge tile**: three stacked layers — lip (Edge fill, offset y 3), face (white), outline (2pt Edge, inside). Reserve 3pt of bottom padding so lips never collide. Radius 16 for rows, 18–20 for cards, 22 for the hero.
- **Active tile**: same geometry; face `#F1FDDD`, outline and lip `#A5F23A`. Its icon tile becomes solid lime with a white glyph, and its title is Ink semibold (inactive row titles stay Secondary medium).
- **Step / value row**: 54pt tall, 12pt inner padding, icon tile + label + trailing bold value.
- **Icon tile**: 34pt square, 10pt radius, `#E6FAC6`, bold SF Symbol at 15pt in Leaf.
- **Slab button**: 58pt tall, 20pt radius, `#222321` face over `#000000` lip offset 4pt, white bold label. Pressed: face drops 3pt onto the lip.
- **Progress header**: tertiary back arrow + 14pt capsule track; the fill is lime with a 2pt darker lip and a 3pt white gloss line.
- **Tab bar**: white, 2pt Edge rule on top, four items; selected icon sits on a 52×34 lime keycap with a Lime-edge lip.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; gaps of 9–10pt between stacked ledges so lips read as a rhythm.
- Flow screens (cover, detail): progress header → headline → hero or summary → rows → slab button pinned 8pt above the home indicator.
- Hub screens (feed, stats): headline row with ledge controls on the right → one summary card → repeating ledges → tab bar.

## 6. Data, Media & Interactive States

- **Line chart**: 2.5pt Lime-edge stroke with straight segments and round joins; area fill Lime 38% → 2%; no gridlines; year labels in Tertiary below, evenly distributed across the chart width; optional 9pt Leaf end dot with a white halo.
- **Bars**: 12pt capsule on Track, lime fill with a 2pt Lime-edge lip; one hue only, label left, bold value right.
- **Sleeve artwork**: Canvas-drawn squares (moon and water, concentric rings, corner arcs, dot matrix, block shapes), 7% corner radius, 1pt black 8% keyline. Hero art may carry a soft drop shadow and a vinyl disc peeking out to the right — the only blurred shadow in the system. The sleeve-plus-disc group is centred and stays fully inside its card (about 20pt clear on each side); the disc never crosses the card border.

## 7. Do's & Don'ts

**Do**
- Build every container as a ledge: outline plus bottom lip.
- Keep one lime-active tile per screen and let it mark the next step or the key takeaway.
- Write prices in heavy Leaf green and tint one headline word to match.

**Don't**
- Don't use blurred shadows, glass, or gradients on UI surfaces.
- Don't light up more than one tile, or use lime for body text on white.
- Don't use red for losses or introduce a second accent hue.
- Don't use system `List`/`Form` styles or a translucent tab bar.
