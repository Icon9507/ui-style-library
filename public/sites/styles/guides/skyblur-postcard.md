---
version: alpha
name: Skyblur Postcard
description: "An airy, optimistic travel style: an out-of-focus blue sky that sinks into deep navy and a meadow-green glow, with thick white-rimmed photo cards tilted and bleeding off the screen edges like postcards tossed onto a window. Type is plain white SF Pro at semibold, centred and confident. Controls are frosted white glass; the one solid object is a paper-white pill. A single sunlit yellow marks every price drop."
colors:
  primary: "#FDFEFF"
  accent: "#FFE27A"
  dark:
    canvas: "#1873C9"
    canvas-deep: "#0A3F73"
    abyss: "#072A4D"
    haze: "#BFE3FF"
    meadow: "#B9C05A"
    surface: "#FDFEFF"
    glass: "#FFFFFF24"
    glass-strong: "#FFFFFF2E"
    hairline: "#FFFFFF47"
    ink: "#12263A"
    ink-soft: "#4A6078"
    text: "#FFFFFF"
    secondary: "#FFFFFFB8"
    tertiary: "#FFFFFF80"
    sun: "#FFE27A"
    pin: "#FF5A4E"
    shadow: "#031A33"
typography:
  hero: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 600, lineHeight: 1.08, letterSpacing: -1.0px }
  figure: { fontFamily: SF Pro, fontSize: 68px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -2.4px }
  place: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.9px }
  price: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.8px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  axis: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  thumb: 15px
  day-cell: 20px
  glass-card: 28px
  photo: 34px
  photo-hero: 42px
  pill: 9999px
  circle: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  row-gap: 10px
  tile-gap: 12px
  section-gap: 30px
  photo-border: 5px
  pill-height: 56px
  tab-height: 64px
---

# Design System: Skyblur Postcard (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Forced dark scheme so the status bar reads white on the sky.

## 1. Visual Theme & Atmosphere

Skyblur Postcard looks like the view from a window seat with a handful of holiday prints thrown against the glass. The canvas is never flat: a vertical run from bright sky blue (`#3E9BEA`) through `#1873C9` into navy (`#0A3F73` → `#072A4D`), softened by heavily blurred blobs — a pale haze band across the middle, a dark pool lower left, and a **meadow-green glow** (`#B9C05A`) rising from the bottom edge as if the ground were just out of focus.

The signature move is **the tilted postcard**: a procedural "photo" with a thick pure-white rim and very large continuous corners, rotated between 6° and 27° and allowed to bleed off the screen. Small glossy trinkets (a pin, a ticket, a suitcase) drift between them at opposing angles.

Everything else gets out of the way: white SF Pro semibold straight on the sky, frosted white glass containers, exactly one solid paper-white pill per screen, and sunlit yellow (`#FFE27A`) reserved for money saved.

**Key Characteristics:**
- Blurred sky gradient `#3E9BEA → #1873C9 → #0A3F73 → #072A4D` with haze, shadow pool and meadow glow blobs (blur 55–80)
- Photo cards: 5–6pt white rim, 34–42pt continuous radius, tilt 6°–27°, shadow `#031A33 35% / r18 / y12`, bleeding off-edge
- Frosted glass: white 14% fill, 0.75pt gradient hairline (white 45% → 10%), 26–28pt radius
- Sun yellow `#FFE27A` only for drop badges, saved amounts and the live chart point
- Thumbnails are miniature postcards (3pt rim, ±6° tilt); floating glass tab capsule with a white selected pill

## 2. Color Palette & Roles

### Sky (canvas)
- **Sky Top** `#3E9BEA`, **Sky Mid** `#1873C9`, **Deep** `#0A3F73`, **Abyss** `#072A4D` — the four gradient stops, top to bottom.
- **Haze** `#BFE3FF` 55% across the middle; **Meadow** `#B9C05A` 85% plus teal `#2FA7A0` 55% as the ground glow.

### Foreground
- **Text** `#FFFFFF` — headlines, prices, row titles.
- **Secondary** white 72% — dates, captions, units. **Tertiary** white 50% — struck-through prices, axis labels.
- **Paper** `#FDFEFF` — the solid pill, selected chip, selected day, selected tab.
- **Ink** `#12263A` / **Ink Soft** `#4A6078` — text on Paper and on Sun.

### Accent discipline
- **Sun** `#FFE27A`: percentage-drop badges, "+$556" saved amounts, the current bar, the live chart dot, tiny fact glyphs. Never a large fill, never a button.
- **Pin** `#FF5A4E`, ticket blue and suitcase orange: sticker fills only.
- Photo contents carry all remaining colour; UI chrome stays white-on-blue.

Contrast: white on Sky Mid 4.9:1; Ink on Paper 15.3:1. Keep body copy off the brightest top 15% of the sky.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | SF Pro | 40pt | 600 | −1.0 | Cover statement, 4 short centred lines |
| Figure | SF Pro | 68pt | 600 | −2.4 | Total saved |
| Place | SF Pro | 46pt | 600 | −1.5 | Destination on detail |
| Title | SF Pro | 36pt | 600 | −0.9 | Screen title |
| Price | SF Pro | 30–40pt | 600 | −0.8 | Fare, monospaced digits |
| Row Title | SF Pro | 17pt | 600 | 0 | City names, card heads |
| Pill | SF Pro | 17pt | 600 | 0 | Button label in Ink |
| Body | SF Pro | 15pt | 400 | 0 | Subtitles in Secondary |
| Meta | SF Pro | 12.5–13pt | 400 | 0 | Dates, stops, booking notes |
| Badge | SF Pro | 12pt | 700 | 0 | `−57%` in Ink on Sun |

Principles: one weight (600) does the talking; hierarchy comes from size and opacity. Sentence case, lowercase wordmark, `.monospacedDigit()` prices with the struck old price beside its badge.

## 4. Component & Surface Craft

- **Photo card**: Canvas scene clipped to a continuous rounded rect, white `strokeBorder` on top (6pt hero, 5pt mid, 3pt thumb), one navy shadow, then rotated. Scenes end with a top-left light and bottom vignette so they read as photographs.
- **Sticker**: 40–54pt rounded gradient tile, top-lit white rim, bold white SF Symbol, tilted against the nearest photo.
- **Glass card**: white 14–16% fill, 0.75pt gradient hairline, 26–28pt radius, 16–18pt padding. No shadow — the sky shows through.
- **White pill**: Paper capsule, 56pt tall, Ink label, shadow `#031A33 30% / r14 / y8`. 196pt wide and centred on the cover; flexible width elsewhere.
- **Drop badge**: 22pt Sun capsule; the hero variant is 30pt, tilted 5°, pinned to the photo shoulder.
- **Boarding strip**: glass card, two 28pt airport codes joined by a dashed line and plane, dashed perforation, a 46pt row of three facts.
- **Tab capsule**: 64pt, `.ultraThinMaterial` + hairline, 36pt side margins; selected item is a 48pt Paper pill with label, the rest are bare white glyphs.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; glass padding 16–18pt; row gap 10pt; tile gap 12pt; section gap 30pt.
- Cover: three photos anchored near (104%, 22%), (−4%, 45%), (98%, 71%), leaving a ~200pt channel for the centred hero; pill ~90pt above the bottom edge.
- Detail: 300×318 hero photo at +7° top right, a 150×190 companion at −11° off the left; text starts near y 320. A navy top scrim (`#031A33` 50% → 0, 150pt) is masked to the hero photo so the status bar and glass buttons stay legible; boarding-pass times stay on one line ("May 6 · 4:35 PM").
- Tab labels and pass times never truncate or wrap (`lineLimit(1)` + `fixedSize`); stat tiles are 98pt tall, top-aligned; the fare chart is 86pt with the live dot fully inside its bounds.
- Stats: a 128×160 photo hangs off the top-right corner — every screen keeps one bleeding postcard.
- Bottom inset ≥ 100pt for the tab capsule or CTA row.

## 6. Data, Media & Interactive States

- **Fare line**: 2.5pt white stroke with round joins, smoothed by horizontal-tangent curves; area fill white 32% → 0%; gridlines white 10% at 0.75pt.
- **Typical fare**: 1pt dashed white 55% line, named in the footer legend.
- **Live point**: 12pt Sun dot with 2pt white ring and 22pt Sun 35% halo — always the last, lowest value.
- **Mini bars / ring**: 7pt white 55% capsules with the current month in Sun; 5pt white ring on a 20% track.
- **Fare calendar**: six 74pt cells, 20pt radius; the cheapest day is Paper with Ink text, others glass.
- **Pressed**: scale 0.97, glass tint rises to 24%. **Disabled**: 40% opacity. No colour change on selection — selection is always Paper.

## 7. Do's & Don'ts

**Do**
- Tilt every photo and let at least one per screen run off the edge.
- Keep the white rim thick and the corners generous; the rim is the brand.
- Set headlines straight onto the sky and let the haze blob provide contrast.
- Reserve Sun yellow for savings and nothing else.

**Don't**
- Don't lay photos in a square, upright grid or drop their border.
- Don't use opaque dark panels, system `List` styles or a standard navigation bar.
- Don't use red/green for price movement; drops are Sun, everything else is white.
- Don't use all-caps eyebrows, serif faces or weights heavier than 700.
