---
version: alpha
name: Mango Shutter
description: "A sunny, camera-first iOS style: one saturated mango-yellow panel held inside a dark cocoa bezel, heavy SF Rounded type in near-black, solid ink capsules for every action, a white pill for the target language, cream cards for content, tilted white-rimmed 'photos' covered in dark translation labels, and small handwritten notes with curly arrows that talk to the traveller like a friend."
colors:
  primary: "#0C0A06"
  accent: "#FFB422"
  light:
    canvas: "#FFB422"
    canvas-deep: "#F59B0A"
    bezel: "#3A2607"
    surface: "#FFF2C6"
    surface-deep: "#FBE3A0"
    sheet: "#FFFBEF"
    white: "#FFFFFF"
    ink: "#0C0A06"
    cocoa: "#3A2607"
    cocoa-soft: "#7A5410"
    sticker: "#F0522B"
    board: "#242B31"
    board-deep: "#12171B"
    label: "#000000C7"
  dark:
    canvas: "#C98408"
    canvas-deep: "#A86A04"
    bezel: "#140C02"
    surface: "#3A2A0C"
    surface-deep: "#4A3610"
    sheet: "#221806"
    white: "#FFF6DC"
    ink: "#FFF6DC"
    cocoa: "#FFE2A0"
    cocoa-soft: "#D9A94C"
    sticker: "#F0522B"
    board: "#1B2126"
    board-deep: "#0B0F12"
    label: "#000000D9"
typography:
  figure: { fontFamily: SF Pro Rounded, fontSize: 76px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  display: { fontFamily: SF Pro Rounded, fontSize: 35px, fontWeight: 800, lineHeight: 1.08, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.1 }
  sheet-title: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 800, lineHeight: 1.15 }
  subtitle: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 800, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 800, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 800, lineHeight: 1.0 }
  label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.0 }
  original: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 700, lineHeight: 1.2 }
  note: { fontFamily: Noteworthy, fontSize: 15px, fontWeight: 700, lineHeight: 1.15 }
rounded:
  panel: 34px
  sheet: 30px
  card: 24px
  photo: 26px
  thumb: 14px
  label: 8px
  pill: 9999px
spacing:
  bezel: 8px
  margin: 16px
  cover-margin: 22px
  card-padding: 16px
  card-gap: 10px
  chip-gap: 8px
  button-height: 58px
  pill-height: 34px
  shutter: 78px
---

# Design System: Mango Shutter (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark column is a derived fallback. Framed screens request the light (white) status bar so the clock and icons stay legible on the cocoa bezel; the edge-to-edge cover keeps the dark one. Content itself always uses the light palette.

## 1. Visual Theme & Atmosphere

Mango Shutter looks like a toy camera filled with juice. Working screens are a single **mango-yellow panel** (`#FFB422` fading to `#F59B0A` at the bottom) with a 34pt continuous radius, held 8pt inside a **dark cocoa bezel** (`#3A2607`) that fills the rest of the display. The bezel turns the phone into the viewfinder body, and a small ink capsule docked in the bezel under the panel carries the one persistent action. The cover is the exception: yellow runs edge to edge, with a field of soft white plus signs fading out below the status bar.

Everything on the yellow is **near-black, heavy and round**. Headlines are SF Rounded at weight 800, buttons are solid ink capsules with white labels, and the only white object in the chrome is the target-language pill. Content sits on **cream cards** (`#FFF2C6`) with no border and no shadow, since cream on mango separates on its own.

Two things give the system its personality. **Photos are physical**: scanned material appears as a tilted card with a 4pt white rim, and translations sit on top as dark semi-transparent labels, right-aligned and staggered, with the key item in a mango label. **Handwritten notes** in cocoa, each with a curly arrow and a slight rotation, say the friendly thing the interface would otherwise put in a tooltip.

**Key Characteristics:**
- Mango panel `#FFB422 → #F59B0A`, 34pt radius, inside an 8pt cocoa `#3A2607` bezel
- SF Rounded 700–900 everywhere; near-black `#0C0A06` on yellow, never grey
- Solid ink capsules for actions (58pt primary, 30pt bezel dock); white capsule only for the language pill
- Tilted photo cards (±4–9°), 4pt white rim, dark label chips at 78% black, one mango label
- Labels never get crossed by doodles or clipped by the card: chalk doodles sit in the free top-left corner, and handwritten notes ride outside the photo edge
- White plus-sign pattern (3.5pt round strokes, 26pt grid, 22% opacity) on the cover only

## 2. Color Palette & Roles

### Canvas & body
- **Mango** `#FFB422`: panel top, primary bars, icon discs on dark tiles, the highlighted label.
- **Mango Deep** `#F59B0A`: panel bottom; the capture dock darkens further to `#B8700A` at 75%.
- **Cocoa Bezel** `#3A2607`: screen background outside the panel, handwritten notes, quiet text on yellow.

### Ink & text
- **Ink** `#0C0A06`: headlines, button fills, peak bar, progress fills, the dark stat tile.
- **Cocoa Soft** `#7A5410`: original-language text, captions and axis labels on cream.

### Surfaces
- **Cream** `#FFF2C6`: cards and unselected chips (chips at 75% opacity).
- **Cream Deep** `#FBE3A0`: progress tracks, row dividers, small rate tags.

### Accent discipline
- **Sticker** `#F0522B` appears once in the whole app, on the offer badge. It is never a button, bar or text colour.

Contrast: Ink on Mango 11.4:1; Cocoa on Mango 8.0:1; Cocoa Soft on Cream 5.6:1; white on Ink 19.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Figure | SF Rounded | 76pt | 900 | The one hero number on stats |
| Display | SF Rounded | 35pt | 800 | Cover headline, two lines |
| Title | SF Rounded | 32pt | 800 | Screen title on the panel |
| Button | SF Rounded | 19pt | 800 | Ink capsule label |
| Row Title | SF Rounded | 16.5pt | 800 | The translation, always the loudest line in a row |
| Label | SF Rounded | 13–15pt | 700 | Translation labels over photos |
| Original | SF Rounded | 12.5–13pt | 700 | Source-language text above its translation |
| Note | Noteworthy Bold | 13–16pt | 700 | Handwritten asides only |

Principles: the translation always outranks the original, which is smaller, cocoa-soft and placed above. Title Case for headlines and buttons; sentence case for subtitles and notes. Nothing below weight 600. All numerals in rows and charts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Framed panel**: cocoa background ignoring safe area; panel inset 8pt per side, 34pt radius, clipped. Below it, a centred 30pt ink capsule with a 12pt glyph and 14pt label.
- **Ink button**: full-width capsule, 58pt tall, `#0C0A06`, white 19pt label. No gradient, no shadow.
- **Language pill**: white capsule, 34pt tall, 14pt horizontal padding, ink 17pt label. Top-right on every working screen, optionally preceded by the source language and a small arrow in cocoa.
- **Scan card**: cream, 22pt radius, 11pt vertical padding. A 62pt tinted thumbnail tilted ±3–4° with chalk scribbles and a 26pt mango category disc on its corner; then original, translation (two lines max) and place.
- **Photo card**: slate gradient, 22–26pt radius, 4pt white rim, shadow `cocoa 35% / r18–22 / y10–14`. Labels are 8pt-radius rectangles at black 78%, white 13pt text, right-aligned with 7pt gaps.

## 5. Layout, Spacing & Rhythm

- Panel content margin 16pt; cover margin 22pt; card padding 16pt; card gap 10pt.
- Top row (ghost circle and pill) sits 14pt below the panel edge; the title block follows 16pt lower.
- The detail sheet runs flush to the panel's bottom and side edges, so the yellow shows only around the photo.

## 6. Data, Media & Interactive States

- **Bars**: mango columns on cream with a 10pt continuous radius and 10pt gaps. The peak day is ink, and its value sits in an ink capsule with white text. Other values are plain cocoa-soft numerals above the bar. No gridlines or axes.
- **Progress rows**: 10pt capsule track in Cream Deep with an ink fill scaled to the largest row; glyph and label left, monospaced count right.
- **Prices**: local currency in ink 16pt 800, the converted value beneath as `≈ $4.53` in cocoa soft. The rate lives in a Cream Deep tag in the sheet header.
- **Pressed**: capsules scale to 0.97; the shutter's inner ring thickens from 3pt to 5pt. **Disabled**: 40% opacity on the same fill.

## 7. Do's & Don'ts

**Do**
- Keep the yellow fully saturated and let it fill the panel; it is the brand.
- Use ink capsules for every action and keep white for the language pill and shutter.
- Tilt every photo and give it the white rim.
- Put the translation in the heavy line and the original in the small line above it.

**Don't**
- Don't add borders or shadows to cream cards.
- Don't use grey text on yellow; use cocoa at reduced opacity.
- Don't use the sticker red-orange for anything except the single offer badge.
- Don't use the handwritten face for data, labels or buttons.
