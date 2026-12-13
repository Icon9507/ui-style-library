---
version: alpha
name: Mint Aperture
description: "A dark instrument-panel iOS style for camera and media tools: near-black canvas, charcoal panels with a one-point white hairline, wide-tracked all-caps labels that read like engraved dial markings, monospaced exposure numerals, mint-green rounded-square checkboxes as the only saturated colour, and a single silver-white key for the primary action."
colors:
  primary: "#EBEBE9"
  accent: "#62E6A4"
  dark:
    canvas: "#0D0D0D"
    panel-top: "#222322"
    panel-bottom: "#191A19"
    well: "#141514"
    hairline: "#FFFFFF17"
    ink: "#F3F3F1"
    secondary: "#929390"
    tertiary: "#5C5D5A"
    mint: "#62E6A4"
    mint-deep: "#3FC583"
    plate: "#EBEBE9"
    plate-ink: "#0D0D0D"
    bar-idle: "#3A3B39"
    box-idle: "#6A6B68"
    amber: "#F2B755"
typography:
  display: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 600, lineHeight: 1.1, letterSpacing: 5px }
  title: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 3.4px }
  label: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 2.6px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 2.4px }
  micro: { fontFamily: SF Pro, fontSize: 9px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.6px }
  figure: { fontFamily: SF Mono, fontSize: 50px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -2px }
  readout: { fontFamily: SF Mono, fontSize: 15px, fontWeight: 500, lineHeight: 1.2 }
  exif: { fontFamily: SF Mono, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.3 }
  body: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.35 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  footnote: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  badge: 4px
  checkbox: 7px
  chip: 7px
  key: 8px
  cell: 10px
  photo: 14px
  panel: 16px
spacing:
  margin: 20px
  cover-margin: 40px
  panel-padding: 18px
  panel-gap: 12px
  check-row-gap: 30px
  check-gutter: 22px
  key-height: 46px
  tab-height: 62px
---

# Design System: Mint Aperture (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The sample product is **Argent**, a fictional manual camera.

## 1. Visual Theme & Atmosphere

Mint Aperture feels like the top plate of a well-made camera in a dim room. The canvas is near-black (`#0D0D0D`) and stays empty at the edges. Content lives on **charcoal panels**: a barely perceptible vertical gradient (`#222322` → `#191A19`), a 16pt continuous radius, and a 1pt white hairline at 9% that makes the panel read as a machined edge, not a card with a shadow.

Text behaves like engraving. Every label is **upper-case SF Pro with wide tracking** (2.4–5pt), small and evenly weighted, so a screen scans like the markings on a lens barrel. Every number that came out of the camera is **monospaced**.

Colour is rationed. **Mint** (`#62E6A4`) appears on checked boxes, the focus reticle, the current-day bar and one live readout. **Silver-white** (`#EBEBE9`) is reserved for the single primary key per screen. The only other colour on screen comes from the photographs themselves, which are drawn in `Canvas` as layered ridgelines under a low sun.

**Key Characteristics:**
- Near-black canvas `#0D0D0D`; charcoal gradient panels with 1pt `white 9%` hairline, 16pt radius, no shadow
- Wide-tracked all-caps labels (SF Pro 600–700, tracking 1.6–5pt); no mixed-case headings
- SF Mono for all exposure values, counts, times and coordinates
- Mint rounded-square checkbox: 28pt, 7pt radius, top-lit gradient, heavy white checkmark; idle state is a 2pt grey outline
- One silver key per screen: 46pt tall, 8pt radius, black 17pt semibold label
- Viewfinder language on photos: white corner brackets, mint focus reticle, thirds grid, small RAW badges

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0D0D0D`: the only background. Never lifted to grey.
- **Panel** `#222322` → `#191A19`: every grouped surface, EXIF cells, icon buttons, the tab bar.
- **Well** `#141514`: recessed tracks (segmented control base, bar tracks).
- **Hairline** `white 9%`, 1pt: panel edges and row dividers. Dividers start at the text edge.

### Text
- **Ink** `#F3F3F1`: labels, titles, readouts.
- **Secondary** `#929390`: explanatory copy, EXIF strings, eyebrow labels.
- **Tertiary** `#5C5D5A`: footnotes, axis labels, inactive tabs. Never used for anything tappable on its own.

### Accent discipline
- **Mint** `#62E6A4` (gradient to `#3FC583` on fills): checked state, focus reticle, today's bar, ring progress, one mono readout per panel, selected tab.
- **Plate** `#EBEBE9`: primary key fill, selected chip, selected segment, the peak bar. Text on it is `#0D0D0D`.
- **Amber** `#F2B755`: clipped highlights only (last histogram bins and their caption). Not a general warning colour.
- No red, no blue, no tinted panels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro caps | 30pt | 600 | +5 | Screen title (`ROLL 014`, `EXPOSURE LOG`) |
| Title | SF Pro caps | 19pt | 600 | +3.4 | Frame name on detail |
| Label | SF Pro caps | 13.5pt | 600 | +2.6 | Checkbox titles, cover headline |
| Eyebrow | SF Pro caps | 11pt | 700 | +2.4 | Panel headings in Secondary |
| Micro | SF Pro caps | 9–9.5pt | 700 | +1.6 | Axis labels, tab labels, badges |
| Figure | SF Mono | 50pt | 300 | −2 | The one large number per stats screen |
| Readout | SF Mono | 15pt | 500 | 0 | EXIF cell values |
| EXIF | SF Mono | 10.5–11.5pt | 400 | 0 | `ISO 64 · 1/500 · ƒ1.78 · 24MM` |
| Body | SF Pro | 13pt | 400 | 0 | Two-line grey explanation under a label |
| Button | SF Pro | 17pt | 600 | 0 | Silver key label, mixed case |

Principles: caps are tracked, never bold-and-tight. Mixed case is allowed in exactly two places, body explanations and the key label, which is why the key reads as the one human sentence on the panel.

## 4. Component & Surface Craft

- **Panel**: gradient fill, 16pt radius, 1pt hairline, 18pt padding. No drop shadow; depth comes from the edge.
- **Check row**: 28pt checkbox, 22pt gutter, caps label over a 13pt Secondary explanation (6pt gap). Rows are 30pt apart on the cover, 20pt inside a working panel.
- **Checkbox**: checked = mint gradient + 1pt `white 35%` inner edge + heavy white checkmark at half the box size. Unchecked = 2pt `#6A6B68` outline, transparent fill. A 20pt variant marks "kept" frames in lists.
- **Silver key**: full panel width, 46pt tall, 8pt radius, gradient `#F4F4F2` → `#DFDFDC`. One per screen, always at the bottom of its panel.
- **Chips**: 30pt tall, 7pt radius. Selected = Plate fill with black caps. Idle = 1pt `white 14%` outline with Secondary caps.
- **Badge**: 18pt tall, 4pt radius, 9.5pt bold caps. `RAW` is filled mint with black text; others are `black 45%` with a `white 28%` outline.
- **Tab bar**: floating panel, 62pt tall, 16pt radius, 20pt side margins, four glyphs in a fixed 24pt icon box (so labels share one baseline) with 9pt caps labels; selected is mint, others Tertiary. It is the only element with a shadow (`black 60% / r18 / y8`).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt. The cover panel is deliberately narrower (28pt margins) and vertically centred, with the wordmark at the top and the footnote at the bottom.
- Header stack: 11pt brand eyebrow, 22pt gap, Display title, 10pt gap, one caps metadata line.
- Panels stack with a 12pt gap; a section break with its own eyebrow gets 28pt above.
- Photos sit inside a panel with a 10pt mat, or directly on canvas with a 14pt radius and hairline.
- Scroll content keeps 110pt bottom inset under the tab bar; a Canvas fade (clear → `#0D0D0D`) sits behind the bar so rows dissolve instead of peeking out below it.

## 6. Data, Media & Interactive States

- **Photographs** are `Canvas` scenes: a three-stop sky gradient, a sun disc with a radial glow, three sine-built ridgelines, and a soft vignette. No bitmap assets.
- **Viewfinder overlay**: white corner brackets (1.5pt, 16–18pt arms) inset 14pt; thirds grid at `white 16%`, 0.5pt; mint reticle 58pt with a 4pt centre dot; mono readouts in the corners.
- **Histogram**: 56 flat bars with 1.5pt gaps, Ink rising from 35% to 100% opacity left to right, dashed quarter gridlines, last two bins in amber when clipped.
- **Bar chart**: 3pt radius columns; idle `#3A3B39`, peak Plate, today mint gradient; mono value above, micro caps day below.
- **Ring**: 5pt stroke, butt caps, mint on `#333432`, mono percentage beside it rather than inside.
- **Pressed**: panels and keys dim to 85% opacity; no scale bounce.

## 7. Do's & Don'ts

**Do**
- Track every caps label generously and keep it small; let spacing do the work of weight.
- Use the checkbox as the product's signature control for permissions, kept frames and develop options alike.
- Put all camera-originated numbers in SF Mono.
- Keep one silver key and at most a handful of mint elements per screen.

**Don't**
- Don't use title-case or sentence-case headings, or large bold display type.
- Don't add drop shadows or blur materials to panels.
- Don't tint the key mint or the checkbox silver; their roles never swap.
- Don't use system `List`, `Form` or `Toggle` styles; switches become checkboxes.
- Don't introduce red or blue for status; amber is for clipping only.
