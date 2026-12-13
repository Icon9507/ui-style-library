---
version: alpha
name: Olive Turntable
description: "A playful, tactile creator-tool style: a flat olive canvas on top, a warm stone sheet below, and three recurring objects — a plum tile holding cream circular buttons, a dark grooved record with media in its label, and a tilted lime sticker. Chrome is entirely circles and capsules; ink black marks the one selected thing, coral marks paid, lilac marks create."
colors:
  primary: "#1B2021"
  accent: "#E9573B"
  light:
    canvas: "#B3B17B"
    sheet: "#EAE9E4"
    pebble: "#DDDBCF"
    cream: "#E5E3D4"
    plum: "#6D3E5D"
    groove: "#23292C"
    ink: "#1B2021"
    secondary: "#6B6E66"
    tertiary: "#9A9C92"
    coral: "#E9573B"
    lilac: "#B58BD1"
    lime: "#D3F39B"
    lemon: "#F4EB5A"
    sky: "#C3DCF7"
  dark:
    canvas: "#3B3A22"
    sheet: "#1D1E1B"
    pebble: "#2C2D28"
    cream: "#D9D7C6"
    plum: "#7F4A6D"
    groove: "#0F1213"
    ink: "#F1F0E8"
    secondary: "#A4A69B"
    tertiary: "#73756C"
    coral: "#EE6548"
    lilac: "#BC95D6"
    lime: "#D3F39B"
    lemon: "#F4EB5A"
    sky: "#B5D0EE"
typography:
  banner: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -2px }
  screen-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.4px }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.25 }
  caption-overlay: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.2 }
  sticker: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  dot-label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.15 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  sticker: 8px
  badge: 9px
  slot: 13px
  card: 22px
  tile: 30px
  sheet: 32px
  pill: 9999px
  dot: 9999px
spacing:
  margin: 16px
  tile-margin: 12px
  tile-gap: 12px
  dot-gap: 8px
  tile-padding: 9px
  card-gap: 10px
  chip-height: 44px
  section-gap: 20px
  cta-height: 58px
  fab: 58px
---

# Design System: Olive Turntable (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Fennel**, a template-driven reel editor.

## 1. Visual Theme & Atmosphere

Olive Turntable looks like a creator's desk seen from above: a matte olive mat (`#B3B17B`) with a few chunky objects laid on it, and a pale stone sheet (`#EAE9E4`) sliding up from below to hold the browsable content. Nothing has a shadow and nothing has a border. Depth comes only from flat colour sitting on flat colour, and from one object deliberately breaking the grid.

Three objects carry the identity. The **plum tile** (`#6D3E5D`, 30pt radius) is a tray that holds a 2×2 set of **cream dots** — perfectly round buttons with an icon and a tiny label. The **record** is a near-black disc with faint concentric grooves and a circular piece of media where the paper label would be; it stands for anything driven by music or rhythm. The **sticker** is a small lime rectangle rotated 9–13°, overlapping the edge of whatever it annotates; it is the only element allowed to sit off-axis.


**Key Characteristics:**
- Olive canvas `#B3B17B` on top, stone sheet `#EAE9E4` below with a 32pt top radius; no shadows, no hairlines
- Plum tile `#6D3E5D` (30pt radius, 9pt padding) containing cream `#E5E3D4` circular buttons with 8pt gaps
- Grooved record: `#23292C` disc, six 0.8pt white rings at 5–10% opacity, media label at 50–60% of the diameter
- Tilted sticker: lime `#D3F39B` (or lemon `#F4EB5A` for "New!"), 8pt radius, rotated 9–13°, overlapping an edge

## 2. Color Palette & Roles

### Ground
- **Olive** `#B3B17B` — the top canvas on home, stats and detail. Extends under the status bar.
- **Stone** `#EAE9E4` — the content sheet, the tab bar, and the whole canvas on pure browsing screens.
- **Pebble** `#DDDBCF` — resting chips, circular icon buttons and list rows on stone.
- **Cream** `#E5E3D4` — dots inside a plum tile, icon buttons on olive, resting chart bars.

### Objects
- **Plum** `#6D3E5D` — the tray tile; also the fill of small share bars in lists. Never text.
- **Groove** `#23292C` — the record body and the ring around list thumbnails.
- **Ink** `#1B2021` — all primary text, the selected chip, the primary CTA capsule, the peak bar.

### Punctuation (one job each)
- **Coral** `#E9573B` — "Pro" capsules and the single peak marker on a chart.
- **Lilac** `#B58BD1` — the centre tab action and the plus disc inside the CTA.
- **Lime** `#D3F39B` — stickers, count badges, the progress arc on a record.
- **Lemon** `#F4EB5A` — "New!" stickers and one highlighted word in a media caption.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Banner | SF Pro | 44pt | 700 | −0.5 | All-caps feature name on the dark banner, cream at 95% |
| Figure | SF Pro | 54pt | 600 | −2 | Headline metric on olive, monospaced digits |
| Screen title | SF Pro | 30pt | 600 | −0.8 | Browsing screen title |
| Title | SF Pro | 26pt | 600 | −0.6 | Template name, wordmark at 25pt |
| Section | SF Pro | 23pt | 500 | −0.4 | Rail headings; 12pt medium sub-line beneath |
| Chip | SF Pro | 16pt | 500 | 0 | Capsule labels |
| Caption overlay | SF Pro | 15pt | 700 | 0 | Text burned onto media, white or lemon |
| Sticker | SF Pro | 11–14pt | 600 | 0 | Tilted labels |

Principles: medium (500) is the default weight — regular looks thin on olive, bold is kept for media captions and the banner. Sentence case everywhere except the banner word. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Plum tile**: 30pt continuous radius, 9pt padding, 2×2 (or 1×2) cream dots separated by 8pt. A dot holds either a 21pt regular SF Symbol plus an 11pt label, or an 18pt semibold value plus a 10.5pt secondary label.
- **Record**: fills the height of its row. Label content is clipped to a circle; with a progress value, a lime arc (5.5% of diameter, round caps) runs at 84% of the diameter starting at 12 o'clock, and the label becomes a cream disc with the percentage.
- **Sticker**: padding 0.75× font size horizontal, 0.45× vertical; rotated +12° top-right of a record, −9° top-left of a card. It must cross the edge of its host.
- **Filter rail**: 44pt search circle, 12pt gap, then 44pt circles and capsules at 8pt spacing; the rail runs off the right edge only — rails are pinned to the 16pt leading margin and clipped to the screen width, never widening the page. Where a card rail is cut by the tab bar, the caption sits above the cut (shifted up to −4% of card height) and badges are either fully shown or fully hidden.
- **Template card**: 152pt wide 9:16-ish, 22pt radius. Top-right coral "Pro" capsule (22pt), bottom-left 26pt music disc, bottom-right clip-count badge (24pt, 9pt radius); both badges black at 55%.
- **CTA**: 58pt ink capsule, left-aligned white label, 42pt lilac plus disc docked right; a 58pt pebble circle sits beside it.
- **Tab bar**: stone, flush to the bottom, four line-icon items and a 58pt lilac centre disc. Active = ink, inactive = tertiary.

## 5. Layout, Spacing & Rhythm

- Text and rails align to a 16pt margin; tiles, records and the banner use 12pt so the big shapes feel generous.
- Tile row is 178–186pt tall and splits the width evenly: tray left, record right, 12pt gap.
- Inside the sheet: 14pt to the filter rail, 20pt to a heading, 12–14pt from heading to its rail.

## 6. Data, Media & Interactive States

- **Bars**: full-width cream capsules in seven equal columns, height 22pt + 62pt × value. Only the peak bar is ink, carries a 10pt coral dot at its top and shows its value above; other values stay hidden.
- **Completion**: shown on a record, never as a bare ring.
- **Deltas**: a lime sticker beside the figure (`+18.2%`), tilted −8°. No red/green arrows.
- **Media**: always carries a centre-to-bottom black gradient (0 → 28–35%) so white captions and badges stay legible.

## 7. Do's & Don'ts

**Do**
- Keep at least one plum tile, one record and one sticker on every hero screen.
- Let stickers overlap an edge and stay tilted; they are the only off-axis element.
- Keep chrome round — circles and full capsules only.
- Use ink for exactly one selected chip and one primary action per screen.

**Don't**
- Don't add shadows, hairlines or glass blur; the look is flat colour on flat colour.
- Don't use coral for anything but paid markers and the single chart peak.
- Don't put text directly on plum — content sits in cream dots.
- Don't square off buttons or use system `List`/`Form` grouped styles.
