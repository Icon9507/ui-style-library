---
version: alpha
name: Caramel Drawer
description: "A warm, cosy theme-shop style for iOS: a cream canvas, white rounded cards with a peach-tinted glow, tiny hand-cut wallpaper thumbnails, and a solid caramel drawer that slides up from the bottom carrying white type and one white capsule CTA. Rounded geometric type throughout, cocoa-brown slab buttons, black heart-count pills clipped to the corner of every thumbnail."
colors:
  primary: "#8A6450"
  accent: "#C9844F"
  light:
    canvas: "#FFF8EF"
    surface: "#FFFFFF"
    drawer: "#C9844F"
    drawer-deep: "#B67040"
    cocoa: "#8A6450"
    cocoa-deep: "#6F4E3D"
    well: "#EEEEF6"
    sand: "#F3E7D8"
    hairline: "#EADFD2"
    ink: "#171311"
    text: "#3A322D"
    secondary: "#8B7F77"
    tertiary: "#BDB2A9"
    art-peach: "#F4B48E"
    art-blush: "#F3CFC2"
    art-clay: "#D9785F"
    art-sage: "#B9C7B4"
    art-honey: "#EDA94A"
    card-glow: "#E8B79A"
  dark:
    canvas: "#1C1613"
    surface: "#2A211C"
    drawer: "#B67040"
    drawer-deep: "#99592F"
    cocoa: "#A9806A"
    cocoa-deep: "#E7CDBD"
    well: "#2C2B36"
    sand: "#3A2E26"
    hairline: "#40332B"
    ink: "#FBF3EA"
    text: "#E6D9CE"
    secondary: "#A8998E"
    tertiary: "#6F635B"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 35px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 58px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  card-heading: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2 }
  card-name: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  collection: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 500, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  thumb: 16px
  card: 22px
  stat-card: 24px
  drawer: 30px
  search: 14px
  button: 18px
  preview: 28px
  pill: 9999px
spacing:
  margin: 22px
  card-padding: 18px
  thumb-inset: 6px
  grid-gap: 16px
  row-gap: 18px
  section-gap: 22px
  button-height: 54px
  cta-height: 66px
  search-height: 50px
---

# Design System: Caramel Drawer (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the canonical rendering.

## 1. Visual Theme & Atmosphere

Caramel Drawer feels like a stationery shop in late-afternoon light: oat paper, baked clay, a wooden desk. The canvas is a warm cream (`#FFF8EF`) and almost everything on it is a **white rounded card that glows peach** rather than casting a grey shadow. Content is the decoration: each card frames a small flat-cut wallpaper — terrazzo chips, overlapping blobs, clay dunes, an inked olive branch — so the palette of the UI is borrowed from the art it sells.

The signature move is **the drawer**: a solid caramel slab (`#C9844F`) with 30pt top corners that rises over a photographic-feeling scene and carries white bold type, a thin white rule, and one tall white capsule button. The same caramel returns as the hero slab on the stats screen and as the single eyebrow colour above titles. Actions elsewhere are quieter: a matte cocoa-brown slab (`#8A6450`) with white label.

**Key Characteristics:**
- Cream canvas `#FFF8EF`; white cards with peach glow shadow `#E8B79A 30–38% / r14 / y5`, no borders
- Caramel drawer `#C9844F`, 30pt top radius, white type, 1pt white-32% rule, white 66pt capsule CTA with two-line label and trailing arrow
- Thumbnails inset 6pt inside their card, 16pt radius, drawn as flat cut-paper art
- Black `#171311` heart-count pill, 22pt tall, nudged 3pt outside the thumbnail corner
- Line-drawn gem glyph in caramel marks premium items; free items get a sand capsule tag
- Cocoa `#8A6450` slab buttons, 54pt tall, 18pt radius — never capsule except the drawer CTA

## 2. Color Palette & Roles

### Brand warmth
- **Caramel** `#C9844F`: drawer fill, stats hero slab, eyebrow text, today's bar, Pro capsule, gem stroke.
- **Caramel deep** `#B67040`: tonal circles inside caramel slabs only.
- **Cocoa** `#8A6450`: primary buttons, selected chip, active page dot, secondary links.
- **Cocoa deep** `#6F4E3D`: selected tab, figures on white, text set over artwork.

### Surfaces
- **Canvas** `#FFF8EF` — every non-cover background.
- **Surface** `#FFFFFF` — cards, tab bar sheet, circular nav buttons, drawer CTA.
- **Sand** `#F3E7D8` — unselected chips, period tags, the square favourite button.
- **Well** `#EEEEF6` — search field only.
- **Hairline** `#EADFD2` — 1pt separators inside cards, inset to the text edge.

### Text
- **Ink** `#171311` titles and names; **Text** `#3A322D` row labels; **Secondary** `#8B7F77` descriptions; **Tertiary** `#BDB2A9` inactive tabs and idle values.
- On caramel: white 100% for titles, white 60–72% for supporting copy.

### Artwork palette (content only)
Peach `#F4B48E`, Blush `#F3CFC2`, Clay `#D9785F`, Sage `#B9C7B4`, Honey `#EDA94A`. These colour thumbnails, icon tiles, palette swatches and the mood-mix segments. They never fill a button or a text label.

Contrast: Ink on Canvas 17.4:1; white on Cocoa 5.3:1; white on Caramel 3.1:1, so text there stays bold and ≥ 14pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 35pt | 700 | −0.6 | Drawer headline, centred, 2 lines |
| Title | SF Pro Rounded | 31pt | 700 | −0.5 | Screen titles, theme name on detail (30pt) |
| Figure | SF Pro Rounded | 58pt | 700 | −1.5 | Hero stat on caramel slab; 26pt in mini tiles |
| Card heading | SF Pro Rounded | 16.5pt | 700 | 0 | Section heads inside stat cards |
| Card name | SF Pro Rounded | 15.5pt | 700 | 0 | Theme names in the grid and rows |
| Button | SF Pro Rounded | 17pt | 600–700 | 0 | Slab and capsule labels |
| Pill | SF Pro Rounded | 10.5pt | 700 | 0 | Heart counts, Free tag |

Principles: one rounded family; sentence case, no all-caps; small grey collection line above a bold ink name; all counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Theme card**: white, 22pt continuous radius, peach glow. Thumbnail 148pt tall, inset 6pt, 16pt radius. Heart pill top-right, offset (+3, −3) so it bites the card edge. Footer: 12pt side padding, collection + name left, gem or Free tag right, 13pt bottom padding.
- **Drawer**: caramel, 30pt top corners, 22pt side padding. Order: headline (30pt top) → supporting line → 1pt rule → feature row (striped arc emblem + bold title + muted copy) → page dots → CTA.
- **Drawer CTA**: white capsule, 66pt, bold ink title over grey price line, arrow pinned 24pt from trailing edge, shadow `cocoa-deep 25% / r14 / y8`.
- **Cocoa button**: 54pt, 18pt radius, optional leading SF Symbol. Paired with a 54pt sand square for the secondary action.
- **Stat card**: white, 24pt radius, 18pt padding, peach glow. Hero variant is a caramel slab with two overlapping tonal circles clipped at the right edge. Mini tiles in a row always reserve two caption lines so all three share one height.
- **Preview tile**: 150×300, 28pt radius, 4pt white frame, caramel glow; centre tile full size, neighbours scaled 0.9 at 85% opacity. The three-tile row is wider than the screen: it is centred and bleeds off both edges without ever widening the page, so header, title and palette keep the 22pt margin.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; grid is two columns with a 16pt gutter and 18pt row gap.
- Eyebrow → title stack sits 10pt below the safe area; search 16pt below; chips 14pt; grid 20pt.
- Cover: scene occupies the top 520pt; the drawer overlaps it so its rounded corners cut into the picture.
- Scroll content reserves ≥ 120pt at the bottom for the tab sheet or sticky action bar, which fades in over a canvas gradient rather than a hard edge. The sticky action bar's gradient is fully opaque by the top of its buttons (first ~11%), so no heading peeks through the gap between them.

## 6. Data, Media & Interactive States

- **Week bars**: 24pt wide, 9pt radius, sand-peach `#EBD5C2`; today is caramel with a caramel value label and bold ink weekday. Values are labelled directly above each bar — no axis, no gridlines.
- **Mood mix**: one 16pt stacked bar split by 3pt gaps, 7pt segment radius, artwork colours; a two-column legend beneath with dot, label and bold percentage.
- **Delta**: white capsule on caramel with an up-right arrow and cocoa-deep text; never red or green.
- **Artwork**: always drawn locally with flat shapes — no photos, no gradients except the dunes sky and the neon set.
- **Locked**: premium is signalled only by the gem line glyph — no padlocks, no blur.

## 7. Do's & Don'ts

**Do**
- Let the thumbnail art supply the colour; keep chrome to cream, white, caramel and cocoa.
- Tint shadows peach so cards look lit from within.
- Put the heart pill on every thumbnail, always top-right, always black.
- Reserve the white capsule CTA for the caramel drawer; everywhere else use the cocoa slab.

**Don't**
- Don't use neutral grey shadows, borders or dividers — warmth everywhere.
- Don't place small regular-weight text on caramel; go bold or move it into the white capsule.
- Don't use artwork colours for buttons, links or status.
- Don't use system `List`, grouped forms or a translucent tab bar; the tab sheet is opaque white with rounded top corners.
