---
version: alpha
name: Airmail Perf
description: "A bright, collectible iOS style for stays and travel: an ice-blue sky canvas, heavy rounded ink-navy headlines, and every listing drawn as a perforated white postage stamp tilted a few degrees in a loose collage. An ultramarine postmark with wavy killer bars is the one state mark for kept and booked; red-and-blue airmail stripes appear only on trip tickets. Vermilion is the single warm spark."
colors:
  primary: "#1F3BFF"
  accent: "#FF4B2B"
  light:
    canvas-top: "#D5E4FB"
    canvas: "#E6EFFC"
    canvas-low: "#F4F8FF"
    paper: "#FDFEFF"
    surface: "#FFFFFF"
    ink: "#0D1440"
    ultramarine: "#1F3BFF"
    ultramarine-soft: "#8FA2FF"
    vermilion: "#FF4B2B"
    secondary: "#6C7699"
    perforation: "#C9D6F2"
    bar-rest: "#C7CEFF"
  dark:
    canvas-top: "#070B24"
    canvas: "#0B1030"
    canvas-low: "#10163D"
    paper: "#F3F6FF"
    surface: "#161D4A"
    ink: "#F1F4FF"
    ultramarine: "#6F84FF"
    ultramarine-soft: "#4354C8"
    vermilion: "#FF6A4D"
    secondary: "#97A1C8"
    perforation: "#2A3470"
    bar-rest: "#2A3470"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 39px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1px }
  title: { fontFamily: SF Pro Rounded, fontSize: 33px, fontWeight: 900, lineHeight: 1.05, letterSpacing: -0.8px }
  denomination: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 900, lineHeight: 1.0 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 900, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 900, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 900, lineHeight: 1.2 }
  stamp-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 800, lineHeight: 1.15 }
  body: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Mono, fontSize: 9px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.5px }
  tab: { fontFamily: SF Pro Rounded, fontSize: 10px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  stamp-art: 3px
  bar: 5px
  tile: 16px
  card: 20px
  panel: 24px
  dock: 28px
  pill: 9999px
spacing:
  margin: 20px
  stamp-padding: 14px
  stamp-gap: 18px
  card-padding: 16px
  section-gap: 18px
  perforation-notch: 5px
  search-height: 54px
  chip-height: 34px
  dock-height: 66px
---

# Design System: Airmail Perf (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Airmail Perf treats a stay as something you collect, not something you pin. The canvas is a cool ice-blue sky, graded top to bottom from `#D5E4FB` through `#E6EFFC` to `#F4F8FF`, with one soft white glow in the upper right. On that sky sit **perforated white stamps**: each listing is a paper-white (`#FDFEFF`) card whose outline is bitten by semicircular notches on all four edges, holding a flat vector landscape, a white price printed like a denomination, and a mono country line above a rounded title.

Stamps are never laid in a strict grid. They are **tilted 1.5–5° in alternating directions and offset** so the page reads like a loose album spread. Across them lands the second signature: an **ultramarine postmark**, a double ring with a three-letter city code and a Roman-numeral date, trailed by five wavy killer bars. The postmark is not decoration; it is how the app says *kept* and *booked*.

The third motif, **red-and-blue airmail stripes**, is rationed to trip tickets. Type is heavy SF Pro Rounded in ink navy with tiny tracked SF Mono eyebrows. The mood is crisp and modern, never sepia.

**Key Characteristics:**
- Listings are perforated stamps: 3pt-radius art, 10–16pt paper margin, notch radius 3.8–5.4pt
- Ultramarine `#1F3BFF` postmark = kept / booked state; drawn at 84% opacity like ink
- Airmail stripes (7pt band, 14pt units, red / gap / blue / gap) only on ticket cards
- Floating white dock, 28pt radius; the selected tab is a tiny ultramarine stamp

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#0D1440`: headlines, stamp titles, ratings, avatar fill, secondary circular icons.
- **Ultramarine** `#1F3BFF`: primary action fill, postmarks, mono country lines, selected chip and tab, peak bar.
- **Secondary** `#6C7699`: supporting copy, unselected tabs.

### Surfaces
- **Canvas** `#D5E4FB → #E6EFFC → #F4F8FF`: the only background, always a vertical gradient.
- **Paper** `#FDFEFF`: stamp bodies only.
- **Surface** `#FFFFFF`: search pill, chips, ticket and stat cards, dock.
- **Perforation** `#C9D6F2`: dotted tear and route lines in tickets.

### Accent discipline
- **Vermilion** `#FF4B2B` is a spark, not a theme: heart, `NEXT DEPARTURE` / `CHECK-IN` eyebrows, the headline squiggle, the dashed "booked" bar, the current-month dot. Never a large fill, never body text.
- Scene art uses sky blues, coral, teal and ink, always with one band of ultramarine.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 37–39pt | 900 | −1.0 | Two-line screen statement |
| Title | SF Pro Rounded | 31–33pt | 900 | −0.8 | Sheet name, stay name |
| Denomination | SF Pro Rounded | 17 / 21 / 30 / 36pt | 900 | 0 | White price on stamp art |
| Card Title / Section | SF Pro Rounded | 17–19pt | 900 | 0 | Ticket headline, group heads |
| Stamp Title | SF Pro Rounded | 12 / 13.5 / 16pt | 800 | 0 | Name under the art |
| Body | SF Pro Rounded | 12–13pt | 600 | 0 | Supporting lines in Secondary |
| Eyebrow | SF Mono | 8–10pt | 800 | +1.5 | Country, sheet number, ticket labels (caps) |

Principles: rounded shouts, mono whispers. All-caps only in mono eyebrows. Postmark dates use Roman-numeral months (`04 XII 26`).

## 4. Component & Surface Craft

- **Stamp card**: `StampShape` outline (semicircle notches at pitch 3.2 × radius), paper fill, shadow `ink 16–22% / r10–20 / y8–16`. Inside: scene art (3pt radius) with the denomination top-left in white with a soft ink shadow; below, mono country line in ultramarine, rounded title in ink, optional `★ 4.9` right-aligned.
- **Postmark**: outer ring 2.2pt, inner ring 1pt inset 6pt, `PARAVIA / LIS / 04 XII 26` stacked; five wavy bars to the right; rotated −12° to −13°; 84% opacity. Compact seal (54pt, paper-backed, `KEPT`) clips a stamp's top-right corner in lists.
- **Search pill**: white capsule 54pt, ultramarine magnifier, bold prompt, sky chip for dates, 40pt ultramarine circle action.
- **Chips**: 34pt white capsules, ink label; selected is ultramarine with white label.
- **Ticket card**: white, 20pt radius, 7pt airmail stripe band on top; vermilion mono eyebrow, rounded headline, secondary line. Detail variant adds a dotted tear line with two 16pt side notches.
- **Dock**: floating white, 18pt side margin, 66pt tall, 28pt radius; selected tab is a 40×32 ultramarine mini-stamp with a white glyph. On detail the dock becomes an action bar: total price, vermilion heart, ultramarine `Stamp this stay` capsule with a seal glyph.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; stamp gutter 16–20pt; card padding 16pt; section gaps 14–22pt.
- Feed: two 172pt columns, the right one dropped 30pt.
- Detail: hero stamp (256×300, −3°), a second view behind at +8°, postmark overhanging the right edge at sky height, above the hill bands, so the ultramarine ink never lands on ultramarine art.
- Content fades into `#F4F8FF` over the last 100pt above the home-indicator area (solid by 60%, and solid through the bottom safe area) so nothing collides with or shows beneath the dock; bottom inset ≥ 110pt. The last card on a screen must end above the fade.
- One collage per screen; everything else sits square so the tilt stays special.

## 6. Data, Media & Interactive States

- **Media**: flat vector landscapes only (gradient sky, haloed sun, three sine hill bands, optional gabled house). No photos, no network images.
- **Kept**: a compact `KEPT` postmark lands on the stamp corner; the heart turns vermilion.
- **Booked**: the full postmark crosses the stamp edge.
- **Bars**: 12 monthly columns, 5pt radius; rest = ultramarine 24%, empty month = 10%, peak = solid ultramarine with its value above; upcoming booked month = vermilion dashed outline on a 10% wash; a 4pt vermilion dot marks the current month.
- **Region split**: one 12pt segmented capsule with a four-column legend.
- **Postmark shelf**: city marks at 64pt, rotated ±5–10°, ending in a dashed `NEXT` ring.
- **Pressed**: scale 0.97; stamps straighten toward 0° on press.

## 7. Do's & Don'ts

**Do**
- Draw every listing as a perforated stamp, and tilt neighbours in opposite directions.
- Let exactly one large postmark cross a stamp edge per screen.
- Keep airmail stripes for ticket cards only.

**Don't**
- Don't use sepia, kraft textures, aged paper or script fonts; this is a modern album, not a prop.
- Don't put stripes on buttons, the dock, chips or stamps.
- Don't use vermilion for more than three small marks per screen.
- Don't use photos, real brand marks, system `List` styles or large navigation bars.
