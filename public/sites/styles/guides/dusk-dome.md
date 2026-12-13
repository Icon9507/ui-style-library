---
version: alpha
name: Dusk Dome
description: "A dark-led night-reading style: deep navy canvas with a few pale star specks at the top, raised navy cards with no borders, and a bookish serif over light grotesk numerals. The signature anchor is a single coral half-dome rising from the bottom edge of the card that holds the next time, answered by one warm linen card that reads as dawn. Every other colour is a cool, flat pastel — warmth belongs to the dome alone."
colors:
  primary: "#F2ECE3"
  accent: "#F07A62"
  dark:
    canvas: "#0A1A34"
    speck: "#5D6F90"
    surface: "#192B4B"
    surface-raised: "#22365A"
    inverse: "#ECE3D7"
    hairline: "#24375233"
    divider: "#2A3D5E"
    ink: "#F2ECE3"
    secondary: "#B7BFCE"
    tertiary: "#7C89A3"
    inverse-ink: "#1B2236"
    inverse-secondary: "#5E6474"
    dome-top: "#F07A62"
    dome-mid: "#E7A8A0"
    key: "#9FB4F0"
    key-glyph: "#0A1A34"
    wedge-periwinkle: "#7F9BE0"
    wedge-butter: "#F6D99A"
    wedge-lilac: "#C9B6EA"
    wedge-pale-blue: "#B9D3F2"
  light:
    canvas: "#F2ECE3"
    speck: "#D9D0C2"
    surface: "#FFFFFF"
    surface-raised: "#F8F4EE"
    inverse: "#0A1A34"
    hairline: "#1B223614"
    divider: "#E4DCD0"
    ink: "#1B2236"
    secondary: "#5E6474"
    tertiary: "#8C90A0"
    inverse-ink: "#F2ECE3"
    inverse-secondary: "#B7BFCE"
    key: "#9FB4F0"
    key-glyph: "#0A1A34"
typography:
  display: { fontFamily: New York, fontSize: 30px, fontWeight: 400, lineHeight: 1.12, letterSpacing: -0.4px }
  card-title: { fontFamily: New York, fontSize: 22px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.2px }
  section: { fontFamily: New York, fontSize: 20px, fontWeight: 400, lineHeight: 1.2, letterSpacing: -0.1px }
  figure: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -0.8px }
  figure-center: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -0.5px }
  figure-row: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -0.3px }
  unit: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0.2px }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.25, letterSpacing: -0.1px }
  subtitle: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.1px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  dot: 4px
  row: 16px
  card: 20px
  dome: 9999px
  thumb: 9999px
  key: 9999px
  tab-capsule: 9999px
spacing:
  margin: 30px
  card-padding: 16px
  card-gap: 10px
  row-gap: 8px
  section-gap: 28px
  thumb: 56px
  key: 40px
  tab-height: 54px
---

# Design System: Dusk Dome (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Dusk Dome is the screen you read on deck after dark. Deep navy (`#0A1A34`) runs edge to edge; only the top ~120pt carries tiny pale specks (`#5D6F90`, 1–1.5pt, 20–30% opacity). Cards are raised navy (`#192B4B`), r20, no border, no shadow — separated by value alone.

The anchor is **the dome**: a coral half circle rising from the bottom edge of the card holding the next time, gradient coral `#F07A62` → rose `#E7A8A0` → card colour — the only warm thing on screen. Its answer is **the linen card** (`#ECE3D7`): in a two-up pair the later time flips to linen, so the two read as dusk and dawn.

Serif Regular titles; Light grotesk times with small units. Data is flat pastel geometry.

**Key Characteristics:**
- Navy canvas `#0A1A34`; specks `#5D6F90` in the top band only
- Raised navy cards `#192B4B`, r20 (rows r16), no border, no shadow
- Exactly one coral dome per screen, anchored to a card's bottom edge
- One linen inverse card `#ECE3D7` per pair, for the second (dawn) time
- Serif Regular for titles; SF Pro Light 44 figures + Regular 15 units
- Semicircle of flat pastel wedges with one total centred (Light 34)
- One round periwinkle key `#9FB4F0` with a navy glyph per screen

## 2. Color Palette & Roles

**Primary mode: dark**; light is derived.

### Ink
- **Ink** `#F2ECE3`: titles, figures, tab glyphs. 15.4:1 on canvas, 12.6:1 on surface.
- **Secondary** `#B7BFCE`: subtitles, units, details. 9.4:1 / 7.6:1.
- **Tertiary** `#7C89A3`: eyebrows, chevrons, small print. 4.9:1 — metadata only.
- **On linen**: ink `#1B2236` (13.1:1), secondary `#5E6474` (5.0:1).

### Surfaces
- **Canvas** `#0A1A34` — page and sticky bars.
- **Surface** `#192B4B` — cards, rows, tab capsule, nav circles.
- **Surface-raised** `#22365A` — selected tab pill, pressed rows.
- **Inverse** `#ECE3D7` — the one dawn card.
- **Divider** `#2A3D5E` (0.5pt) — in-card separators; hairline `#24375233` for sticky-bar top edge.

### Accent discipline
- **Dome gradient** `#F07A62` → `#E7A8A0` → surface: the only warm colour.
- **Key** `#9FB4F0`: round action button, `● Booked` dot, moon thumbnail; glyph navy.
- **Wedges** periwinkle `#7F9BE0`, butter `#F6D99A`, lilac `#C9B6EA`, pale blue `#B9D3F2` — data only, both modes.
- Light: canvas `#F2ECE3`, cards `#FFFFFF`, inverse `#0A1A34`, ink `#1B2236`, shadow `0 2 12 #1B223614`.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 30pt | 400 | −0.4 | Screen title, 1–2 lines |
| Card title | New York | 22pt | 400 | −0.2 | Card heads |
| Section | New York | 20pt | 400 | −0.1 | Group head |
| Figure | SF Pro | 44pt | 300 | −0.8 | Card times |
| Figure center | SF Pro | 34pt | 300 | −0.5 | Arc total |
| Figure row | SF Pro | 22pt | 300 | −0.3 | Row values |
| Unit | SF Pro | 15pt (12pt in rows) | 400 | +0.2 | `PM`, `h`, `nm` |
| Row title | SF Pro | 16pt | 400 | −0.1 | Row line 1 |
| Subtitle | SF Pro | 15pt | 400 | 0 | Under title |
| Meta | SF Pro | 12pt | 400 | 0 | Details |
| Eyebrow | SF Pro | 11.5pt | 500 | +1.1 | ALL-CAPS dates |
| Tab | SF Pro | 10.5pt | 500 | 0 | Tab labels |

Principles: serif names, Light grotesk counts. Serif is always Regular. Figures `.monospacedDigit()`; units share the baseline, 4pt gap. Chinese: PingFang SC Light for figures, Regular for titles, never Semibold; CJK eyebrows +0.4 tracking.

## 4. Component & Surface Craft

- **Time card (dome card)**: surface, r20, 16pt padding, height 120pt (hero) or 248pt (two-up). Title, figure 10pt below, meta 6pt below. Dome: half circle ~144pt wide (hero ~112pt, 18pt from trailing edge), flat edge flush with card bottom. Stops 0% `#F07A62`, 55% `#E7A8A0`, 100% surface.
- **Dawn card**: same geometry in `#ECE3D7`, linen ink; optional footer under a 0.5pt `#1B223626` rule (duration + meta). No dome.
- **Stat card**: two-up, r20, title / 44pt figure + unit / meta.
- **List row**: surface, r16, 64pt (72pt with thumb), 14pt h-padding; title + meta, 3pt gap. Trailing: 13pt tertiary chevron, 40pt key circle, or figure-row + meta.
- **Moon thumb**: 56pt circle, periwinkle moon over wavy bands.
- **Grouped list**: r20, 50pt rows, inset dividers, 88pt time column.
- **Nav buttons**: no nav bar; 40pt surface circles, 0.5pt `#9FB4F0`@40% ring, 18pt glyph.
- **Tab capsule**: floating, centred, ~246×54pt, surface, 0.5pt `#3A4F7A` stroke, 3 items; selected = `#22365A` 84×46pt inner capsule; others 75% ink.
- **Sticky bar (detail)**: canvas, top hairline, row title + meta left, 48pt key circle right; replaces tabs.

## 5. Layout, Spacing & Rhythm

- Margin 30pt (tab screens), 16pt (detail); card padding 16pt.
- Eyebrow 24pt below status bar → title 8pt → subtitle 6pt → first card 22pt.
- Card gap 10pt; row gap 8pt; section gap 28pt.
- Two-up grid: equal columns, matched heights.
- Bottom inset ≥ 104pt; capsule sits 30pt above screen bottom.
- 4pt grid. At most one hero card + one grid row + one list per screen; leave air above the tab bar.

## 6. Data, Media & Interactive States

- **Wedge arc**: 180°, outer r ~134pt, inner r ~66pt, 3pt gaps, flat ends. Order from left: periwinkle, butter, lilac, pale blue. Centre: Light 34 total + unit + meta.
- **Legend rows**: 8pt wedge dot, title + meta, trailing value; 52pt rows.
- **Status tag**: 6pt key dot + meta text in `#9FB4F0`; no capsules, no green/red.
- **Empty state**: one surface card, serif title + meta, no dome.
- **Selected**: `#22365A` fill only — never a colour tint or glow.
- **Pressed**: scale 0.98 + `#22365A`, 120ms; key darkens 8%.
- **Motion**: dome rises 8pt + fades in, 400ms.

## 7. Do's & Don'ts

**Do**
- Put the one dome on the card holding the next time.
- Pair dusk and dawn: navy card for the first time, linen card for the second.
- Serif Regular titles; Light figures with Regular units.
- Use the four pastels only for data (wedges, legend dots, thumbnails).
- Separate surfaces by value — no card borders, no shadows on navy.

**Don't**
- Never use neon haze, glows or blurred light blooms.
- Never flood screens with purple.
- Never set the serif bold (or Semibold) — in Latin or Chinese.
- Never show more than one dome per screen.
- Never use warm colour anywhere except the dome.
- Don't put specks below the top band.
- Don't use system grouped `List`/`Form` styles or large-title nav bars.
