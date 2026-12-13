---
version: alpha
name: Jewel Facet
description: "A dark, gallery-calm iOS style: a near-black stage carrying large continuous-corner squircle tiles in four saturated jewel tones, each etched with its own faint line geometry (facets, rings, rules, dot grid). Titles and tile names are set in a high-contrast white serif; everything supporting is a quiet grey grotesk. The tile wall is the interface."
colors:
  primary: "#FFFFFF"
  jewels:
    teal: "#0F5A55"
    teal-deep: "#0B3F3C"
    violet: "#8A63C9"
    violet-deep: "#6A4BA3"
    plum: "#8E3A5E"
    plum-deep: "#6E2B48"
    navy: "#14326B"
    navy-deep: "#0E2350"
    amber: "#6B5216"
  etch: "rgba(255,255,255,0.15)"
  light:
    stage: "#F3F1EE"
    raised: "#FFFFFF"
    hairline: "#E2DED8"
    ink: "#111111"
    secondary: "#6E6A66"
    tertiary: "#A19C96"
  dark:
    stage: "#111111"
    raised: "#1B1B1D"
    well: "#232326"
    hairline: "#2A2A2D"
    ink: "#FFFFFF"
    secondary: "#A3A3A8"
    tertiary: "#6C6C72"
typography:
  display: { fontFamily: New York, fontSize: 40px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  page-title: { fontFamily: New York, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  tile-title: { fontFamily: New York, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.4px }
  hero-figure: { fontFamily: New York, fontSize: 56px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  section-head: { fontFamily: New York, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: New York, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  tile-count: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  chip-label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.15 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0.2px }
rounded:
  swatch: 12px
  chip: 22px
  tile: 32px
  stage-card: 28px
  pill: 9999px
spacing:
  margin: 20px
  tile-gap: 12px
  chip-gap: 8px
  section-gap: 28px
  row-height: 76px
  tile-aspect: 1.0
---

# Design System: Jewel Facet (iOS)

All dimensions are iOS points. Reference device: iPhone 17 Pro (402pt wide). Dark mode is the native mode; the light palette exists for completeness but the style lives on black.

## 1. Visual Theme & Atmosphere

Jewel Facet is a jewellery case at night. The stage is a flat near-black (`#111111`) that runs edge to edge; nothing on it glows, nothing has a shadow. On that stage sit **big squircle tiles in four saturated jewel tones** — deep teal, soft violet, plum and midnight navy — arranged as a 2-column wall. Each tile carries a faint engraved pattern drawn in 15% white hairlines: the teal tile is cut into **rotated polygon facets**, the violet tile holds **concentric rings** rising from below, the plum tile is ruled with **broken horizontal lines**, the navy tile is a **dot grid**. The pattern is the tile's family signature; it reads as texture, never as illustration.

Type is literary. Titles and tile names are a **heavy transitional serif (New York, Bold)** in pure white, centred on tiles and left-aligned on pages — it gives a warm, bookish authority that contrasts with the cool gem colours. Everything that supports — counts, descriptions, durations — is SF Pro Regular in soft grey or 70% white on a tile.

Mood: calm, deliberate, premium. Large shapes, few of them. The screen is a wall of four or so gems, not a dashboard of twenty widgets.

**Key Characteristics:**
- Near-black stage `#111111`, no gradients on the stage, no shadows anywhere
- Four jewel tones as the *only* colour; each tile has a 2-stop vertical gradient from its tone to its deep tone (top → bottom) — subtle, ≤ 25% luminance drop
- Continuous-corner squircles: 32pt radius on full tiles, 22pt on chips, 12pt on swatches
- Every jewel surface is etched with its family pattern at `white @ 15%`, 1pt lines
- New York Bold white for titles; SF Pro grey for captions; centred titles on tiles with the count caption pinned near the bottom edge
- A horizontal row of small tall chips (portrait squircles) above the wall = "recent"
- Primary action = a **white capsule** with black label; there is no accent colour beyond white

## 2. Color Palette & Roles

### Stage (dark)
- **Stage** `#111111` — every background.
- **Raised** `#1B1B1D` — rare grouped surfaces (stat cards, tab bar plate).
- **Well** `#232326` — unselected chip fill, ring track, empty bar.
- **Hairline** `#2A2A2D` — 1pt dividers between list rows (inset to text edge).

### Jewels (identity, same in both modes)
| Family | Tone | Deep | Etch pattern |
|---|---|---|---|
| Teal (Reframe) | `#0F5A55` | `#0B3F3C` | rotated polygon facets |
| Violet (Ground) | `#8A63C9` | `#6A4BA3` | concentric rings from bottom-centre |
| Plum (Affirm) | `#8E3A5E` | `#6E2B48` | broken horizontal rules |
| Navy (Breathe) | `#14326B` | `#0E2350` | dot grid, 22pt pitch |
| Amber (quote chips only) | `#6B5216` | `#54400F` | none — a small gold `“` glyph `#F2C14E` |

### Text
- **Ink** `#FFFFFF` — titles, figures, tile names.
- **On-jewel caption** `rgba(255,255,255,0.78)` — counts on tiles.
- **Secondary** `#A3A3A8` — descriptions, subtitles.
- **Tertiary** `#6C6C72` — durations, axis labels, footnotes.

### Accent discipline
White is the accent. The only "lit" element on a screen is the white capsule button or the selected white chip. Jewel tones are family identity — never use teal for "success" or plum for "error". Destructive: white text with a `exclamationmark.circle` glyph, no red.

## 3. Typography & Hierarchy

| Role | Face | Size | Weight | Colour | Tracking | Notes |
|---|---|---|---|---|---|---|
| Display | New York | 40 | Bold | Ink | −0.8 | Cover headline, 2–3 lines, tight 1.08 |
| Page Title | New York | 36 | Bold | Ink | −0.6 | Left, under status bar |
| Hero Figure | New York | 56 | Bold | Ink | −1 | Stat numerals; proportional digits |
| Tile Title | New York | 30 | Bold | Ink | −0.4 | Centred in tile, optically slightly above centre |
| Section Head | New York | 22 | Bold | Ink | 0 | Family group headers |
| Row Title | New York | 19 | Semibold | Ink | 0 | List rows |
| Tile Count | SF Pro | 16 | Regular | white 78% | 0 | 22pt above tile bottom |
| Body | SF Pro | 16 | Regular | Secondary | 0 | Descriptions, max 2 lines |
| Chip Label | SF Pro Rounded | 13 | Bold | Ink | 0 | Centred, bottom of chip, 2–3 lines |
| Meta | SF Pro | 14 | Regular | Tertiary | 0 | Durations, dates; tabular digits |
| Caption | SF Pro | 12 | Medium | Tertiary | +0.2 | Axis letters, legends |

Principles: serif = names and numbers that matter; sans = everything that explains. Never set body copy in serif; never set a tile name in sans. Sentence case only, no all-caps eyebrows.

## 4. Component & Surface Craft

**Facet Tile** — square (1:1), 32pt continuous radius, jewel gradient fill, etched pattern clipped to the shape, Tile Title centred at 45% height, Tile Count 22pt from bottom. No border, no shadow. Pressed: scale 0.97.

**Recent Chip** — 92×124pt portrait squircle, 22pt radius, jewel or amber fill with a small centred motif (glyph or mini pattern) in the upper half, Chip Label bottom-centred. Row scrolls horizontally, 8pt gaps, bleeds off the trailing edge.

**Jewel Swatch** — 52pt squircle (14pt radius) mini-tile with the family pattern, used to lead list rows.

**List Row** — 76pt tall: swatch, 14pt gap, Row Title + Body (1 line) stacked, trailing Meta duration. Hairline inset to text edge.

**Selector Chip** — capsule, 36pt high, 16pt horizontal padding; unselected Well `#232326` fill + white 80% label; selected white fill + `#111111` label. On jewel surfaces: unselected `white @ 14%`.

**Primary Pill** — white capsule, 56pt high, full width minus margins, label SF Pro 17 Semibold `#111111`.

**Navigation chrome** — no nav bar background. Page title as type; trailing bare 22pt line glyph (`magnifyingglass`). Tab bar: floating `Raised` capsule (28pt radius, 64pt high) inset 20pt, four glyphs, selected glyph white + filled, others Tertiary.

## 5. Layout, Spacing & Rhythm
- Screen margin 20pt; tile gap 12pt; tiles fill the width in 2 columns (≈179pt each on 402pt).
- Title → chips 18pt; chips → wall 24pt; section gaps 28pt.
- Vertical rhythm is built in 4pt steps. The wall may run off the bottom under the tab bar plate only if the plate is solid.
- Cover headline sits centred with generous air (≥ 40pt above and below).

## 6. Data, Media & Interactive States
- **Bars**: rounded-top capsules 14pt wide, coloured by the week's dominant family; inactive weeks in Well. Axis letters Caption Tertiary.
- **Ring**: 14pt stroke, four jewel arcs separated by 3pt gaps, butt caps, track Well. Centre holds a serif figure.
- **Figures**: Hero Figure with Meta unit beneath; pair figures in a row separated by a 1pt hairline.
- **Streak**: seven 30pt circles; done = jewel-filled with white check; today = white ring; future = Well.
- **Empty state**: single dim tile outline (Well stroke) with serif line "Nothing here yet".
- **Selected**: white fill / white ring. Never glow.
- **Images/media**: none required — patterns are the imagery. Avatars, if any, are jewel squircles with a serif initial.

## 7. Do's & Don'ts
**Do**
- Keep the stage pure near-black and let 3–5 big gem tiles carry the screen.
- Etch every jewel surface with its own family pattern at 15% white.
- Use New York Bold for every name and numeral that matters.
- Use continuous (`.continuous`) corners everywhere.
- Keep the only bright element white.

**Don't**
- Don't add drop shadows, glows, glass blur or neon.
- Don't introduce a fifth saturated hue, a brand accent, or red/green status colours.
- Don't put sans-serif on tile titles or serif in body copy.
- Don't shrink tiles into a dense grid of small icons — they are large, few, generous.
- Don't use stock `List`/`Form` styling or grey grouped backgrounds.
