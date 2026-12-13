---
version: alpha
name: Seafoam Drawer
description: "A breezy private-browser style: a seafoam mist gradient that fades to white, a white drawer sheet that rises over it, hairline-bordered rounded tiles, navy ink, and one confident teal capsule per screen. A tiny magenta chip is the only hot colour, and illustrations are outlined stickers on pale aqua."
colors:
  primary: "#1E9FAE"
  accent: "#DF3A9C"
  light:
    canvas: "#FFFFFF"
    mist-top: "#BDEBEE"
    mist-mid: "#E6F8F6"
    mist-deep: "#8FD3D6"
    surface: "#FFFFFF"
    band: "#F2F4F7"
    well: "#EEF1F5"
    hairline: "#E3E7EC"
    ink: "#222B3A"
    text: "#374151"
    secondary: "#6B7482"
    tertiary: "#A1A8B3"
    teal: "#1E9FAE"
    teal-deep: "#12808E"
    teal-tint: "#E3F5F6"
    teal-soft: "#C5E8EC"
    sky: "#3DB8FF"
    magenta: "#DF3A9C"
    amber: "#F5A524"
    backdrop: "#7DBFC4"
  dark:
    canvas: "#0F1719"
    mist-top: "#12383D"
    mist-mid: "#102629"
    mist-deep: "#0C2C30"
    surface: "#18222A"
    band: "#0B1113"
    well: "#222E37"
    hairline: "#2B3842"
    ink: "#F1F5F8"
    text: "#D5DCE3"
    secondary: "#97A2AE"
    tertiary: "#66727E"
    teal: "#2FB8C7"
    teal-deep: "#63D2DE"
    teal-tint: "#143A40"
    teal-soft: "#1D4E55"
    sky: "#4DBEFF"
    magenta: "#EC56AE"
    amber: "#F7B648"
    backdrop: "#000000"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 50px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2.2px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  stat: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.0 }
  nav: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tile-label: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  dial-tile: 15px
  glyph-well: 11px
  card: 18px
  hero-card: 22px
  drawer: 24px
  ask-chip: 8px
  pill: 9999px
  circle-button: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  hero-padding: 18px
  card-gap: 12px
  band-height: 8px
  row-height: 60px
  pill-height: 50px
  circle-button: 48px
  dial-tile: 56px
---

# Design System: Seafoam Drawer (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Seafoam Drawer feels like opening a window near the water. The start page is almost empty: a **seafoam mist** that starts aqua (`#BDEBEE`) in the top-left corner, thins to a pale mint (`#E6F8F6`) and is plain white by mid-screen, with a soft white bloom in the top-right. On it float a heavy rounded navy wordmark and a tidy grid of rounded-square shortcuts. Nothing else competes.

The signature move is **the drawer**: every secondary surface is a white sheet with 24pt top corners that slides up over the mist, which deepens (`#8FD3D6`) and dims behind it. Inside the drawer, content is grouped by **8pt grey bands** (`#F2F4F7`) rather than by headers, and everything sits in white tiles with a 1pt hairline (`#E3E7EC`) and a shadow so faint it only reads as lift.

Colour discipline is strict. Navy ink (`#222B3A`) writes; teal (`#1E9FAE`) acts — one full-width capsule per screen, plus small glyphs and "on" states; a single **magenta chip** (`#DF3A9C`) marks the one playful thing on a screen. Illustrations are **outlined stickers**: a pale aqua tile, a 2pt navy stroke, flat sky-blue fill.

**Key Characteristics:**
- Mist gradient `#BDEBEE → #E6F8F6 → #FFFFFF`, top-leading to bottom; never a flat tint
- White drawer sheet, 24pt top radius, 38×5 grabber in `#C9CED6`
- Tiles: white, 18pt continuous radius, 1pt `#E3E7EC` hairline, shadow `#1B3A4B 5% / r10 / y4`
- One teal capsule CTA per screen, 50pt tall, white 17pt semibold label

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#222B3A`: wordmark, titles, row titles, toolbar glyphs, illustration strokes.
- **Secondary** `#6B7482`: captions, key labels, units.
- **Tertiary** `#A1A8B3`: placeholders, timestamps, chevrons, disabled glyphs.
- **Teal** `#1E9FAE`: the capsule CTA, active glyphs, today's bar, selected segment, chart line.
- **Teal Deep** `#12808E`: teal used as text (names, links, "on" values) for contrast on white.

### Surfaces
- **Mist** — gradient only, behind the start page and peeking above drawers.
- **Surface** `#FFFFFF` — drawer, tiles, outlined pills, bottom toolbar.
- **Band** `#F2F4F7` — 8pt group separators and the report page floor; on the report page the mist header fades into it with no hard seam.
- **Well** `#EEF1F5` — search pill, plan tag, "off" glyph wells, the add tile.
- **Teal Tint** `#E3F5F6` — "on" glyph wells, count badges, status capsules, sticker tiles.
- **Backdrop** `#7DBFC4` — dimmed mist behind a modal sheet at the status-bar edge; keeps the dark status bar legible.

### Accent discipline
- **Magenta** `#DF3A9C`: one element per screen — the Ask chip, the gift glyph, the live chart point, or one ring slice.

Contrast: Ink on white 14.3:1; Secondary on white 4.8:1; white on Teal 3.1:1 (large semibold labels only — use Teal Deep for small teal text).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 50pt | 800 | −2.2 | Start page brand, once |
| Figure | SF Pro Rounded | 46pt | 700 | −1.2 | Hero stat in a report |
| Title | SF Pro | 24pt | 700 | −0.4 | Sheet headline under an illustration |
| Stat | SF Pro Rounded | 22–26pt | 700 | 0 | Tile numerals; unit in SF Pro 12–13 secondary |
| Nav | SF Pro | 17pt | 600 | 0 | Centred sheet / page title |
| Pill | SF Pro | 17pt | 600 | 0 | Capsule labels |
| Row Title | SF Pro | 15.5pt | 500 | 0 | List rows, tile titles |
| Meta | SF Pro | 13pt | 400 | 0 | Row notes, captions |
| Tag | SF Pro Rounded | 12.5pt | 700 | 0 | Count badges, Ask chip |

Principles: rounded design is reserved for the wordmark and for numbers; words stay in plain SF Pro. Sentence case everywhere, no all-caps. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Circle button**: 48pt, white at 72% over mist (35% when a drawer is open), 18pt semibold glyph.
- **Dial tile**: 56pt square, 15pt radius, solid content colour or white with hairline, 24pt glyph, shadow `7% / r6 / y3`; label 8pt below. The add tile is a Well square with a plus.
- **Search pill**: 46pt capsule in Well; teal shield, 1pt divider, placeholder in Tertiary, magenta Ask chip (28pt tall, 8pt radius) pinned right.
- **Toggle tile**: 64pt tall; 40pt glyph well (Teal Tint when on, Well when off), title, state line in Teal Deep semibold or Secondary.
- **Capsule CTA**: full width, 50pt, Teal fill. Secondary pills are white with hairline and Ink label, paired at equal widths.
- **Activity row**: 60pt; 40pt tinted glyph well, title + one-line note, right column with a Teal Tint count badge over a timestamp; hairline starts at the text edge (72pt).
- **Sticker illustration**: 148pt square, 16pt radius, Teal Tint fill, 2pt Ink outline, flat Sky shapes, one magenta dot.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; tile gap 12pt; tile padding 14pt (18pt for hero cards).
- Drawer starts ~84pt below the safe area so the mist and both circle buttons stay visible.
- Drawer order: grabber → profile row → tile pair → capsule CTA → band → quick actions → band → list.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 7pt radius, Teal Soft `#C5E8EC`; the current day is solid Teal with its value and weekday in bold. Values sit above bars in 10.5pt.
- **Ring**: 13pt stroke, round caps, 2% gaps between slices; order Teal → Sky → Magenta → Ink; rounded percentage centred.
- **Sparkline**: 2.2pt Teal curve, Teal 22% → 0% fill, two dashed hairline guides, a magenta 10pt point with a white halo on the latest value, inset 8pt from the right edge so it never clips.
- **On / off**: "on" = Teal Tint well + teal glyph + Teal Deep state text; "off" = Well + Tertiary glyph + Secondary text.

## 7. Do's & Don'ts

**Do**
- Let the mist fade to pure white by mid-screen; keep the lower half clean.
- Give each screen exactly one teal capsule and at most one magenta element.
- Outline illustrations in 2pt navy on a pale aqua tile.

**Don't**
- Don't tint tiles or cards; they are always white with a hairline.
- Don't use teal for small body text on white — switch to Teal Deep.
- Don't add heavy shadows, glass blur panels, or gradients inside cards.
