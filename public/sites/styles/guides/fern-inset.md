---
version: alpha
name: Fern Inset
description: "An outdoors-finder iOS style: pure white canvas, near-black ink, big 16pt-radius photo cards pinned with a tiny white-bordered site-plan squircle in the bottom-right corner, and one soft lime used only for the primary pill and the drawn route. Everything secondary is a pale grey pill; data is a thin black line profile with min/max labels on the right."
colors:
  primary: "#8EE86A"
  on-primary: "#10200A"
  route-edge: "#1E3A17"
  status-open: "#3FAE49"
  status-wait: "#E3A53B"
  light:
    canvas: "#FFFFFF"
    field: "#F1F2EF"
    pill: "#EEEEEE"
    hairline: "#E6E6E6"
    ink: "#141414"
    text: "#2B2B2B"
    secondary: "#6E6E6E"
    tertiary: "#9C9C9C"
    map-base: "#F2F1EE"
    map-block: "#E8E7E3"
    map-park: "#D7EBCB"
    map-water: "#BFDCEB"
  dark:
    canvas: "#0F110F"
    field: "#1E201D"
    pill: "#262826"
    hairline: "#2C2E2B"
    ink: "#F4F5F2"
    text: "#DADCD7"
    secondary: "#9A9D97"
    tertiary: "#6B6E68"
    map-base: "#1B1D1A"
    map-block: "#242622"
    map-park: "#22341D"
    map-water: "#1E3442"
typography:
  page-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  detail-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.5px }
  sheet-title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.15 }
  section-head: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.25 }
  search: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.2 }
  stat-value: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.55 }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  chart-label: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.2 }
  tab-label: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.1 }
rounded:
  plot-thumb: 11px
  chip: 12px
  inset-squircle: 24%
  photo-card: 16px
  sheet: 24px
  detail-sheet: 28px
  full: 9999px
spacing:
  gutter: 16px
  detail-gutter: 20px
  card-gap: 26px
  card-photo-height: 232px
  inset-squircle: 64px
  disc: 40px
  map-disc: 48px
  pill-height: 52px
  search-height: 54px
  chip-height: 44px
  tab-bar-height: 56px
---

# Design System: Fern Inset (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: 402pt-wide iPhone 17 Pro. The style describes *treatment*; the example product (Plotwise, a community-garden plot finder) is only a carrier.

## 1. Visual Theme & Atmosphere

Fern Inset is a calm outdoors finder. The page is **pure white** (`#FFFFFF`) and the ink is **near-black** (`#141414`), so the photographs carry all the colour. Chrome is almost invisible: a fat grey search capsule, a row of grey chip pills, a hairline above the tab bar. Nothing is boxed except pictures.

The main unit is a **big photo card**: full width minus 16pt gutters, 232pt tall, 16pt continuous corners. Two white round discs (bookmark, heart) float top-right, a pager strip sits bottom-centre, and — the signature move — a **64pt white-bordered squircle** in the bottom-right corner shows that place's tiny site plan: a pale map ground, a soft green parcel, and the route drawn as a lime line with a dark outline ending in a black dot. Every photo gets a map stamp. Under the card, plain type: bold 18pt title, grey location, then a compact meta row (`★ 4.6 (82) · ● Beds open · 0.4 mi · 6 free`).

**One accent: soft lime** (`#8EE86A`) with dark green-black text. It appears in exactly two roles: the **primary pill CTA** (Map, Reserve, Reserve bed) and the **drawn route / current-value highlight** (route line on maps, the current week band in a chart). Secondary actions are pale grey pills (`#EEEEEE`) with ink text. No coloured headers, no gradients in chrome, no purple, nothing glowing.

Map screens use a muted cartographic base (warm grey ground, white roads, soft-green parks with dashed periwinkle boundaries, pale-blue water) with the selected route in thick lime over a dark outline. Map controls are frosted/white round discs with soft shadow. A rounded white bottom sheet holds the place summary, list and buttons.

Data reads like a trail profile: a **single 2pt black line** with no fill, min/max labels stacked on the right, a 1.5pt grey baseline and three axis labels below. The current point is a white-filled ring on a translucent lime band.

**Key Characteristics:**
- White canvas, near-black ink, colour lives in photos
- Photo cards 16pt radius, 16pt gutters, white discs top-right, inset site-plan squircle bottom-right
- Lime only for the primary pill + route/current highlight; grey pills for everything else
- Fat grey capsule search (54pt), grey 12pt-radius chip pills with small chevrons
- Meta row with star, coloured status dot, middots
- Four-up stat rows split by 1pt hairline verticals (value 17pt semibold over 14pt grey caption)
- Thin black line-profile charts with right-hand min/max labels
- Detail hero bleeds under the status bar; white sheet overlaps it with 28pt top corners

## 2. Color Palette & Roles

### Accent
- **Lime** (`#8EE86A`): primary pill fill; route core stroke; chart current band at 45%; active filter count badge. Text/glyph on lime is **Lime Ink** `#10200A`. Same values in dark mode.
- **Route Edge** (`#1E3A17`): dark outline under every lime route (route drawn twice: 9pt edge, 5.5pt lime core).

### Status (dots only, 9–10pt circles)
- **Open** `#3FAE49` · **Waitlist** `#E3A53B`. Never used as fills of buttons or text.

### Surfaces
| Role | Light | Dark |
|------|-------|------|
| Canvas | `#FFFFFF` | `#0F110F` |
| Field (search, chips) | `#F1F2EF` | `#1E201D` |
| Pill (secondary buttons, close disc) | `#EEEEEE` | `#262826` |
| Hairline | `#E6E6E6` | `#2C2E2B` |
| Disc (photo/map controls) | `#FFFFFF` + shadow 12% r6 y2 | `#262826` |

### Text
| Role | Light | Dark | Use |
|------|-------|------|-----|
| Ink | `#141414` | `#F4F5F2` | titles, values, chip labels, buttons |
| Text | `#2B2B2B` | `#DADCD7` | meta row, prose, row labels |
| Secondary | `#6E6E6E` | `#9A9D97` | location line, captions, chart labels |
| Tertiary | `#9C9C9C` | `#6B6E68` | inactive tab, middots, ranks |

### Cartography
Map base `#F2F1EE`, blocks `#E8E7E3`, roads white, park `#D7EBCB`, boundary dashed `#8E95B8` 1.6pt [5,4], water `#BFDCEB` with italic blue label `#5D8FAA`, contour lines `#CFCBC2` 0.8pt, street labels 11pt semibold tracked +1.5 in Secondary.

## 3. Typography Rules

One family: **SF Pro** (system default design). Tabular digits (`.monospacedDigit()`) on meta rows, stat values and chart labels.

| Role | Size | Weight | Colour | Notes |
|------|------|--------|--------|-------|
| Page Title | 32 | 800 | Ink | −0.6 tracking; tab-root pages ("Your season") |
| Detail Title | 30 | 800 | Ink | −0.5 tracking; first thing on the detail sheet |
| Sheet Title | 24 | 700 | Ink | followed by a 17pt bold `›` |
| Section Head | 20 | 700 | Ink | with optional trailing 14pt Secondary note |
| Card Title | 18 | 700 | Ink | under each photo card |
| Search Placeholder | 18 | 400 | Secondary | inside the capsule |
| Stat Value | 17 | 600 | Ink | over a 14pt Secondary caption |
| Button | 17 | 600 | Lime Ink / Ink | in pills |
| Body | 17 | 400 | Text | line spacing +7; "Show more" 600 Ink underlined |
| Chip | 16 | 500 | Ink | with 11pt semibold chevron |
| Row Title | 16 | 600 | Ink | list rows |
| Meta | 15 | 400 | Text | star 12pt, status dot 9pt |
| Caption | 14 | 400 | Secondary | row sublines, stat captions |
| Chart Label | 13 | 400 | Secondary | min/max, axis |
| Tab Label | 11.5 | 500 / 600 active | Tertiary / Ink | |

Principles: sentence case; weight 800 only for page/detail titles; links are **underlined ink**, never coloured; no ALL-CAPS except map street labels.

## 4. Component Stylings

### Buttons
- **Lime Pill (primary)**: capsule, 52pt tall, fill `#8EE86A`, label 17/600 `#10200A`, optional 17pt semibold leading glyph. One per screen. Floating variant ("Map"): 50pt tall, 26pt side padding, shadow black 16% r10 y4, centred 14pt above the tab bar.
- **Grey Pill (secondary)**: same geometry, fill `#EEEEEE`, Ink label. Paired to the right of the lime pill; in a 3-up bar the lime pill takes the remaining width.
- **Disc**: 40pt (cards), 42pt (detail hero), 48pt (map) white circle, 17pt medium glyph in Ink, shadow black 12% r6 y2. Close disc on a sheet is 36pt `#EEEEEE` without shadow.
- **Filter Pill (map)**: white capsule 44pt with glyph + "Filter" + 20pt lime count badge.

### Search & Chips
- **Search Capsule**: 54pt, full width minus 16pt, fill `#F1F2EF`, 19pt magnifier in Ink, 18pt Secondary placeholder.
- **Chip**: 44pt tall, 12pt continuous radius, fill `#F1F2EF`, 16/500 Ink label + chevron.down 11pt; first chip has a filter glyph and no chevron. Horizontal scroll, 8pt gap, bleeds off the trailing edge.
- **Segment chip** (stats): 36pt capsule; selected = Ink fill with white text, others Field fill.

### Photo Card
- Photo 232pt tall, 16pt continuous radius, 16pt side gutters.
- Top-right: bookmark + heart discs, 10pt apart, 14pt inset.
- Bottom-right: **Inset Squircle** 64pt, corner radius 24% (continuous), 2.5pt white border, shadow black 18% r5 y2, 14pt inset.
- Pager: bottom-centre 16pt up; active dot stretches to an 18×6 capsule, others 6pt white at 55%.
- Text block: title 12pt below photo, location 3pt below, meta row 5pt below; 26pt to the next card.

### Inset Squircle (signature)
Pale map ground `#F1F0EC`, white road, soft green parcel `#CFE8C2` with darker bed blocks `#B4D69F`, route drawn twice (4.2pt `#1E3A17` + 2.4pt lime, round caps) ending in a 5pt black dot. Used at 64pt on cards, 72pt on detail hero, 52pt in compact lists.

### Meta Row
`★ 4.6 (82) · ● Beds open · 0.4 mi · 6 free` — 15pt Text, star filled Ink 12pt, status dot 9pt, middots in Tertiary, 5pt spacing, single line.

### Bottom Sheet (map)
White, 24pt top corners, soft upward shadow (10% r12). 38×5 grabber `#D4D4D4`. Title row (24/700 + `›`, close disc right), icon-label meta line (13pt Secondary glyph + 15pt Text), section line, then a list: 44pt plot thumbnail (11pt radius, hairline border), title 16/600, subline 14 Secondary, trailing sun capsule (grey; lime when selected). Hairline separators inset to the text edge. Sticky lime + grey pill bar beneath.

### Stat Row
Four equal columns; 1pt × 46pt hairline verticals between; columns after the first are 14pt inset. Value 17/600 Ink, caption 14 Secondary, both leading-aligned.

### Line Profile Chart
2pt Ink line, smoothed, no fill, no grid. Right column (46pt) holds max at top and min at bottom (13pt Secondary). 1.5pt hairline baseline, three axis labels (start, middle, end). Current point: 8pt-wide lime band at 45% full height, white dot with 2.5pt ink ring.

### Ranked List
Rank number 15/600 Tertiary, 48pt photo squircle (12pt radius), title + subline, trailing value 16/600 Ink tabular.

### Navigation
- **Tab bar**: white, 0.5pt hairline top; five items, 22pt glyphs; active = filled glyph + semibold label in Ink, inactive = outline glyph in Tertiary. No tint colour.
- **Map mode** hides the tab bar; a chevron-down disc top-left returns.
- **Detail** is a full-screen push; the hero bleeds under the status bar with close (left) and share/heart/more (right) discs at 42pt.

## 5. Layout Principles

- Gutters: 16pt on lists, explore, map sheet, stats; 20pt on the detail sheet.
- Vertical rhythm (explore): search 8 → chips 12 → count/sort row 20 → cards (26 apart).
- Vertical rhythm (detail): title 28 from sheet top → meta 8 → stats 26 → prose 26 → section 30.
- Detail hero 420pt; sheet overlaps it by 28pt with 28pt top corners.
- Map takes ~62% of height; sheet ~44% overlapping; sticky button bar below.
- Radius scale: 11 (plot thumb) · 12 (chips, crop squircles) · 16 (photo cards) · 24 (map sheet) · 28 (detail sheet) · 24% (inset squircle) · capsule (search, pills).

## 6. Depth & Elevation

Flat page. Shadows only on things floating over imagery or maps: discs (12% r6 y2), inset squircle (18% r5 y2), floating Map pill (16% r10 y4), map sheet (10% r12 y−2). No shadows on cards, chips or list rows.

## 7. Do's and Don'ts

### Do
- Let photos carry colour; keep chrome white/grey/ink
- Stamp every photo with its inset map squircle
- Use exactly one lime pill per screen, paired with grey pills
- Draw routes twice: dark outline then lime core
- Keep charts as thin black lines with right-side min/max

### Don't
- Don't colour headers, tab bars or text with lime
- Don't use lime for secondary buttons or toggles
- Don't put borders or shadows on photo cards
- Don't fill line charts or add gridlines
- Don't use more than two status colours, and only as dots
- Don't use gradients in UI chrome (photos may have natural light)

## 8. Responsive Behavior

- 375–440pt widths: card photo height scales ≈ 0.58 × width; inset squircle stays 64pt.
- Dynamic Type: titles scale; meta row may wrap to two lines at XL — drop the reviews count first.
- Touch targets ≥ 44pt; discs are 40pt visual inside a 44pt hit area.
- Safe areas: detail hero and map ignore the top inset; sticky bars respect the bottom inset and paint white behind the home indicator.

## 9. Agent Prompt Guide

### Quick Color Reference
- Canvas `#FFFFFF`, Ink `#141414`, Secondary `#6E6E6E`, Hairline `#E6E6E6`
- Field `#F1F2EF`, Pill `#EEEEEE`
- Lime `#8EE86A` on Lime Ink `#10200A`; Route Edge `#1E3A17`
- Status dots `#3FAE49` / `#E3A53B`

### Example Component Prompts
- "A 232pt photo card, 16pt radius, white bookmark + heart discs top-right, 64pt white-bordered map squircle bottom-right with a lime route, pager capsule bottom-centre; below it an 18pt bold title, grey location and a meta row with star, green dot and middots."
- "A map bottom sheet: 24pt title with chevron, icon meta line, list of plots with 44pt plot thumbnails and trailing grey sun capsules; sticky lime Reserve pill + grey Directions pill."
- "A trail-style line chart: 2pt black smoothed line, max/min stacked on the right, hairline baseline, three axis labels, current point on a translucent lime band."

### Iteration Guide
1. If a screen looks loud, remove lime until only the primary pill remains.
2. If a card looks generic, check the inset squircle and the white discs are present.
3. If data looks heavy, thin the line to 2pt and delete fills/grids.
