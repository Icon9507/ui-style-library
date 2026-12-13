---
version: alpha
name: Nightbloom Halo
description: "A dark, showroom-style iOS look for a live-wallpaper product: near-black canvas tinted by a soft ambient glow borrowed from the wallpaper on stage, lock-screen preview tiles with oversized ghost clock numerals, wide geometric bold titles centred like poster type, and one electric-blue capsule button that visibly emits light. Blue means 'act' or 'selected'; volt green means 'charging'; everything else is white at three opacities."
colors:
  primary: "#1F8BFF"
  accent: "#35D66E"
  dark:
    canvas: "#060607"
    surface: "#FFFFFF0F"
    surface-line: "#FFFFFF1A"
    bezel: "#1A1C20"
    ink: "#FFFFFF"
    secondary: "#FFFFFF9E"
    tertiary: "#FFFFFF61"
    blue: "#1F8BFF"
    blue-top: "#2E96FF"
    blue-deep: "#0A6CF0"
    blue-glow: "#3D9BFF"
    volt: "#35D66E"
    gold: "#F6B93B"
    rose: "#C2476A"
    glow-wine: "#5A1528"
    glow-indigo: "#0D2F66"
    glow-forest: "#0F5A2C"
    glow-graphite: "#1A1C22"
typography:
  display: { fontFamily: SF Pro Expanded, fontSize: 40px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro Expanded, fontSize: 26px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.4px }
  title-light: { fontFamily: SF Pro Expanded, fontSize: 22px, fontWeight: 400, lineHeight: 1.1 }
  figure: { fontFamily: SF Pro Expanded, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  ghost-clock: { fontFamily: SF Pro Compressed, fontSize: 42% of tile width, fontWeight: 500, lineHeight: 1.0 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  subtitle: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.3 }
  row-title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  label: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.2 }
  badge: { fontFamily: SF Pro, fontSize: 9px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
rounded:
  tile: 11.5% of tile width
  card: 28px
  phone: 42px
  thumb: 9px
  button: 9999px
  chip: 9999px
spacing:
  margin: 16px
  button-margin: 24px
  grid-gap: 12px
  row-gap: 14px
  card-padding: 18px
  button-height: 54px
  halo-inset: 9px
  chip-height: 34px
  icon-button: 42px
---

# Design System: Nightbloom Halo (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Nightbloom Halo is a dark showroom: the room lights are off and the wallpaper is the only lamp. The canvas is near-black (`#060607`) and never flat — two large radial washes leak in from the top-left and right edges, tinted by whichever wallpaper is on stage (wine for crimson florals, forest green for the charging effect, indigo for the report, graphite for the browse grid).

The hero object is the **lock-screen tile**: a rounded portrait rectangle filled with illustrative art, with a tiny label, a huge translucent **ghost clock**, and the flashlight / camera pucks at the bottom corners. The clock is the signature — compressed numerals stretched 1.38× tall, white at 42% fading to 16%, blended additively so the art glows through the digits.

The only saturated chrome is the **electric-blue capsule** at the bottom of every flow screen. It has a top-lit gradient, a white inner rim, and two stacked blue shadows so it reads as emitting light. On the cover it sits inside a translucent white halo ring, as if being pressed.

**Key Characteristics:**
- Near-black canvas `#060607` with two wallpaper-tinted radial glows (60–85% opacity, 300–420pt radius) and a central black vignette
- Lock-screen tiles with ghost clock numerals, 1pt white 8% rim, corner radius 11.5% of width
- Titles centred, bold, expanded width (poster type); optional light-weight line above a bold line
- One blue glowing capsule per screen, 54pt tall, always pinned to the bottom
- Selection = 3pt `#1F8BFF` outline + blue glow + 24pt blue check puck; never a tint overlay
- Glass cards: white 6% fill, 1pt white 16→4% gradient rim, 28pt radius, no shadow
- Volt green `#35D66E` reserved for charging and battery; gold `#F6B93B` only inside artwork and one data bar

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: titles, figures, selected row names, button labels.
- **Secondary** white 62%: subtitles, card labels, chip labels, durations.
- **Tertiary** white 38%: dates, percentages, download counts, axis letters.

### Light sources
- **Blue** `#1F8BFF` (gradient `#2E96FF → #0A6CF0`): the action capsule, the selection outline, today's bar. Glow shadows use `#3D9BFF` 75% / r14 and `#1F8BFF` 45% / r30 / y6.
- **Volt** `#35D66E`: bolt icons, the charge ring, the battery sparkline. Glow `volt 70% / r8`.
- **Rose** `#C2476A`: the favourite heart and the first "most worn" bar. **Gold** `#F6B93B`: a third data bar; otherwise art only.

### Surfaces
- **Canvas** `#060607`; **Glass** white 6% with white 10% line; **Bezel** `#1A1C20` for the device frame.
- **Ambient glows** (never as fills): wine `#5A1528`, indigo `#0D2F66`, forest `#0F5A2C`, graphite `#1A1C22`.

Contrast: Ink on canvas 20.4:1; secondary ≈ 8.3:1; tertiary ≈ 3.6:1 (metadata only, never interactive).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Expanded | 40pt | 700 | −0.8 | Product name on cover |
| Title | SF Pro Expanded | 26–32pt | 700 | −0.4 | Screen title, wallpaper name |
| Title Light | SF Pro Expanded | 22pt | 400 | 0 | Lead-in line above a bold title |
| Figure | SF Pro Expanded | 46 / 24pt | 700 | −1.2 | Hero stat / card stat |
| Ghost Clock | SF Pro Compressed | 0.42 × tile width | 500 | 0 | Lock-screen numerals, y-scale 1.38 |
| Button | SF Pro | 18pt | 600 | 0 | Capsule label |
| Subtitle | SF Pro | 17pt | 400 | 0 | One line under the display title |
| Row Title | SF Pro | 15pt | 600 | 0 | List rows |
| Label / Meta | SF Pro | 14 / 13pt | 500 | 0 | Card heads, chips, dates |
| Badge | SF Pro | 9pt | 700 | +0.6 | `LIVE` capsule only |

Principles: expanded width for anything that names or counts; standard width for anything that explains. Titles are centred on flow screens and never wrap past two lines. All numbers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Lock tile**: art → label (5.2% of width, 600) → ghost clock → pucks (16% of width, black 35% fill, white 14% hairline). Clipped with a continuous radius; unselected rim white 8% 1pt.
- **Glow capsule**: 54pt tall, full width minus 24pt margins. Fill gradient top→bottom, 1pt rim white 55→5%. Optional leading 19pt SF Symbol. **Halo variant**: 9pt inset inside a white 9% capsule (cover only).
- **Glass card**: 28pt radius, 16–20pt padding, label row in secondary 14pt first, content below.
- **Circle button**: 42pt, glass fill + line, 16pt 600 glyph.
- **Filter chip**: 34pt capsule; selected = solid white with black label; others glass with secondary label.
- **Device frame** (detail): 214 × 446pt, bezel `#1A1C20`, 5pt inset screen, 66 × 20pt island, gradient rim white 45→12%, shadow coloured by the art. Two ghost outlines (volt 28% line, forest 14% fill) peek from both edges; a white connector and fading cable hang below.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt for content, 24pt for the capsule (15pt when wrapped in its halo).
- Cover: title → 8pt → subtitle → 22pt → hero tile (aspect 0.47, fills remaining height) → 20pt → capsule.
- Browse grid: two columns, 12pt gutter, 14pt row gap, tile aspect 0.66, 8pt to its single-line caption row (name left, saves right). The `LIVE` badge sits on the tile's top-left corner (black 50% capsule, 10pt inset). Two full rows stay clear above the CTA; the third row slides under a 96pt canvas fade so the capsule floats over art. Paired stat cards share one height.

## 6. Data, Media & Interactive States

- **Wallpaper art** is drawn procedurally in `Canvas` from a seeded generator (vines, fronds, chrome orbs, dusk ridges, storm ring, aurora). No bitmap assets.
- **Bars**: 22pt capsules, max 88pt; idle = white 22→7% gradient; today = blue gradient with `r10` glow, value above in ink, weekday letter in blue.
- **Ring**: 7pt stroke, round cap, volt on a white 9% track, bolt glyph centred.
- **Sparkline**: 2pt volt line, volt 28→0% area, 7pt white end dot.
- **Selected tile**: blue outline + glow + check puck; caption turns ink. **Pressed capsule**: halo appears, scale 0.98.

## 7. Do's & Don'ts

**Do**
- Tint the ambient glow from the wallpaper currently on stage; change it per screen.
- Keep exactly one glowing blue capsule per screen and pin it to the bottom.
- Let the ghost clock overlap the art — it should feel etched in glass, not printed.
- Use expanded bold for names and numbers, centred on flow screens.

**Don't**
- Don't put coloured fills on cards; cards are glass, colour comes from glows and art.
- Don't use blue for decoration or volt green for anything unrelated to power.
- Don't add drop shadows to glass cards or tiles — only light sources cast glow.
- Don't use system `List`, tab bars, or large-title navigation bars.
