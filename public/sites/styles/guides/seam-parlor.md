---
version: alpha
name: Seam Parlor
description: "A bright, confident iOS style for an AI room-restyling product: pure white canvas, heavy geometric sans headlines, and full-bleed room imagery cut in two by a thin white seam — the old room on one side, the redesign on the other. Actions are ink-black rounded slabs; coral red is reserved for tiny NEW badges and the one active marker; butter yellow marks anything paid."
colors:
  primary: "#121416"
  accent: "#E5483D"
  light:
    canvas: "#FFFFFF"
    soft: "#F5F4F1"
    hairline: "#E4E2DD"
    outline: "#C9C6C0"
    ink: "#121416"
    secondary: "#6B6B6B"
    tertiary: "#A5A29D"
    coral: "#E5483D"
    coral-wash: "#FCE9E6"
    butter: "#F8C665"
    sand: "#D8CDBB"
    room-oat: "#EFE9DE"
    room-oak: "#C9A77C"
    room-sage: "#A9B49A"
    room-clay: "#D99872"
  dark:
    canvas: "#0F1011"
    soft: "#1B1C1E"
    hairline: "#2A2B2E"
    outline: "#44464A"
    ink: "#F6F5F2"
    secondary: "#A3A19C"
    tertiary: "#6E6C68"
    coral: "#F05B50"
    coral-wash: "#3A1D1A"
    butter: "#F8C665"
    sand: "#6F675A"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.8px }
  title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  tile-label: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.2px }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.3px }
  tab: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  badge: 9999px
  tab-well: 10px
  swatch: 12px
  plan-card: 14px
  tile: 18px
  button: 20px
  stat-card: 26px
  media: 28px
  arch-top: 56px
  handle: 9999px
spacing:
  margin: 20px
  cover-margin: 24px
  tile-gap: 10px
  arch-gap: 12px
  section-gap: 26px
  button-height: 60px
  hero-height: 404px
  seam-width: 2px
  handle-size: 44px
---

# Design System: Seam Parlor (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is canonical.

## 1. Visual Theme & Atmosphere

Seam Parlor looks like a home magazine that has been cut down the middle with a scalpel. The page itself is plain white and stays out of the way; everything interesting happens inside the pictures. Each picture is a room drawn twice — the tired version and the redesigned one — and the two are joined by a **thin white seam**.

Typography is loud and friendly: heavy geometric sans, title case, tight negative tracking, usually centred on the cover and left-aligned everywhere else. Buttons are **ink-black slabs** (`#121416`) with a 20pt continuous radius — not capsules — so they read as solid furniture at the foot of the screen. Colour is rationed. **Coral red** (`#E5483D`) appears only as a tiny NEW badge, the last carousel dash, the selected tab and one highlighted bar. **Butter yellow** (`#F8C665`) means "paid": the PRO pill and the Best Offer tag.

**Key Characteristics:**
- Pure white canvas `#FFFFFF`; soft warm grey `#F5F4F1` for wells and tiles; no card shadows
- Before/after media split by a 2–3pt white seam; 44–54pt handle = black 30% disc + 2pt white ring + chevrons
- Heavy sans headlines (700), title case, tracking −0.3 to −0.8
- Ink slab button: 60pt tall, 20pt radius, white 17pt bold label
- Arch cards: 56pt top radii, 16pt bottom radii, a white 34pt `+` disc straddling the bottom edge
- Coral badge capsules (22pt tall, 11pt heavy caps) pinned top-left or straddling an edge
- Four-item flat tab bar; selected item sits in a 38×34 coral-wash rounded square

## 2. Color Palette & Roles

### Ink & text
- **Ink** `#121416`: headlines, button fill, selected-plan border, the dark stat card, selected variant ring.
- **Secondary** `#6B6B6B`: sub-lines, row descriptions, trailing section links.
- **Tertiary** `#A5A29D`: codes, reset dates, footnotes. Never on interactive labels.

### Surfaces
- **Canvas** `#FFFFFF` — the only page background.
- **Soft** `#F5F4F1` — stat tiles, icon wells, circular nav buttons, chips.
- **Hairline** `#E4E2DD` (1pt) — row separators, ring track. **Outline** `#C9C6C0` (1.5pt) — secondary button border, inactive page dots.

### Accent discipline
- **Coral** `#E5483D`: NEW / AFTER badges, active carousel dash, selected tab glyph (on **Coral Wash** `#FCE9E6`), the current-week bar, a bolt glyph. At most three coral elements per screen, none larger than a badge or a single bar.
- **Butter** `#F8C665`: PRO pill, Best Offer tag, positive-delta pill. Always with Ink text.
- **Room tones** (`#EFE9DE` oat, `#C9A77C` oak, `#A9B49A` sage, `#D99872` clay): live inside illustrations and paint swatches, never in chrome.

Contrast: Ink on Canvas 18.4:1; white on Ink 18.4:1; Secondary on Canvas 5.3:1; Ink on Butter 11.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 52pt | 700 | −1.8 | The one hero number on the stats card |
| Display | SF Pro | 31pt | 700 | −0.8 | Screen title, hero feature name |
| Title | SF Pro | 25pt | 700 | −0.6 | Render / project name |
| Section | SF Pro | 20pt | 700 | −0.3 | "Get Inspired", "What changed" |
| Button | SF Pro | 17pt | 700 | 0 | Slab and pill labels |
| Tile Label | SF Pro | 15.5pt | 700 | −0.2 | White label over photo gradient |
| Body | SF Pro | 16.5pt | 400 | 0 | Cover sub-copy, centred, 2 lines |
| Row | SF Pro | 15.5pt | 600 | 0 | List titles and prices |
| Meta | SF Pro | 14.5pt | 400 | 0 | Sub-lines in Secondary |
| Badge | SF Pro | 11pt | 800 | +0.3 | NEW, TREND, BEFORE, AFTER |

Principles: title case for headlines and buttons, sentence case for sub-copy. Weight does the hierarchy — 700 or 400, rarely anything between.

## 4. Component & Surface Craft

- **Split media**: "after" layer full-size, "before" layer masked to the seam position, white seam on top. Cover: seam at 62%, 3pt, 54pt handle. Detail: 46%, 2.5pt, 44pt handle, 28pt radius, BEFORE (black 45%) and AFTER (coral) badges in the top corners. Tiles: 90%, 1.5pt, no handle.
- **Ink slab**: full width, 60pt, 20pt continuous radius, optional trailing arrow. Its companion is a 60pt square outlined button (1.5pt Outline) with a single glyph.
- **Inspire tile**: 104pt tall, 18pt radius, 2-column grid with 10pt gaps, gradient + label, optional coral badge 10pt from the top-left.
- **Arch card**: 112×138 image, arch clip, badge straddling the top edge, `+` disc straddling the bottom, 14pt semibold title and 12pt count below.
- **Plan card**: 78pt, 14pt radius, 2pt Ink border, 26pt radio (ring + 13pt dot), price right-aligned; the butter tag overlaps the top-right border by half its height.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt on the cover). Section gap 26–28pt; title-to-content 14pt.
- Home hero is full-bleed, 404pt tall including the status bar, with a top-and-bottom black scrim (28% → 10% → 52%) so white type holds on pale walls.
- Cover media runs 620pt and dissolves into the canvas through a 170pt white gradient; copy, dots and slab stack upward from the home indicator.
- Wordmark over artwork never sits bare on busy shapes: on the cover it rides in a 34pt white 85% capsule (matching Skip); on the dark home hero it stays white with a soft 35% black shadow.
- Detail's sticky action bar (60pt heart tile + ink slab) sits on an opaque white ground that fades in over its top 22pt; the heart tile is white-filled so scrolling rows never show through.

## 6. Data, Media & Interactive States

- **Room illustrations** are flat Canvas scenes (living room, bedroom, bath, dining nook, facade) coloured by a swappable palette, so one composition renders as dated, Japandi, clay, coastal, noir or sage. Soft floor shadows, a pale light spill from the window, no outlines.
- **Bars**: 24pt wide, 7pt radius, white 18% on the Ink card; only the current week is coral. Value above, week label below, both 10.5–11.5pt.
- **Ring**: 6pt Ink stroke on a Hairline track, round cap, bold count centred.
- **Style mix**: one 14pt stacked bar with 3pt gaps in Ink / Coral / Butter / Sand, plus a two-column legend with direct percentages.

## 7. Do's & Don'ts

**Do**
- Show the seam wherever a result is shown — it is the product's promise in one line.
- Keep the page white and let the room palettes supply the warmth.
- Put one Ink slab at the bottom of every decision screen.
- Use coral for small, new or current things; use butter only for paid things.

**Don't**
- Don't turn the slab into a capsule or tint it — it is always Ink with a 20pt radius.
- Don't put coral behind body text or use it as a large fill.
- Don't add drop shadows to tiles or cards; the only shadows are under the tab bar and the `+` disc.
- Don't use grouped `List` styling, large navigation titles or thin font weights.
