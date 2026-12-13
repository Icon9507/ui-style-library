---
version: alpha
name: Redline Bracket
description: "A strictly monochrome iOS utility style: paper-white canvas, flat white cards, solid black squared-off buttons, and a pitch-black viewfinder slab. Four square corner brackets frame whatever matters, and a single thin red scan line is the only colour in the whole product. Payloads are set in monospace; everything else is plain SF Pro."
colors:
  primary: "#0A0A0A"
  accent: "#E5281E"
  light:
    canvas: "#F8F8F6"
    surface: "#FFFFFF"
    slab: "#050505"
    well: "#EFEFEC"
    hairline: "#E3E3DF"
    ink: "#0A0A0A"
    text: "#1C1C1E"
    secondary: "#86868B"
    tertiary: "#B4B4B8"
    bar-idle: "#D9D9D5"
    redline: "#E5281E"
  dark:
    canvas: "#050505"
    surface: "#161616"
    slab: "#000000"
    well: "#222222"
    hairline: "#2C2C2A"
    ink: "#FFFFFF"
    text: "#EDEDEB"
    secondary: "#8E8E93"
    tertiary: "#5A5A5E"
    bar-idle: "#3A3A38"
    redline: "#FF3B30"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  nav: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.35 }
  section: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.3px }
  payload: { fontFamily: SF Mono, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tag: 4px
  chip: 9px
  button: 12px
  card: 14px
  hero-card: 18px
  slab: 30px
  icon-tile: 25%
spacing:
  margin: 20px
  slab-margin: 10px
  card-padding: 16px
  row-height: 68px
  section-gap: 24px
  button-height: 54px
  bracket-arm: 40px
  bracket-stroke: 5px
  redline-stroke: 2.5px
---

# Design System: Redline Bracket (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Redline Bracket is a tool, and it looks like one. The whole product is printed in two inks — black and paper-white — the way a barcode is. The canvas is a faintly warm off-white (`#F8F8F6`), cards are flat pure white with almost no shadow, and every primary action is a solid black rectangle with modest 12pt corners. Nothing is tinted, nothing is gradient-filled, nothing is blue.

Against that restraint sit two signature marks. The first is the **bracket**: four square-cut L-shaped corners, heavy stroke, mitred joins, drawn around whatever is currently "in frame" — the live viewfinder, the saved code on a detail page, the tiny matrix thumbnail in a summary strip. The second is the **redline**: one thin horizontal red stroke (`#E5281E`, 2.5pt) that crosses the bracket slightly wider than the frame itself. It is the laser, the "now" marker, the lock-on. It is the only colour in the app and it never appears more than once per region.

The scanner is a **black slab** — a `#050505` panel with 30pt corners, inset 10pt so the paper canvas still frames it. Controls on it are ghost glass; results surface as a white pill.

**Key Characteristics:**
- Two inks only: `#0A0A0A` on `#F8F8F6` / `#FFFFFF`; red `#E5281E` reserved for the scan line
- Square corner brackets (5pt stroke, 40pt arms, mitred) as the framing device at every scale
- Redline always overshoots the bracket by ~12pt each side; soft red glow only on dark or hero stages
- Black viewfinder slab, 30pt radius, floating on paper with 10pt margins
- Solid black buttons, 12pt radius, 54pt tall, white SF Pro 600 label — never capsules
- Monospace for every machine payload: URLs, EAN digits, passwords, symbology tags

## 2. Color Palette & Roles

### Ink
- **Ink** `#0A0A0A`: titles, primary buttons, selected chips and segments, icon tiles, today's bar, brackets on light surfaces.
- **Secondary** `#86868B`: captions, field labels, unselected tabs, payload strings.
- **Tertiary** `#B4B4B8`: chevrons, tag outlines, idle bar values, dates in section headers.

### Surfaces
- **Canvas** `#F8F8F6`: every screen background and the tab bar.
- **Surface** `#FFFFFF`: cards, outline buttons, circular nav buttons, the result pill.
- **Slab** `#050505`: the camera stage only. A 10% white radial vignette at centre suggests a lens.
- **Well** `#EFEFEC`: segmented track, inactive icon tiles, delta badge, progress track.
- **Hairline** `#E3E3DF` (1pt): row separators, outline strokes, tab bar top edge.

### Accent discipline
- **Redline** `#E5281E`: the scan line, a 6pt "AUTO" status dot, a short 18pt dash marking the newest history row, and the cap on today's bar. That is the complete list.
- Red is never a fill for buttons, never text, never an icon colour.

Contrast: Ink on Canvas 18.6:1; Secondary on Surface 3.7:1 (captions ≥ 12.5pt only); white on Ink 19.8:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 56pt | 700 | −2.0 | Hero count on Activity |
| Wordmark | SF Pro | 28pt | 700 | −0.6 | Product name on the scanner |
| Title | SF Pro | 25pt | 700 | −0.5 | Decoded item name on detail |
| Nav / Button | SF Pro | 17pt | 600 | 0 | Centred nav titles, black buttons |
| Row title | SF Pro | 16.5pt | 500 | 0 | History rows, type rows |
| Body | SF Pro | 14pt | 400 | 0 | Captions and supporting lines |
| Section | SF Pro | 13pt | 400 | +0.3 | Uppercase group labels in secondary |
| Payload | SF Mono | 12.5pt | 400 | 0 | Raw decoded content |
| Tag | SF Mono | 10.5pt | 600 | 0 | Symbology badge (EAN-13, URL, WI-FI) |

Principles: human words in SF Pro, machine words in mono. Bold is used for exactly one element per screen (the figure or the title). Uppercase is limited to section labels and symbology tags. All counts and times use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Viewfinder slab**: `#050505`, 30pt continuous radius, 10pt side margins. Top row holds two 40pt glass circles (flash, zoom). Hint text beneath, bracket stage centred, result pill and three ghost buttons anchored at the bottom.
- **Bracket**: `Shape` of four L corners. Cover: 262pt square, 40pt arms, 5pt stroke, white. Detail: 222pt, 34pt arms, 4.5pt, ink. Thumbnail: 54pt, 11pt arms, 2.5pt.
- **Redline**: 2.5pt capsule in `#E5281E`; on hero stages add a 10pt-tall 55% red capsule blurred 9pt behind it. Width = bracket width + 24–30pt.
- **Result pill**: white, 16pt radius, 56pt tall; 36pt black icon tile, 15pt 600 title, mono payload, `arrow.up.right` trailing.
- **Black button**: full width, 54pt, 12pt radius, optional leading glyph. **Outline button**: white, 1pt hairline, 50pt, ink label; used in pairs beneath the black one.
- **Card**: white, 14pt radius (18pt for hero), shadow `black 4% / r10 / y3`, no border.
- **History row**: 68pt; 42pt icon tile, title + outlined mono tag + payload, time right-aligned with chevron or red dash. Separators start at 70pt.
- **Tab bar**: canvas-coloured, 1pt hairline on top, four items, filled glyph + 600 label when selected.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt for cards and labels; the slab alone uses 10pt so it reads as a device within the device.
- Section label sits 24pt below the previous card and 8pt above its own.
- Card padding 16pt (18pt hero); stat tiles pair in a row with a 12pt gutter.
- Bottom action stacks pin above the home indicator on a canvas band with a top hairline; 10pt between buttons.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 5pt radius, up to 112pt tall; idle `#D9D9D5`, today ink with a redline cap crossing 14pt below its top. Count above each bar in mono digits, weekday initial beneath.
- **Type breakdown**: 6pt capsule progress on a well track; leader ink, others `#BDBDB9`; value right-aligned.
- **Delta badge**: well-coloured 8pt-radius rectangle, ink arrow and text — never green or red.
- **Newest item**: black icon tile plus an 18pt red dash under its timestamp; older items use well tiles.
- **Empty state**: a 44pt bracketed matrix glyph, 20pt 600 two-line title, secondary caption, one black button — centred on bare canvas.

## 7. Do's & Don'ts

**Do**
- Keep exactly one red line per stage, and let it overshoot the brackets.
- Frame the hero object with brackets instead of a border or shadow.
- Set anything a machine produced in monospace.
- Keep the slab inset so the paper canvas is visible around it.

**Don't**
- Don't introduce a second hue, tinted icons, or system blue links.
- Don't round buttons into capsules or brackets into curves — corners are square-cut.
- Don't use red for errors, badges, or text.
- Don't draw the original product's logo or name anywhere.
