---
version: alpha
name: Umbra Almanac
description: "A monochrome night-sky iOS style: near-black canvas dusted with procedural stars and a faint milky haze, a grayscale cratered moon drawn in Canvas with a soft terminator, and one ultra-thin percentage that carries the whole screen. Navigation is plain words in the corners, not bars. The only solid object is a warm moonlight-white slab button. No hue anywhere."
colors:
  primary: "#FFFFFF"
  accent: "#F4F1EA"
  dark:
    canvas: "#040406"
    panel: "#FFFFFF17"
    hairline: "#FFFFFF21"
    ink: "#FFFFFF"
    secondary: "#FFFFFF94"
    tertiary: "#FFFFFF57"
    moonlight: "#F4F1EA"
    on-moonlight: "#000000"
    regolith-light: "#E6E6E6"
    regolith-mid: "#CCCCCC"
    regolith-edge: "#A8A8A8"
    umbra: "#030304"
    star-warm: "#FFE6D1"
    star-cool: "#D6E6FF"
    bar-idle: "#FFFFFF42"
typography:
  figure: { fontFamily: SF Pro, fontSize: 104px, fontWeight: 100, lineHeight: 1.0, letterSpacing: -3px }
  figure-compact: { fontFamily: SF Pro, fontSize: 84px, fontWeight: 100, lineHeight: 1.0, letterSpacing: -2.4px }
  display: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 100, lineHeight: 1.05, letterSpacing: -1.2px }
  stat: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 300, lineHeight: 1.1 }
  row-title: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 400, lineHeight: 1.2 }
  phase: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.2 }
  corner: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  micro: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.0 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  wordmark: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 5px }
rounded:
  panel: 14px
  button: 14px
  bar: 9999px
  moon: 9999px
spacing:
  margin: 22px
  chrome-height: 44px
  panel-height: 66px
  button-height: 58px
  row-height: 74px
  kv-row-height: 43px
  panel-gap: 12px
  section-gap: 24px
---

# Design System: Umbra Almanac (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Umbra Almanac is what you see when you step outside and let your eyes adjust. The canvas is a near-black (`#040406`) with a procedural star field on top: several hundred sub-point dust specks, a few hundred brighter stars with a cubic brightness falloff, and a diagonal band of heavily blurred white blotches that reads as the Milky Way.

The signature is the pairing of **a photographic-feeling grayscale moon** and **one ultra-thin number**. The moon is drawn, not imported: a regolith gradient, blurred dark maria, ~170 small craters with a lit lip, limb darkening, then a soft terminator shadow that leaves a trace of earthshine. Beneath or beside it sits the illumination percentage in SF Pro Thin at 84–104pt — huge, weightless, centred. Everything else is small, regular-weight, and quiet.

Chrome is reduced to **words in the corners**: a location top-left, an action top-right, three section names along the bottom. There are no bars, tabs, icons or badges. The single solid object on any screen is a **moonlight slab** — a warm white (`#F4F1EA`) rounded rectangle with black label.

**Key Characteristics:**
- Near-black canvas `#040406` with procedural stars and a blurred milky haze; no gradient colour, no blue "space" tint
- Fully monochrome: white at 100 / 58 / 34 % opacity is the whole text palette
- Canvas-drawn cratered moon with soft terminator and faint earthshine; a wide halo scaled by illumination
- One thin figure per screen (SF Pro Thin 84–104pt, tracking −2.4 to −3)
- Centred two-column countdown: dim right-aligned key, bright left-aligned value
- Corner-word navigation (17pt regular, tertiary; active = full white)
- Moonlight slab button: `#F4F1EA`, 58pt tall, 14pt radius, black semibold label

## 2. Color Palette & Roles

### Sky
- **Canvas** `#040406`: the only background. A top/bottom black scrim (35 % → 0 → 55 %) keeps corner words legible over stars.
- **Star white** `#FFFFFF` at 10–100 % opacity; roughly one in eight stars takes **warm** `#FFE6D1` or **cool** `#D6E6FF` — the only hint of temperature, never used in UI.

### Moon
- **Regolith** `#E6E6E6 → #CCCCCC → #A8A8A8` radial, centred toward the lit limb.
- **Maria** black 16–34 %, blurred 5.5 % of radius.
- **Umbra** `#030304` at 92 % over the unlit side, blurred 3.5 % of radius so the terminator is soft.

### Text & UI
- **Ink** `#FFFFFF`: figures, titles, values, active corner word.
- **Secondary** white 58 %: dates, subtitles, units.
- **Tertiary** white 34 %: keys, eyebrows, idle corner words, axis labels.
- **Panel** white 9 %: week strip, info slab, toggle slab.
- **Hairline** white 13 %, 0.5pt.
- **Moonlight** `#F4F1EA`: slab button, "tonight" dot on charts, today's bar, toggle track. Label on it is pure black.

There is no semantic colour. Emphasis is opacity and weight only. Contrast: Ink on Canvas 20.6:1; Secondary ≈ 7.9:1; Tertiary ≈ 3.6:1 (metadata only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 104pt | Thin | −3 | Cover illumination percentage |
| Figure compact | SF Pro | 84pt | Thin | −2.4 | Lunation screen percentage |
| Display | SF Pro | 50–54pt | Thin | −1.2 | Month name, event title |
| Stat | SF Pro | 27pt | Light | 0 | Stat grid numerals, unit in 14 secondary |
| Row title | SF Pro | 19pt | Regular | 0 | Event names |
| Phase | SF Pro | 17–18pt | Regular | 0 | Phase name above the figure |
| Corner | SF Pro | 17pt | Regular | 0 | Corner-word navigation |
| Body | SF Pro | 16pt | Regular | 0 | Key–value rows, subtitles |
| Meta | SF Pro | 13–14pt | Regular | 0 | Dates, notes, labels |
| Button | SF Pro | 18pt | Semibold | 0 | Slab label |

Principles: thin is reserved for things 50pt and larger; below that everything is regular so it survives on black. Semibold appears exactly once — on the slab. Sentence case throughout; the tracked wordmark is the single all-caps element. All numerals in rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Moon**: square Canvas; disc radius is 70 % of the half-frame when the halo is on, 96 % for glyphs. Hero moons run 280–365pt in diameter. Glyph moons (18–40pt) drop craters and grain, keep maria and terminator, and gain a 0.5pt white 22 % rim so a new moon is still visible.
- **Countdown pair**: two rows, 96pt key column right-aligned in tertiary, 10pt gutter, 96pt value column left-aligned in white.
- **Panel**: white 9 %, 14pt radius, 66pt tall for single-row slabs, 20–22pt horizontal padding. Never bordered, never shadowed.
- **Moonlight slab**: full width, 58pt, 14pt radius. One per screen at most, always the lowest element above the footer.
- **Toggle**: 51×31 moonlight capsule with a 25pt black knob — monochrome, no green.
- **Event row**: 74pt; 40pt glyph moon, 16pt gap, title / date / note stack, countdown right in Light 17. Hairlines start at the text edge (56pt inset).

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; sky and hero moon ignore it and the safe area.
- Cover and detail are bottom-weighted: moon owns the top half, text and actions stack upward from the home indicator.
- The cover moon is a 460pt canvas (322pt disc) laid in as an overlay, so its halo can bleed past the screen without widening the layout; the disc must end at least 20pt above the phase label — text never sits on the moon.
- Event notes are one line and must fit without truncation (keep them under ~36 characters).
- One hero moon, one thin figure, one slab — never two of any on a screen.

## 6. Data, Media & Interactive States

- **Lunation curve**: `(1 − cos 2πx) / 2` across the frame. Elapsed part is a 1.6pt white stroke with a white 20 % → 0 % fill; the remainder is a 1.2pt white 30 % dashed stroke (2 on / 5 off). Three hairline gridlines at 0 / 50 / 100 %.
- **Tonight marker**: 8pt moonlight dot in an 18pt white 16 % halo with a 0.5pt drop line.
- **Bars**: 6pt capsules, max 58pt tall; tonight is moonlight, others white 26 %. Value above, weekday below.
- **Stat grid**: 2 × 2, hairlines between rows only; label 14 tertiary over Light 27 value + 14 secondary unit.
- **Selected night**: white text, medium-weight date, 4pt moonlight dot below — no fill, no ring.

## 7. Do's & Don'ts

**Do**
- Draw the moon and stars in Canvas with a seeded generator so every render is identical.
- Use opacity steps (100 / 58 / 34) for all hierarchy.

**Don't**
- Don't introduce any hue: no blue sky tint, no gold moon, no green toggles, no red alerts.
- Don't use tab bars, nav bars, SF Symbol icons or badges — navigation is words.
- Don't set anything smaller than 50pt in Thin; it disappears on black.
- Don't outline or shadow panels.
- Don't put a second solid white element on a screen that already has a slab.
