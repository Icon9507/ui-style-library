---
version: alpha
name: Sparkle Tilt
description: "A bright, picture-led iOS style for a home-screen styling studio: pure white canvas, rounded picture tiles laid out as a collage tilted 12° and dissolving into white, heavy black grotesque headlines centred beneath, solid black four-point sparkles as the only ornament, and one dusty-rose slab button. Tiles carry a white label bottom-left and a white rounded-square checkbox top-right."
colors:
  primary: "#0B0B0C"
  accent: "#E8A69B"
  light:
    canvas: "#FFFFFF"
    well: "#F5F3F1"
    track: "#EDEAE7"
    hairline: "#EAE7E4"
    ink: "#0B0B0C"
    secondary: "#6E6A67"
    tertiary: "#A5A19E"
    stone: "#B8B6B4"
    dot: "#CBC9C7"
    rose: "#E8A69B"
    rose-deep: "#C97F73"
    rose-wash: "#FBEEEB"
    tile-scrim: "#00000070"
  dark:
    canvas: "#0E0E0F"
    well: "#1B1A1A"
    track: "#262524"
    hairline: "#2A2928"
    ink: "#FAFAF9"
    secondary: "#A29E9B"
    tertiary: "#6F6C69"
    stone: "#5A5856"
    dot: "#474544"
    rose: "#E8A69B"
    rose-deep: "#F0BDB4"
    rose-wash: "#2B1F1D"
    tile-scrim: "#00000070"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  headline: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  tile-title-lg: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.3px }
  tile-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  prompt: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.3 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.35 }
  sub: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  swatch: 5px
  checkbox: 8px
  chip: 10px
  button: 13px
  icon: 15px
  tile: 16px
  card: 18px
  collage-tile: 22px
  dot: 9999px
spacing:
  margin: 18px
  cta-margin: 28px
  tile-gap: 9px
  tile-label-inset: 16px
  checkbox-inset: 12px
  section-gap: 22px
  button-height: 62px
  chip-height: 36px
  collage-tilt: 12deg
---

# Design System: Sparkle Tilt (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Loomi**, a fictional studio for matching icons, widgets and wallpapers.

## 1. Visual Theme & Atmosphere

Sparkle Tilt is a gallery wall on a sheet of bright white paper. The canvas is pure `#FFFFFF` and stays out of the way; all the colour on a screen comes from the **pictures**. Those pictures are rounded tiles, and on showcase screens they are arranged as a loose collage **tilted 12° clockwise**, cropped by the screen edges, and then **dissolved into white** over the lower half so the headline can sit on clean paper.

Two things anchor the white: **heavy black type** (SF Pro Bold, tight tracking, centred in two balanced lines) and **solid black four-point sparkles** with concave sides, always in a cluster of two or three at different sizes. They are the only ornament.

The single brand colour is a **dusty rose** (`#E8A69B`) used as a wide, low-radius slab button with a white label. Everything interactive that is not the primary action is either black or a near-white well (`#F5F3F1`).

**Key Characteristics:**
- Pure white canvas; pictures supply all colour
- Collage of 22pt-radius tiles rotated 12°, bleeding off the edges, fading to white from 50% to 74% of screen height
- Black four-point sparkles (66 / 44 / 34pt) grouped in the top-right quadrant
- Centred two-line Bold headline, 30pt, −0.6 tracking, pure ink
- Dusty-rose slab button: 62pt tall, 13pt radius, 28pt side margins, white 17pt Semibold label
- Picture tiles: 16pt radius, white Bold label bottom-left, white rounded-square checkbox top-right
- 2-column grid with a tight 9pt gutter; the last row slides under a white fade

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0B0B0C`: headlines, sparkles, selected chip fill, checked checkbox, peak bar, selected tab.
- **Secondary** `#6E6A67`: subtitles, bylines, icon captions.
- **Stone** `#B8B6B4`: unselected tabs; also the disabled fill of the slab button before a choice is made.

### Surfaces
- **Canvas** `#FFFFFF`: every screen background and the fade colour.
- **Well** `#F5F3F1`: chips, circular nav buttons, the stats hero card, swatch pills.
- **Hairline** `#EAE7E4` (1pt): row separators only.

### Accent
- **Rose** `#E8A69B`: the primary button, "Pack of the week" badge, filled meter cells, weekday bars, one solid stat tile.
- **Rose Deep** `#C97F73`: text links on white ("See all 64") where rose would be too pale.

Tile art stays muted and slightly desaturated (fog greys, rust, linen, alpine blue); pack swatches are sampled from it as 16pt rounded squares.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.8 | Screen titles, pack name |
| Headline | SF Pro | 30pt | 700 | −0.6 | Centred two-line cover statement |
| Figure | SF Pro | 60pt | 700 | −2.0 | Hero number on stats |
| Tile Title L | SF Pro | 22pt | 700 | −0.3 | Featured tile label |
| Tile Title | SF Pro | 17pt | 700 | 0 | Label on a grid tile, section heads |
| Button | SF Pro | 17pt | 600 | 0 | Slab button label |
| Body | SF Pro | 15pt | 600 | 0 | Rows, selection bar |
| Sub | SF Pro | 14pt | 500 | 0 | Subtitles and bylines in Secondary |

Principles: one family, two voices — Bold ink for anything named, Medium grey for anything explained. Sentence case throughout. Text on pictures is always white with a soft `black 25% / r4 / y1` shadow over a bottom scrim.

## 4. Component & Surface Craft

- **Picture tile**: 16pt continuous radius, no border, no shadow. Bottom half carries a clear-to-`black 44%` scrim. Label inset 16pt left / 14pt bottom; optional 12pt meta line beneath.
- **Checkbox**: 28pt white rounded square, 8pt radius, 12pt from the tile's top-right corner, shadow `black 10% / r3 / y1`. Checked = ink fill with a white heavy checkmark.
- **Slab button**: full width minus 28pt margins, 62pt tall, 13pt radius, Rose fill, white label; optional lighter trailing phrase after a middle dot. Disabled = Stone fill.
- **Chips**: 36pt tall, 10pt radius, 15pt horizontal padding. Selected = ink fill, white label; rest = Well fill, ink label.
- **Sparkle**: four-point star with quad-curved concave sides (control points at 22% of the way to each edge midpoint). Always solid ink on white, or solid white on Rose. Never outlined, never tinted.
- **Collage tile**: 22–24pt radius; tilted 12° as a group on the cover, or individually (−7° / +9°) in a pack hero. Floating widget tiles add shadow `black 12% / r14 / y8`.
- **Tab bar**: flat white, four items, 20pt filled glyph over an 11pt label; selected ink, others Stone. No capsule, no divider.

## 5. Layout, Spacing & Rhythm

- Side margin 18pt for content; 28pt for the slab button so it reads narrower than the pictures.
- Grid: two columns, 9pt gutter both ways; tiles 160pt tall, featured tile full width at 168pt.
- Cover: collage occupies the top ~60%; white fade 50% → 74%; headline, 10pt, subtitle, 24pt, button, 20pt, pager, 44pt bottom.
- On browsing screens the last grid row is deliberately cropped by a 96pt white fade that turns solid in its lower 40%, so the selection bar sits on clean white.

## 6. Data, Media & Interactive States

- **Icon-grid meter**: 64 rounded-square cells in 16 columns, 4pt gap, cell radius 28% of its side. Done = Rose, the most recent = Ink, remaining = Track. It doubles as a miniature of the home screen.
- **Bars**: 9pt-radius columns, 10pt gap, Rose fill; the peak day is Ink with ink labels; weekend bars drop to Rose 45%. Value above, weekday initial below, no axes or gridlines.
- **Selection**: checkbox turns ink; a selection bar appears ("1 pack selected" + compact Rose button, 44pt, 11pt radius).

## 7. Do's & Don'ts

**Do**
- Let the pictures carry the colour and keep every surface white or Well.
- Tilt the collage as one group and let it bleed past the screen edges.
- Cluster two or three sparkles at clearly different sizes.
- Use Rose for exactly one primary action per screen.

**Don't**
- Don't add borders or drop shadows to grid tiles; only floating collage pieces get lift.
- Don't tint sparkles or use them as bullets inside body text.
- Don't put grey or dark text on pictures — white on scrim only.
- Don't round the slab button into a capsule; its 13pt radius is part of the look.
