---
version: alpha
name: Arbor Capsule
description: "A bright, friendly plant-care iOS style: pure white canvas, deep forest-green rounded headlines, cool grey wells instead of bordered cards, and tall stadium-shaped 'portals' that frame every plant illustration. One vivid leaf-green capsule is the only primary action; a single near-black glasshouse card with a green glow carries the hero number."
colors:
  primary: "#0C3B22"
  accent: "#12A150"
  light:
    canvas: "#FFFFFF"
    well: "#EEF1F3"
    well-deep: "#E2E7EA"
    mint: "#DFF4E6"
    forest: "#0C3B22"
    leaf: "#12A150"
    ink: "#14201A"
    secondary: "#66716B"
    tertiary: "#9AA39E"
    outline: "#C3CBC7"
    amber: "#F59E0B"
    amber-wash: "#FDE9C4"
    amber-ink: "#8A5300"
    sky: "#3B82F6"
    night: "#0D1411"
    night-raised: "#17211C"
    glow: "#5BE08F"
  dark:
    canvas: "#0D1411"
    well: "#17211C"
    well-deep: "#202C26"
    mint: "#143524"
    forest: "#E8F5EC"
    leaf: "#19B85C"
    ink: "#F1F5F2"
    secondary: "#9BA8A1"
    tertiary: "#66716B"
    outline: "#34423B"
    amber: "#F8B13A"
    amber-wash: "#3D2D0E"
    amber-ink: "#F8CF86"
    sky: "#6BA4FF"
    night: "#060A08"
    night-raised: "#17211C"
    glow: "#5BE08F"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 38px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  greeting: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  tab-selected: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 500, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row: { fontFamily: SF Pro, fontSize: 17.5px, fontWeight: 500, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  portal: 9999px
  pill: 9999px
  well-row: 18px
  well-card: 22px
  hero-card: 28px
  composer-top: 22px
spacing:
  margin: 22px
  row-height: 62px
  row-gap: 10px
  portal-gap: 14px
  section-gap: 26px
  button-height: 56px
  composer-field: 46px
---

# Design System: Arbor Capsule (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Arbor Capsule looks like a sunlit windowsill photographed against a white wall. The canvas is pure white (`#FFFFFF`) with no texture and no shadows anywhere. Structure comes from two things only: **cool grey wells** (`#EEF1F3`) that hold rows and cards without any border, and **deep forest-green type** (`#0C3B22`) set in a rounded geometric face that feels friendly rather than technical.

The signature move is **the portal**: every plant is seen through a tall stadium shape, a full capsule about 1.6 times taller than it is wide. Portals come in rows that deliberately run off both screen edges, with alternating rows offset sideways so the grid reads like a slow carousel caught mid-scroll. Each portal holds a flat botanical illustration on a soft backdrop, and the same capsule geometry returns in bars, tracks, buttons and the composer field.

One vivid **leaf green** (`#12A150`) is reserved for the primary action and for positive data. A single **glasshouse card**, near-black with a green radial glow behind a monstera, appears once on the stats screen for the hero score; it is the only dark surface in the product.

**Key Characteristics:**
- Pure white canvas; no shadows, no hairline borders on cards
- Forest green `#0C3B22` for every headline, tab and glyph button; SF Pro Rounded 700
- Stadium portals (full capsule, about 1 : 1.6) framing flat plant illustrations, bleeding off screen edges
- Cool grey wells `#EEF1F3`, 18pt radius rows at 62pt tall, 22pt radius cards
- Text-only top tabs: the selected one grows to 25pt bold with a 34 × 4pt forest underline pill
- One leaf-green capsule CTA per screen, 54–56pt tall, white rounded label
- One near-black glasshouse card with green glow for the hero figure

## 2. Color Palette & Roles

### Brand greens
- **Forest** `#0C3B22`: headlines, tabs, section heads, icon buttons, the camera pill, today's bar.
- **Leaf** `#12A150`: primary CTA fill, completed bars, progress fills, check glyphs.
- **Mint** `#DFF4E6`: match chip and other positive tag backgrounds with Forest text.

### Neutrals
- **Canvas** `#FFFFFF`: the only page background.
- **Well** `#EEF1F3`: rows, tiles, chart container, composer dock.
- **Well deep** `#E2E7EA`: round secondary buttons that sit on white or on a well.
- **Ink** `#14201A`: row titles and values. **Secondary** `#66716B`: supporting copy. **Tertiary** `#9AA39E`: placeholders, chevrons, footnotes.
- **Outline** `#C3CBC7`: the 1pt composer field stroke, the only outline in the system.

### Signals
- **Amber** `#F59E0B`: guidance glyphs, sunlight, mild warnings (tag: `#FDE9C4` / `#8A5300`).
- **Sky** `#3B82F6`: water and chat glyphs.
- **Night** `#0D1411`: the glasshouse card. White text at 100 / 62 / 55 percent opacity.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 38pt | 700 | −0.6 | Cover headline, two lines |
| Figure | SF Pro Rounded | 60pt | 700 | −1.5 | Hero score on the night card |
| Greeting | SF Pro Rounded | 30pt | 700 | −0.4 | Screen greeting, species name (29pt) |
| Tab selected / Tab | SF Pro Rounded | 25 / 19pt | 700 / 500 | 0 | Top text tabs |
| Section | SF Pro Rounded | 20pt | 700 | 0 | Group heads, card titles (18pt) |
| Button | SF Pro Rounded | 18pt | 600 | 0 | Capsule CTA labels |
| Row | SF Pro | 17.5pt | 500 | 0 | Well row titles |
| Body | SF Pro | 15–16.5pt | 400 | 0 | Sub-copy, diagnosis text, line spacing +3 |
| Meta / Tag | SF Pro | 12.5–13pt | 500–600 | 0 | Captions, chips, axis labels |

Principles: rounded for anything said by the brand (headlines, tabs, buttons, numbers), plain SF Pro for anything read as information. Sentence case everywhere; numerals in rows and charts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Portal**: `Capsule(style: .continuous)` clip over a Canvas illustration. Sizes: cover 150 × 244, detail hero 156 × 248 with 120 × 196 neighbours at 55 percent opacity, feed 104 × 164, night card 104 × 176. Gap 12–14pt. No border, except a 1pt white 10 percent ring on the night card.
- **Well row**: 62pt tall, 18pt radius, 18pt side padding; 21pt tinted solid glyph in a 30pt column, title, trailing 14pt chevron in Tertiary.
- **Top tabs**: left-aligned text, 22pt apart; trailing 30pt sand membership seal and a 21pt gear in Forest.
- **Primary CTA**: Leaf capsule, full width, 56pt (54pt in a bottom bar), white rounded label. Paired secondary is a 54pt Well-deep circle with a Forest glyph.
- **Composer dock**: Well background with 22pt top corners, bleeding to the bottom edge. Field 46pt capsule with Outline stroke; camera pill 62 × 46 Forest; mic 46pt circle.
- **Chips**: 24pt capsules; mint with Forest text for positive, amber wash for caution.

## 5. Layout, Spacing & Rhythm

- Side margin 22pt. Portal rows ignore the margin and run edge to edge.
- Row gap 10pt; headline to sub-copy 6pt; sub-copy to first row 18pt; section gap 26–28pt.
- Cover: two portal rows offset −48pt and +34pt, fading into white over 150pt before the text block.
- Bottom bars are attached with `safeAreaInset`, so scroll content never hides behind them.

## 6. Data, Media & Interactive States

- **Hero score**: 60pt rounded figure in white on Night, unit in 15pt white 50 percent, delta as a Glow chip on Leaf 22 percent, three small metrics beneath.
- **Week bars**: seven 26pt wide capsule tracks, 104pt tall, white on a Well card. Past days fill Leaf, today fills Forest with bold labels, future days show a dashed Leaf outline at the scheduled height. Counts sit above each bar.
- **Room light**: 8pt white capsule track with Leaf fill; the leading sun glyph fades from 35 to 100 percent amber with the value.
- **Diagnosis card**: amber status dot, rounded title, severity chip, two-line explanation, then a checklist with Leaf checkmarks.

## 7. Do's & Don'ts

**Do**
- Frame every plant image in a stadium portal and let rows bleed off the edges.
- Keep headlines Forest and rounded; keep data Ink and plain.
- Use wells for grouping and keep them borderless and flat.
- Reuse the capsule for bars, tracks, fields and buttons.

**Don't**
- Don't add drop shadows, gradients on surfaces, or hairline card borders.
- Don't use Leaf green for text on white or for more than one button per screen.
- Don't use rectangular or rounded-rect photo tiles; portals are always full capsules.
- Don't add a second dark card; the glasshouse card appears once.
- Don't use a system tab bar; navigation is the top text tabs plus the composer dock.
