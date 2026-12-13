---
version: alpha
name: Tungsten Frame
description: "A pocket-compact camera style for iOS: pure black body, a one-point viewfinder rectangle with four centre ticks, grey capsules that hold a bold value over a tiny unit, and a rounded-square dial module in the corner. One tungsten yellow marks whatever is live — the mode, the flash, the PRO chip, the needle. Copy is lowercase and friendly; readouts are monospaced."
colors:
  primary: "#FFFFFF"
  accent: "#FFD426"
  dark:
    canvas: "#000000"
    surface: "#151516"
    module: "#1F1F21"
    capsule: "#2E2E30"
    well: "#3D3D40"
    hairline: "#FFFFFF1F"
    frame: "#FFFFFF6B"
    ink: "#FFFFFF"
    text: "#E9E9EB"
    secondary: "#9A9AA0"
    tertiary: "#5E5E63"
    tungsten: "#FFD426"
    tungsten-ink: "#1A1500"
typography:
  display: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.2px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.7px }
  capsule-value: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  capsule-unit: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
  hint-title: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 700, lineHeight: 1.25 }
  mode: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
  section: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.1px }
  readout: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
  tag: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tag: 5px
  chip: 9px
  thumb: 14px
  tile: 18px
  hint: 20px
  hero: 22px
  card: 26px
  dial-module: 28px
  capsule: 9999px
spacing:
  margin: 18px
  card-padding: 18px
  card-gap: 12px
  tile-gap: 10px
  section-gap: 26px
  capsule-height: 46px
  shutter: 80px
  dial-module: 94px
  dock-height: 54px
---

# Design System: Tungsten Frame (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. 

## 1. Visual Theme & Atmosphere

Tungsten Frame behaves like the back of a small metal compact camera held in a dark room. The canvas is true black (`#000000`) so the hardware edge and the interface merge; the only light comes from the picture and from the controls.

The signature is a pair of objects. First, **the tick frame**: a 1pt rectangle at 42% white with four 5pt ticks pointing inward from the middle of each side. It floats inside the live picture on the viewfinder, and it returns on the hero tile and on the opened frame, so every photograph is seen "through the finder". Second, **the dial module**: a 94pt rounded square (`#1F1F21`, 28pt continuous radius) at bottom-right that packs a white-balance arc, a stubby needle, a flash bolt with a mode badge and a solid yellow PRO chip. It reads as a physical control cluster, not a button.

Yellow (`#FFD426`, a tungsten bulb rather than a lemon) means *live*. The selected mode with its underline, the flash, the PRO chip, the busiest day, the median exposure needle. If nothing on a screen is active, nothing is yellow.

**Key Characteristics:**
- True black canvas; cards are `#151516` with a 0.5pt 12% white hairline, never a shadow
- Tick frame: 1pt rectangle + four inward centre ticks, drawn over every hero photograph
- Value capsules: bold 17pt value stacked over a 10.5pt unit, 46pt tall, `#2E2E30`
- Dial module: 94pt rounded square with needle, bolt and PRO chip
- One accent, tungsten yellow, always paired with near-black ink `#1A1500` when filled

## 2. Color Palette & Roles

### Body
- **Canvas** `#000000` — every screen background, and the space around the picture.
- **Surface** `#151516` — stat cards, list rows.
- **Module** `#1F1F21` — dial module, hint bubble, empty bar tracks.
- **Capsule** `#2E2E30` — value capsules, round glyph buttons, filter chips, dock.

### Ink
- **Ink** `#FFFFFF` — headlines, capsule values, tool glyphs, shutter ring.
- **Text** `#E9E9EB` — hint body, row labels.
- **Secondary** `#9A9AA0` — units, section labels, sublines.
- **Tertiary** `#5E5E63` — unselected modes, dates, disabled marks.

### Accent discipline
- **Tungsten** `#FFD426` — live state. Used as text/glyph colour on black, or as a solid fill carrying **Tungsten ink** `#1A1500`.
- At most three yellow elements on a content screen, and only one of them may be a filled pill.
- No red, green or blue anywhere in chrome. Colour belongs to the photographs.

Contrast: Ink on Canvas 21:1; Secondary on Surface 6.6:1; Tungsten ink on Tungsten 13.6:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 40pt | 800 | −1.2 | Lowercase screen title |
| Figure | SF Pro | 54pt | 800 | −2.0 | Lead stat numeral |
| Title | SF Pro | 28pt | 800 | −0.7 | Opened frame name |
| Capsule value | SF Pro | 17pt | 700 | 0 | `1x`, `−1.2`, `ƒ1.8` |
| Capsule unit | SF Pro | 10.5pt | 600 | 0 | `24mm`, `● EV` |
| Hint | SF Pro | 14.5 / 13.5pt | 700 / 400 | 0 | Single-row coaching pill: bold lead + regular tail |
| Mode | SF Pro | 13.5pt | 700 | +1.2 | `PHOTO` `VIDEO` capitals |
| Section | SF Pro | 13pt | 700 | +1.1 | Card eyebrows in capitals |
| Readout | SF Mono | 11–12pt | 500–700 | 0 | Exposure strings, dates, deltas |
| Tag | SF Mono | 10.5pt | 700 | 0 | Frame numbers |

Principles: sentences are lowercase, instruments are capitals. Numbers always use monospaced digits. Use the true minus sign `−` for exposure.

## 4. Component & Surface Craft

- **Tick frame**: 1pt stroke, Frame colour, square corners, four 5pt ticks at side midpoints. Inset 70–96pt horizontally so it is clearly narrower than the picture. Never filled, never rounded.
- **Value capsule**: full capsule, 46pt tall, min width 60pt + 10pt side padding; value over unit with a 1pt gap. A secondary option sits as a 30pt Well circle inside the same capsule.
- **Hint pill**: Module fill at 94%, 40pt-tall capsule, 16pt side padding; yellow bolt, bold lowercase lead, regular tail on the same line. Kept to one row so it never covers the subject. No border, no tail.
- **Bottom fade**: 132pt black gradient under the dock and the detail action bar, so scrolled content dissolves instead of colliding with floating controls.
- **Dial module**: 94pt, 28pt continuous radius, 1pt white 7% edge. Top half: sun (yellow), half-circle, snowflake (tertiary) on an arc with a rounded needle rotated −42°. Bottom half: bolt with a 12pt yellow mode badge, and a 30pt PRO chip (8pt radius).
- **Shutter**: 80pt ring with 3.5pt white stroke around a 66pt `#1A1A1C` core. No yellow on the shutter.
- **Photo tile**: 18pt radius (hero 22pt), frame-number tag top-left on 55% black, caption below the tile in bold 14.5 + mono readout. The hero keeps a single caption row inside the photo (bold 18 title + mono EXIF over a bottom scrim) with place and time as a mono tag top-right; its tick frame is inset 44pt/46pt so it clears the tags and the caption.
- **Card**: Surface, 26pt continuous radius, 0.5pt hairline, 18pt padding, capital eyebrow with a mono trailing note.
- **Dock**: floating capsule, 5pt inner padding, 44pt items; selected = yellow pill with glyph + lowercase label, others glyph only.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; cards 12pt apart; photo tiles 10pt apart; section breaks 26pt.
- Viewfinder: the picture bleeds under the status bar and stops above the tool row; everything below it sits on black. Control order from the picture down is fixed: capsule row, seven-glyph tool row, mode row, shutter row — 18–20pt between rows.
- Content screens open with a 40pt lowercase title and a 42pt round button on the right, then scroll under the dock; keep 120pt bottom inset.

## 6. Data, Media & Interactive States

- **Week bars**: 26pt columns, 7pt radius, Well fill; the peak day is yellow with a yellow count above. Counts sit over every bar in mono 10.5.
- **Exposure dial**: a half circle of 19 third-stop ticks whose length encodes how often that stop was used; ticks within half a stop of the median turn yellow, and a 4pt yellow needle points to it. The numeral sits inside the arc with `● EV` beneath.
- **Tick scale**: 25 vertical ticks replace sliders; passed ticks 55% white, upcoming 20%, the current tick full height in yellow.
- **Selected**: yellow fill + dark ink. **Unavailable**: glyph drops to Secondary. **Pressed**: scale 0.96, no colour change.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let the picture be the only colour.
- Draw the tick frame over any photograph shown larger than half the screen.
- Stack value over unit inside one capsule instead of labelling beside it.
- Write guidance in lowercase, in two short lines, starting with a verb.

**Don't**
- Don't introduce a second accent, and don't tint glyphs yellow unless that control is on.
- Don't put shadows, glass blur or gradients on chrome; depth comes from grey steps.
- Don't use system `List`, large navigation bars or tab bars with labels under every icon.
- Don't make the shutter yellow — it stays white so the accent keeps meaning "live setting".
