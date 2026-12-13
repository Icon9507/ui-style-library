---
version: alpha
name: Acid Starburst
description: "A loud, club-flyer iOS style for a fictional beat-synced video editor called Strobo: pure black canvas, heavy italic uppercase headlines, an acid mint-to-lime gradient that outlines badges and selection rings, drifting four-point sparkles with ghost trails, and one periwinkle panel per screen carrying an orange starburst and die-cut stickers. Actions are chunky rounded slabs — off-white for neutral, solid lime for the money move."
colors:
  primary: "#C6FF1F"
  accent: "#FF9A0D"
  dark:
    canvas: "#050506"
    surface: "#141417"
    raised: "#1E1E23"
    hairline: "#FFFFFF1A"
    lime: "#C6FF1F"
    mint: "#2CFF8F"
    periwinkle: "#8C85F8"
    periwinkle-deep: "#6F66EE"
    orange: "#FF9A0D"
    pink: "#FF5FB7"
    ice: "#9ADBF7"
    straw: "#E6E29A"
    pill: "#F1F1F4"
    ink: "#0A0A0B"
    text: "#FFFFFF"
    secondary: "#FFFFFF9E"
    tertiary: "#FFFFFF61"
typography:
  hero-figure: { fontFamily: SF Pro Italic, fontSize: 54px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.5px }
  lettering: { fontFamily: SF Pro Italic, fontSize: 66px, fontWeight: 900, lineHeight: 0.95 }
  display: { fontFamily: SF Pro Italic, fontSize: 29px, fontWeight: 900, lineHeight: 1.08 }
  title: { fontFamily: SF Pro Italic, fontSize: 26px, fontWeight: 900, lineHeight: 1.1 }
  action: { fontFamily: SF Pro Italic, fontSize: 17px, fontWeight: 800, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro Italic, fontSize: 14px, fontWeight: 900, lineHeight: 1.15 }
  badge: { fontFamily: SF Pro Italic, fontSize: 15px, fontWeight: 900, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro Italic, fontSize: 12px, fontWeight: 800, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro Italic, fontSize: 10px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  use-pill: 8px
  lettering: 14px
  slab: 18px
  thumb: 20px
  card: 22px
  panel: 28px
  poster: 30px
  capsule: 9999px
spacing:
  margin: 18px
  grid-gap: 12px
  card-padding: 14px
  panel-padding: 20px
  section-gap: 14px
  slab-height: 56px
  chip-height: 34px
  tab-height: 66px
---

# Design System: Acid Starburst (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Acid Starburst looks like a club flyer that learned to move. The canvas is near-pure black (`#050506`) so that light has somewhere to come from: blurred straw and ice bokeh, then a drift of **four-point sparkles** — concave stars drawn with quad curves, each dragging a faint, slightly larger ghost of itself to the lower-left like a motion trail. Ice-blue **orbit glyphs** (two crossed ellipses) float between them.

Everything that speaks does so in **heavy italic**: headlines, button labels, tabs and badges all lean forward. Only explanatory copy stands upright.

Colour is disciplined into three voices. **Acid** (mint `#2CFF8F` → lime `#C6FF1F`) is the brand current: it outlines badges, rings the selected thumbnail and fills the primary action. **Periwinkle + orange** is the sticker world: once per screen at most, a periwinkle panel with faint radial rays hosts an orange jagged starburst, googly eyes, a smiley and lime lettering in black die-cut blocks with a white keyline. **Off-white** (`#F1F1F4`) is the neutral slab button.

**Key Characteristics:**
- Black canvas `#050506`; cards `#141417` with a 1pt white-10% hairline, no shadows
- Heavy italic (SF Pro 800–900, italic) for every headline, label and action; uppercase for titles
- Gradient-outlined capsule badge: 2pt mint→lime stroke, gradient-filled italic text, translucent black fill
- Four-point sparkles in straw / white / ice with a 28%-opacity ghost offset; crossed-ellipse orbits
- Thumbnail rail: 62–66pt rounded squares, the selected one 88pt inside a 4pt acid ring with a 5pt gap
- Periwinkle sticker panel with orange starburst — used once per screen, never as a background wash
- Slab buttons: 56pt tall, 18pt continuous radius; off-white neutral, lime primary, ink italic labels

## 2. Color Palette & Roles

### Brand current
- **Lime** `#C6FF1F`: primary slab fill, Use-Style pill, selected chip, selected tab, peak bar, played waveform, rank numeral, hero figure on periwinkle.
- **Mint** `#2CFF8F`: only as the leading stop of the acid gradient (badge stroke/text, selection ring, ring gauge). Never a flat fill.

### Sticker world
- **Periwinkle** `#8C85F8` → `#6F66EE` vertical gradient: hero panel, detail poster, the "cutout" card.
- **Orange** `#FF9A0D`: starburst, beat-marker dots.
- **Pink** `#FF5FB7`: likes count, seal sticker.
- **White keyline**: 3–5pt white outline on every sticker and lettering block.

### Particles
- **Straw** `#E6E29A`, **Ice** `#9ADBF7`, **White**: sparkles and orbits only. They never colour UI chrome.

### Surfaces & text
- **Canvas** `#050506`, **Surface** `#141417`, **Raised** `#1E1E23` (chips, circular icon buttons).
- **Pill** `#F1F1F4`: neutral slab and the delta capsule; label is Ink `#0A0A0B`.
- **Text** white; **Secondary** white 62%; **Tertiary** white 38% (units, unselected tabs).

On periwinkle, white is reserved for 12pt+ heavy labels; figures use Lime with a hard 3pt ink drop.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Lettering | SF Pro Italic | 66pt | 900 | Die-cut poster words, lime on ink block |
| Hero figure | SF Pro Italic | 54pt | 900 | The one big number on stats |
| Display | SF Pro Italic | 29pt | 900 | Cover headline, uppercase, centred, 2 lines |
| Screen title | SF Pro Italic | 26–27pt | 900 | Feed / stats / detail titles, uppercase |
| Action | SF Pro Italic | 17–18pt | 800–900 | Slab button labels, sentence case |
| Card title | SF Pro Italic | 14pt | 900 | Template names over artwork |
| Body | SF Pro | 13pt | 600 | Sublines, credits, descriptions |

Principles: if it is a name, a number or a verb, it leans. If it explains, it stands upright at semibold in secondary white.

## 4. Component & Surface Craft

- **Version badge**: capsule, 2pt acid gradient stroke, black 60% fill, gradient italic text; horizontal padding = font size, vertical = 0.45×.
- **Story progress**: four 3pt capsules, 5pt gap; done white, pending white 22%.
- **Thumbnail rail**: rounded squares (20pt radius, 1.5pt white-28% border), 14pt gap, outer ones at 55% opacity and bleeding off the screen edges. Selected: 88pt art at 24pt radius inside a 98pt, 28pt-radius ring stroked 4pt in acid gradient.
- **Template card**: artwork full-bleed, 22pt radius, hairline. Duration capsule top-left; heart, count and share stacked on the right edge; italic title, credit line and lime Use-Style pill bottom-left.
- **Slab buttons**: 56pt, 18pt radius. Neutral = `#F1F1F4`; primary = lime; both carry ink italic labels with an optional leading glyph. Pairs sit 10pt apart; the neutral is fixed 112pt, the primary flexes.
- **Sticker lettering**: lime 66pt italic on an ink rounded block (14pt radius) with a 5pt white outline, rotated −3° to −5°, lines overlapping by 6pt.
- **Tab bar**: floating capsule, 66pt, `#121215`, hairline, 18pt side margins; four tabs around a 50pt lime circle with an ink plus.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt (feed grid 16pt); section gap 14pt; card padding 14–16pt; panel padding 20pt.
- Feed is a two-column staggered grid, 12pt gutters, card heights alternating 252 / 206 / 200pt so the columns never align.
- Content under the tab bar fades into a 150–170pt black gradient that reaches the physical bottom edge rather than being clipped. On the cover, particles fade to canvas before the caption and slab so text never sits on a sparkle.

## 6. Data, Media & Interactive States

- **Bars**: seven columns, 9pt radius, white 16% fill; the peak alone takes the acid gradient and a lime value label. Every bar is labelled in monospaced digits; the unit is stated once.
- **Ring gauge**: 7pt stroke, white 12% track, acid gradient progress, round cap, italic percentage centred.
- **Beat map**: 56 rounded waveform bars; played portion lime, unplayed white 20%; every 7th bar is a beat — white, with a 4pt orange dot beneath; 3pt white playhead.
- **Delta**: off-white capsule, ink italic text with an up-right arrow. Direction is carried by the arrow and sign, not by red/green.
- **Selected**: lime fill (chips, tabs) or acid ring (thumbnails). **Pressed**: scale 0.97, no colour change. **Disabled**: 40% opacity.

## 7. Do's & Don'ts

**Do**
- Keep the canvas black and let particles and one sticker panel bring the colour.
- Set every headline, number and button label in heavy italic.
- Give each sparkle its ghost trail.
- Outline every sticker and lettering block in white.

**Don't**
- Don't use more than one periwinkle panel per screen, or tint ordinary cards with it.
- Don't use the mint stop as a flat fill; it only exists inside the gradient.
- Don't add drop shadows to cards; depth comes from hairlines and blur behind.
- Don't use system `List` / grouped `Form` styles or a standard navigation bar.
