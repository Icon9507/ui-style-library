---
version: alpha
name: Sprout Knoll
description: "A playful, sticker-book iOS style for screen-time control: a pale lavender canvas, enormous black rounded headlines, a green knoll with flat cartoon bushes and ink-outlined tulips, and a peach bulb mascot named Pip. Surfaces are white 'stickers' with a hard bottom edge instead of a blurred shadow."
colors:
  primary: "#1F1B2E"
  accent: "#3FA9A0"
  light:
    canvas-top: "#F4F3F9"
    canvas-bottom: "#E3E0EF"
    surface: "#FFFFFF"
    edge: "#C9C6D6"
    well: "#ECEAF4"
    ink: "#1F1B2E"
    text: "#443F55"
    muted: "#8B8799"
    link-blue: "#2F7FD6"
    teal: "#3FA9A0"
    teal-edge: "#2C8079"
    grass-top: "#86DB83"
    grass-bottom: "#48A956"
    bush: "#2FCB6E"
    leaf: "#36C46C"
    leaf-edge: "#249A52"
    peach: "#F7B594"
    sun: "#FFC629"
    coral: "#FF7A59"
    coral-edge: "#D95B3D"
    mint-wash: "#DDF5DF"
  dark:
    canvas-top: "#1B1826"
    canvas-bottom: "#13111C"
    surface: "#2A2638"
    edge: "#0E0C15"
    well: "#363148"
    ink: "#F4F2FA"
    text: "#CFCBDD"
    muted: "#8E899F"
    link-blue: "#6FB0F5"
    teal: "#4FBDB3"
    grass-top: "#4FA85A"
    grass-bottom: "#2B6E38"
    coral: "#FF8A6B"
typography:
  hero: { fontFamily: SF Pro Rounded, fontSize: 84px, fontWeight: 900, lineHeight: 0.9, letterSpacing: -2.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 56px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 900, lineHeight: 1.05, letterSpacing: -1px }
  section: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 900, lineHeight: 1.1 }
  lede: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 600, lineHeight: 1.4 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 800, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 800, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 700, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  row: 22px
  card: 28px
  hero-card: 30px
  app-glyph: 30%
  bar: 13px
  button: 9999px
  tab-capsule: 32px
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  row-gap: 12px
  card-gap: 16px
  section-gap: 26px
  edge-depth: 4px
  button-depth: 5px
  button-height: 58px
  row-height: 66px
  tab-height: 64px
---

# Design System: Sprout Knoll (iOS)

All dimensions are iOS points (1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is canonical.

## 1. Visual Theme & Atmosphere

Sprout Knoll looks like a sticker book that tells you the truth about your phone. The canvas is a cool lavender-grey wash (`#F4F3F9` → `#E3E0EF`) — airy, never white. On it sit three things only: **huge black rounded type**, **white sticker surfaces**, and **the knoll** — one green hill rising from the bottom edge with flat bushes, two tulips and Pip, a peach bulb with two leaves on its head.

The signature is blunt copy in a soft world: "Touch grass." at 84pt weight 900 in near-black ink, and directly beneath it a cheerful mascot on a hill. The app scolds in type and forgives in illustration.

Depth is never blurred. Every raised element sits on a **hard edge**: the same shape in a darker tone, offset 3–5pt straight down, like a pressed-plastic key. Characters and flowers get a 3.4pt ink outline; scenery stays flat and outline-free.

**Key Characteristics:**
- Lavender-grey gradient canvas; no pure white backgrounds
- SF Pro Rounded only, weights 600–900; hero 84pt / 900 / −2.5 tracking
- Knoll: one oversized ellipse `#86DB83` → `#48A956`; bushes `#2FCB6E` made of three rounded fingers on an oval
- Pip: peach `#F7B594` body, ink outline, glinting dot eyes, blush cheeks, two leaves
- Sticker surfaces: white + hard `#C9C6D6` edge 4pt down; zero blur shadows
- Capsule buttons 58pt with a 5pt edge: white + blue label, or teal + white label
- Coral `#FF7A59` means "running out"; leaf `#36C46C` means "fine"

## 2. Color Palette & Roles

### Ink & type
- **Ink** `#1F1B2E`: headlines, figures, selected states, today's bar, illustration outlines.
- **Text** `#443F55`: ledes, sub-lines, unit suffixes.
- **Muted** `#8B8799`: eyebrows, metadata, inactive tab glyphs, axis letters.

### Surfaces
- **Canvas** `#F4F3F9` → `#E3E0EF` — the only screen background.
- **Surface** `#FFFFFF` on **Edge** `#C9C6D6` — cards, rows, secondary buttons, tab capsule.
- **Well** `#ECEAF4` — bar and ring tracks, icon tiles, steppers, 2pt separators.
- **Ghost** Ink 7% — circular nav buttons, segmented tray.

### Action & signal
- **Link blue** `#2F7FD6`: label colour on white buttons and inline actions. Never a fill.
- **Teal** `#3FA9A0` (edge `#2C8079`): the single committed action per screen.
- **Leaf** `#36C46C` (edge `#249A52`): healthy bars, toggle on.
- **Coral** `#FF7A59` (edge `#D95B3D`): above 80% of a limit, over-budget days, streak flame.
- **Mint tag** `#DDF5DF` / `#1E7A3C`: positive deltas.

Contrast: Ink on canvas 15.6:1; Text on surface 9.6:1; white-on-teal only for ≥18pt heavy labels.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Hero | 84pt | 900 | −2.5 | One or two blunt words on the cover |
| Figure | 52–56pt | 900 | −1.5 | Time totals; `h`/`m` units at 24–26pt |
| Title | 36–38pt | 900 | −1.0 | Screen titles, app name |
| Section | 22pt | 900 | 0 | Group heads |
| Lede | 21pt | 600 | 0 | Two centred lines under the hero |
| Button | 18pt | 800 | 0 | Capsule labels |
| Row title | 16–17pt | 800 | 0 | App and setting names |
| Body | 15pt | 700 | 0 | Mascot speech, sub-lines |
| Meta / Tag | 12.5–14pt | 700–800 | 0 | Limits, captions, delta pills |
| Eyebrow | 12pt | 800 | +1.2 | Uppercase label above a figure |

All SF Pro Rounded. Nothing lighter than semibold: the system is loud by weight, not colour. Figures split into number + small unit. Row durations use `.monospacedDigit()`. Copy is short, second person, slightly cheeky.

## 4. Component & Surface Craft

- **Sticker card**: white, continuous radius 22 (rows) / 28 (cards), edge 4pt down. No border, no blur.
- **Capsule button**: 58pt, edge 5pt. Always a pair, equal width, 12pt apart; white/blue on the left, teal/white on the right.
- **Hero meadow card**: 222pt, radius 30, white-to-mint fill, a 150pt meadow clipped into the bottom, Pip at right, eyebrow + figure + mint tag top-left, the sun tulip planted mid-hill clear of Pip, and a white 38pt capsule on the grass carrying the ink budget bar. Edge is deep grass `#3A8F49`.
- **Limit row**: 66pt; tinted glyph tile, name + `38m / 45m`, 9pt bar, trailing 30pt circle (chevron on well, or white lock on ink when spent).
- **Nav chrome**: no nav bar. 42pt ghost circles; onboarding dots are 8pt with the current step stretched to a 24pt ink capsule.
- **Tab capsule**: floating, radius 32, 5pt edge; selected tab expands into an ink capsule with glyph + label, others glyph-only in muted.
- **Mascot bubble**: white sticker, radius 20, 3pt edge, beside a 78pt Pip; no tail.

## 5. Layout, Spacing & Rhythm

- Margin 20pt (22 on the cover); card padding 16–18; row gap 12; card gap 16; section gap 26.
- Cover: hero ~74pt below the chrome, lede 14pt under it; the meadow fills the bottom 350pt and bleeds past the home indicator; buttons rest on the grass.
- The hill is 160% of screen width, so its crown is centred and falls ~60pt toward each edge; Pip stands on the crown.
- One meadow per screen. Detail screens swap it for a small Pip with a bubble.

## 6. Data, Media & Interactive States

- **Week bars**: seven columns, 10pt gaps, radius 13, each on its own 4pt darker edge. Leaf = within budget, coral = over, ink = today.
- **Budget line**: 2pt dotted (2 on / 7 off, round caps) at Ink 28%, named by a well capsule above its right end, clear of the over-budget bars.
- **Progress bar**: 9–12pt capsule on well; coral above 80%, ink when spent.
- **Ring**: 18pt round-cap stroke, well track, coral progress, 44pt figure centred.
- **Stat tiles**: three equal stickers — tinted glyph, 28pt figure + 14pt unit, muted label.
- **App split**: 16pt segmented capsule over a two-column legend (dot, name left, duration right, 8pt rows) listing every segment.
- **Pressed**: the face drops onto its edge. **Disabled**: 45% opacity, edge kept.
- **Mascot moods**: open eyes = on track; closed arcs = limit nearly spent.

## 7. Do's & Don'ts

**Do**
- Give every raised surface a hard bottom edge in a darker shade of its own fill.
- Outline characters and flowers in ink; keep hill and bushes flat.
- Let one weight-900 headline or figure dominate each screen.
- Use ink for "selected" and "today"; teal for the one primary action.

**Don't**
- Don't use blurred shadows, glass materials or gradient buttons.
- Don't set anything in a light weight or a non-rounded face.
- Don't fill buttons with blue — it is label-only.
- Don't use coral decoratively; it always means time is running out.
- Don't put more than one meadow or mascot on a screen.
- Don't use system `List`/`Form` styling, hairline borders or large nav bars.
