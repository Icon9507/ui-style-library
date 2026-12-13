---
version: alpha
name: Pocket Flash
description: "A toy-camera film app on a pure black stage: true-black canvas, white SF type in heavy weights, rounded numerals for anything a camera would print, and exactly one flame-orange accent that owns the wordmark, the Pro badge and the primary button. The only colourful things on screen are the hand-drawn plastic cameras and the grainy photographs they make."
colors:
  primary: "#FFFFFF"
  accent: "#FF3D00"
  dark:
    canvas: "#000000"
    surface: "#0E0E0E"
    raised: "#1C1C1C"
    control-on: "#333333"
    hairline: "#2A2A2A"
    ink: "#FFFFFF"
    secondary: "#9A9A9A"
    tertiary: "#5A5A5A"
    flame: "#FF3D00"
    flame-ink: "#000000"
    date-stamp: "#FF8A1F"
    cam-red: "#E5352B"
    cam-yellow: "#FFC61A"
    cam-pink: "#F29CB7"
    cam-ice: "#A9CBEA"
    cam-noir: "#2B2B2D"
    cam-cream: "#F4EFE3"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 62px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 76px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -3px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  headline: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.35 }
  counter: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 800, lineHeight: 1.0 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 800, lineHeight: 1.0 }
  axis: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  edge-mark: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  date-stamp: { fontFamily: SF Mono, fontSize: 17px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  thumb: 9px
  tile: 20px
  button: 20px
  card: 22px
  finder: 30px
  dock: 39px
  pill: 9999px
  shutter: 9999px
spacing:
  margin: 22px
  card-margin: 20px
  card-padding: 16px
  card-gap: 12px
  section-gap: 30px
  button-height: 62px
  pill-height: 28px
  control-size: 44px
  shutter-size: 82px
  dock-height: 78px
---

# Design System: Pocket Flash (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Pocket Flash looks like the inside of a camera bag at night. The canvas is **true black** (`#000000`) — not charcoal, not a gradient — so the OLED edge of the phone disappears and the UI feels like a camera body rather than an app. On that black sit three kinds of thing only: white type, a handful of near-black surfaces separated by a 1pt `#2A2A2A` hairline, and **objects with real colour**: little plastic cameras and the photographs they take.

The signature move is the **toy camera as product icon**. Each film look is a drawn disposable camera — chunky rounded body, a contrasting band, an oversized black lens with a blue glint, a silver flash window, a crooked sticker. They are the only place saturated red, yellow, pink and ice blue are allowed; lined up on a shelf that bleeds off both screen edges, they turn the black into a shop window.

Everything else is disciplined by **one accent**: flame orange `#FF3D00`. It is the wordmark, the `Pro` capsule, the single primary button (always with **black** text, never white), the peak bar in a chart and the roll currently in the camera. Photographs carry visible grain and, in the viewfinder, an orange light leak and a glowing LED date stamp — the app's nostalgia lives in the pictures, never in the chrome.

**Key Characteristics:**
- True black canvas; `#0E0E0E` surfaces with a 1pt `#2A2A2A` hairline, no shadows on chrome
- One accent, flame `#FF3D00`, always with black labels on top
- Hand-drawn plastic cameras as the only multi-colour objects
- Heavy white SF Pro for words; SF Pro Rounded heavy for numerals
- White 82pt shutter disc with a black bolt glyph
- Grainy drawn photographs, mono film-edge marks, an orange LED date stamp

## 2. Color Palette & Roles

### Stage
- **Canvas** `#000000` — every screen background.
- **Surface** `#0E0E0E` — roll cards, stat tiles, the bottom dock.
- **Raised** `#1C1C1C` — selected dock item, progress tracks.
- **Control-on** `#333333` — the 44pt disc behind the active capture control.
- **Hairline** `#2A2A2A` (1pt) — card borders, the chart baseline, row separators, idle page dots.

### Type
- **Ink** `#FFFFFF` — titles, values, icons, default chart bars.
- **Secondary** `#9A9A9A` — descriptions, units, tile labels.
- **Tertiary** `#5A5A5A` — denominators (`/ 27`), axis letters, inactive dock labels.

### Accent discipline
- **Flame** `#FF3D00` — wordmark, `Pro` capsule, primary button, the selected page dot, the peak month bar and its label, the leading camera's bar, the border of the roll in progress, the delta line under a headline figure.
- **Flame-ink** `#000000` — any text or glyph placed on Flame.
- **Date stamp** `#FF8A1F` with a Flame glow (radius 5) — only on photographs.
- Camera plastics (red, yellow, pink, ice, noir, cream) are illustration colours; they never tint text, buttons or charts.

Contrast: Ink on Canvas 21:1; black on Flame 6.1:1; Secondary on Surface 6.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 62pt | 900 | −2.5 | Lowercase `pocket` + bolt disc, cover only |
| Figure | SF Pro Rounded | 76pt | 900 | −3 | The one headline number on stats |
| Title | SF Pro | 34pt | 700 | −0.8 | Screen titles |
| Headline | SF Pro | 22pt | 700 | 0 | Selected camera name, `Welcome` |
| Section | SF Pro | 20pt | 700 | 0 | Group heads |
| Button | SF Pro | 18pt | 700 | 0 | Primary button, black on Flame |
| Body | SF Pro | 14pt | 500 | 0 | Descriptions in Secondary |
| Counter | SF Pro Rounded | 20pt | 800 | 0 | Frame counter under the viewfinder |
| Pill | SF Pro Rounded | 14pt / 10.5pt | 800 / 700 | 0 | `RAW` + small `12` |
| Edge mark | SF Mono | 11pt | 700 | 0 | Film-edge strip, `FLASH READY` |
| Date stamp | SF Mono | 17pt | 800 | 0 | Burned-in date on a photo |

Principles: words are plain SF, numbers are Rounded, machine text is Mono. Leading-aligned except the cover and the selected-camera caption.

## 4. Component & Surface Craft

- **Toy camera**: drawn on a 100×66 unit grid. Body 100×58 with 9u radius; a 22u contrast band; viewfinder hump with a black window; trim-colour shutter capsule; silver flash window; lens = 40u ring, 32u black barrel, 19u navy glass, 4u white glint; optional sticker capsule rotated −9°. Scales from 50pt (rows) to 138pt (shelf hero).
- **Camera shelf**: five cameras in one row, 20pt gaps, the selected one 138pt wide and the rest 96pt, the row centred and clipped so the outer cameras are cut by the screen edge (the row is an overlay on a screen-width strip, so it never widens the page). A 10% white radial glow sits behind the hero. Capsule page dots below; the selected dot stretches to 16pt in Flame.
- **Primary button**: Flame, 62pt tall, 20pt continuous radius, black 18pt bold label, 22pt side margins. One per screen at most.
- **Pills**: 28pt capsules. Outlined = black 35% fill + 1pt white 22% stroke. `Pro` = solid Flame with black heavy rounded text.
- **Roll card**: Surface, 22pt radius, 1pt hairline, 16pt padding. Title + camera/date on the left, `27 / 27` rounded counter on the right, then four 62pt-tall thumbnails with 9pt radius and 6pt gaps. A roll still in the camera gets a 1.5pt Flame border, a Flame count, and its unshot frames dimmed to 22%.
- **Viewfinder**: full-width minus 10pt margins, 486pt tall, 30pt radius. White corner brackets inset 18pt, a small centre cross, a `FLASH READY` mono capsule at the top, round zoom chips bottom-left (selected = white disc, black text) and the date stamp bottom-right, both tucked 10pt inside the brackets so nothing crosses a corner mark.
- **Shutter row**: last-shot thumbnail in a hairline frame (left), 82pt white shutter with a 96pt 25%-white ring (centre), the loaded camera at 74pt (right).
- **Bottom dock**: floating Surface capsule, 78pt tall, 20pt margins, hairline. Two labelled items with a white 62pt shutter disc between them; the selected item sits in a Raised capsule.

## 5. Layout, Spacing & Rhythm

- Text margin 22pt; cards and dock use 20pt; the viewfinder uses 10pt so the picture dominates.
- Top chrome is a single 28pt row of pills and an ellipsis, 10pt below the safe area. No navigation bar, no large-title bar.
- Title sits 18pt below the chrome; sections are separated by 28–30pt; cards by 12pt; tiles by 10pt.
- The cover is a full-bleed photograph: edge marks at the top, the wordmark at roughly 40% height, copy and button stacked at the bottom over a black fade.

## 6. Data, Media & Interactive States

- **Bars**: twelve monthly columns, 7pt gaps, 6pt continuous radius, white by default. The peak month is Flame with its value above it in Flame rounded 11pt; the month still in progress is Hairline grey. A 1pt hairline baseline, month initials beneath in Tertiary (peak month in Ink).
- **Camera breakdown**: 50pt camera, name, right-aligned count, and a 5pt capsule bar on a Raised track. Only the leader is Flame; the rest are white. Separators start at the text edge.
- **Photographs**: always drawn with grain (1pt specks at ~9% opacity); the date stamp appears only at viewfinder size.
- **Selection**: white fill with black text (range picker, zoom chip) or a Raised capsule (dock). Flame is never used as a generic selected state.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let cameras and photos supply all the colour.
- Put black text on Flame, every time.
- Use rounded heavy numerals for counts, frames and anything a camera would display.
- Give every photograph grain.

**Don't**
- Don't introduce a second accent, or use green/red for good/bad deltas.
- Don't put white text on Flame or use Flame for body copy.
- Don't draw cameras with gradients, gloss or realism — flat plastic only.
- Don't add shadows, blur or glass to chrome; hairlines only.
- Don't use system `List`/`Form` styles, navigation bars or tab bars.
- Don't show more than one Flame button per screen.
