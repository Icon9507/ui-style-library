---
version: alpha
name: Amber Pendant
description: "A lamplit, dusk-hour iOS style: every screen opens on an illustrated tungsten-warm room with a smoked-glass drum pendant glowing in it, and the interface rises from the bottom as a walnut-tinted frosted sheet with an amber bloom trapped inside. Controls are translucent white-11% tiles; the one primary action is always a solid white 16pt-radius pill with dark umber ink. Colour is never decorative — it is only ever light: cream, amber, ember."
colors:
  primary: "#FFFFFF"
  accent: "#F0B663"
  dark:
    canvas: "#140D08"
    sheet-tint: "#2A1C11"
    wall-lit: "#7A5630"
    wall-dim: "#35230F"
    field: "#FFFFFF1C"
    hairline: "#FFFFFF24"
    hairline-soft: "#FFFFFF12"
    ink: "#1E150E"
    text: "#FFFFFF"
    secondary: "#FFFFFFA3"
    tertiary: "#FFFFFF66"
    glow: "#FFDDA6"
    amber: "#F0B663"
    ember: "#D98A4B"
    candle: "#E07A3E"
    linen: "#FBE3B8"
    glass-drum: "#4A2413"
    foliage: "#33442A"
typography:
  display: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.7px }
  hero: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 600, lineHeight: 1.14, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.4px }
  wordmark: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.4px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.0 }
  tile-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  sheet: 34px
  card: 24px
  tile: 20px
  control: 16px
  tab-bar: 23px
  tab-item: 17px
  glyph: 9999px
spacing:
  margin: 20px
  sheet-padding: 24px
  tile-padding: 14px
  tile-gap: 11px
  section-gap: 24px
  pill-height: 56px
  dimmer-height: 58px
  tab-height: 62px
---

# Design System: Amber Pendant (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Amber Pendant feels like walking into a living room ten minutes after sunset, when one lamp is already on. The top of every screen is a **room, not a colour**: lamp-lit plaster walls (`#7A5630` fading to `#35230F`), a dark ceiling cove, a pleated linen curtain catching window dusk, two framed prints, a walnut sideboard. Hanging in it is the product's mascot — a **smoked-glass drum pendant** (`#4A2413`) with a cream diffuser slot and a wide halo of `#FFDDA6`.

The interface never sits *on* the room; it rises *out of the floor* as a **smoked-glass sheet**: real background blur, a walnut tint (`#2A1C11` at 62%), and — the signature — an **amber bloom trapped inside the glass**, a radial `#F0B663` glow near the top of the sheet as if the pendant were shining through it. The sheet's bottom fades to night umber (`#140D08`).

There is exactly one loud object per screen: a **solid white pill** with umber ink. Everything else is white-on-glass at 11% opacity. Type is plain SF Pro, semibold and slightly tight, white. Colour only appears where there is literally light — a lit room tile, a peak bar, a warmth swatch.

**Key Characteristics:**
- Illustrated tungsten room scene behind every screen; pendant lamp always visible
- Bottom sheet: 34pt top radius, blur + walnut tint 62% + inner amber radial bloom + 0.6pt white top-lit edge
- Glass tiles: white 11% fill, 0.6pt white 9% stroke; "lit" tiles add a top-left amber radial
- Primary action: white fill, `#1E150E` label, 56pt tall, 16pt continuous radius, soft cream glow shadow
- Secondary action: same geometry as primary, in glass
- Warm-only spectrum: `#FFF6E6` → `#FFDDA6` → `#F0B663` → `#D98A4B` → `#E07A3E`; no blue, green or red anywhere
- Floating glass tab capsule; selected tab is a white 17pt-radius block with ink glyph

## 2. Color Palette & Roles

### Night & glass
- **Umber** `#140D08` — the floor of every screen, vignette edge, sheet fade-out.
- **Walnut tint** `#2A1C11` @ 62% — over `.ultraThinMaterial` for sheets; @ 72% for the tab capsule; @ 50% for round nav glyphs.
- **Field** `white 11%` — inputs, glass pills, tiles, unlit dimmer track.
- **Hairline** `white 14%` (0.6pt) — dividers, glyph rings; `white 7%` for row separators.

### Light
- **Glow** `#FFDDA6` — lamp halo, lit icon discs, delta chip, value labels ("64%", "2700K now").
- **Amber** `#F0B663` — sheet bloom, lit-tile radial, status dot, peak bar base.
- **Ember** `#D98A4B` — the low end of every brightness gradient.

### Text
- **White** — titles, tile names, figures.
- **Secondary** `white 64%` — supporting copy, units, trailing meta.
- **Tertiary** `white 40%` — axis labels, legal copy, inactive day letters.
- **Ink** `#1E150E` — any label on white or on a Glow fill.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 33pt | 600 | −0.7 | Greeting, page title ("Energy") |
| Hero | SF Pro | 31pt | 600 | −0.6 | Cover headline, centred, 2 lines |
| Figure | SF Pro | 44pt | 600 | −1.2 | Weekly kWh; unit in 16pt 500 secondary |
| Title | SF Pro | 26pt | 600 | −0.4 | Fixture name on detail |
| Pill | SF Pro | 17pt | 500 | 0 | All buttons |
| Tile title | SF Pro | 16pt | 600 | 0 | Room names |
| Section | SF Pro | 15pt | 600 | 0 | "Scenes", "Rooms", "Brightness" |
| Body | SF Pro | 15.5pt | 400 | 0 | Cover subcopy, line spacing +2.5 |
| Caption | SF Pro | 12.5pt | 400 | 0 | Tile detail, legal |
| Tab | SF Pro | 10.5pt | 500 | 0 | Tab labels |

Principles: sentence case everywhere; the only caps are "OR" in the divider. Medium (500), not bold, on buttons — the white fill is already loud. Every number (%, K, kWh, times) uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Smoked sheet**: `UnevenRoundedRectangle` 34pt top corners, flush to the bottom edge. Layers bottom-up: ultra-thin material → walnut 62% → radial amber (22–36%, radius 260, centre top) → linear clear→umber 55% from mid to bottom → 0.6pt stroke, white 22% → 2%.
- **White pill**: 56pt × full width, 16pt continuous radius, shadow `#FFDDA6 22% / r18 / y6`. One per screen.
- **Glass pill / field**: same box in Field with a 0.6pt white 9% stroke. Leading SF Symbol at 17pt.
- **Room tile**: 20pt radius, 14pt padding. 36pt icon disc (Glow fill + amber glow when on, white 10% when off) · custom toggle 42×25 (white track / ink knob when on) · name · `4 lights · 62% · 2700K` · 4pt ember→glow level bar.
- **Dimmer**: 58pt-tall, 18pt-radius track; fill is ember→amber→cream with an amber glow and a 4×24pt ink grip at its trailing edge; `sun.min` / `sun.max` glyphs inside.
- **Warmth swatch**: 40pt radial-shaded orb; selected adds a 2pt white ring at 52pt and a stronger glow.
- **Tab capsule**: 62pt tall, 23pt radius, 20pt side margins, shadow `black 45% / r22 / y10`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20–22pt; sheet inner padding 24pt top, 20–24pt sides.
- The scene owns the top 35–50% of the screen; the sheet owns the rest. The pendant must never be covered by the sheet.
- Tile gap 11pt, section gap 24pt, label-to-content 10–12pt.
- Content above the tab capsule keeps ≥ 84pt bottom inset.
- Scene vs. text: the ceiling cove line sits at a fixed 56pt (under the status bar, above every header) and never crosses a title. The pendant cord must not run through text — the cover wordmark is leading-aligned, and the detail title sits in a 38pt smoked-glass capsule. On Home the wall behind the greeting stays quiet (no framed prints or table lamp) under a leading umber scrim (58% → clear at 64% width).

## 6. Data, Media & Interactive States

- **Bars**: 22pt wide, 7pt radius, max 96pt. Rest state = white 30%→10% vertical gradient. Exactly one highlighted bar: white→glow→amber with an amber `r14` glow and its value printed above in Glow.
- **Warmth curve**: 2.6pt round stroke, horizontal gradient cream→glow→amber→candle; area fill amber 26%→clear; dashed white 9% gridlines; "now" = 11pt white dot in a 32pt glow halo with a thin stem to the axis.
- **Delta chip**: 28pt Glow capsule, ink arrow + figure. Savings and overages share this chip — no red/green.
- **On / off**: on = amber radial in the tile, glowing disc, white toggle. Off = flat glass, secondary text, "Off" replaces values.
- **Illustration**: all imagery is Canvas-drawn vector (walls, curtain, frames, lamp); no photos, no network assets.

## 7. Do's & Don'ts

**Do**
- Keep the pendant and its halo in frame on every screen — it is the brand.
- Let glass sheets carry an inner amber bloom; flat grey translucency looks dead here.
- Use white fill for exactly one action or one selected state per group.
- Express emphasis with glow (coloured shadow, no offset) rather than borders.

**Don't**
- Don't introduce cool hues, system blue tints, or green/red status colours.
- Don't use pure black backgrounds; night is umber `#140D08`.
- Don't use system `List`/`Form`, large nav bars or default `Toggle` tint.
- Don't light more than one bar, one scene chip, or one swatch at a time.
