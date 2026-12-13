---
version: alpha
name: Prussian Photogram
description: "A sun-print diary style: unbleached cotton-paper canvas flecked with fibres, cyanotype prints with hand-brushed ragged Prussian-blue emulsion and white photogram silhouettes, pegged with small wooden clothes-pegs to a sagging string line. Wide expanded sans headlines in the same blue, monospaced exposure notes, square hairline data plates, and one sun-yellow disc that marks 'today' and the expose action. Every filled control is a brushstroke, not a rounded rectangle."
colors:
  primary: "#123A66"
  accent: "#F2B62B"
  light:
    canvas: "#E9E3D5"
    sheet: "#F7F3E9"
    rule: "#CFC7B5"
    deep: "#0A2342"
    prussian: "#123A66"
    mid: "#3B6A9A"
    pale: "#8DAECB"
    wash: "#CBD9E3"
    highlight: "#EEF4F7"
    sun: "#F2B62B"
    text: "#15233A"
    secondary: "#5C6875"
    tertiary: "#98A0A6"
    string: "#A99C82"
    peg: "#D2AC78"
    peg-shade: "#A9824F"
  dark:
    canvas: "#14171C"
    sheet: "#1D2128"
    rule: "#343A44"
    deep: "#0A2342"
    prussian: "#2A5C96"
    mid: "#4E82B8"
    pale: "#8DAECB"
    wash: "#2A3A4C"
    highlight: "#EEF4F7"
    sun: "#F2B62B"
    text: "#E9EDF2"
    secondary: "#9AA5B1"
    tertiary: "#667080"
    string: "#6E6654"
    peg: "#B8935F"
    peg-shade: "#8A6A3E"
typography:
  figure: { fontFamily: SF Pro Expanded, fontSize: 84px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -3px }
  display: { fontFamily: SF Pro Expanded, fontSize: 35px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro Expanded, fontSize: 28px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro Expanded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  button: { fontFamily: SF Pro Expanded, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  eyebrow: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.4px }
  data: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0.6px }
  tab: { fontFamily: SF Mono, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
rounded:
  print: 0px
  plate: 0px
  brush: 0px
  avatar: 9999px
  icon-button: 9999px
  sun: 9999px
spacing:
  margin: 24px
  print-border: 7.5%
  line-gap: 34px
  print-gap: 22px
  plate-padding: 16px
  section-gap: 30px
  button-height: 58px
  tab-height: 64px
---

# Design System: Prussian Photogram (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo app: **Washline**, a private diary where six friends each hang one sun-print a day.

## 1. Visual Theme & Atmosphere

A kitchen-window darkroom. The screen is a sheet of unbleached cotton paper; across it runs a string, and on the string hang cyanotypes still drying. The whole interface is two materials — paper and Prussian blue — plus a single spot of sun.

- **Density**: low. One or two prints per string, wide paper margins, never a grid wall.
- **Hand over machine**: every blue fill has a ragged, brush-lifted edge. Nothing blue is ever a clean rounded rectangle.
- **Monochrome content**: pictures are photograms — pale silhouettes (fern, ginkgo, dandelion clock, feather, lace, low sun on water, paper moon) left where an object blocked the light.
- **Signature anchor**: brushed-edge Prussian prints, slightly tilted, held by tiny wooden pegs on a sagging string.

## 2. Color Palette & Roles

| Token | Hex | Role |
|---|---|---|
| Canvas | `#E9E3D5` | Screen background, tab bar, reply bar. Flecked with 0.6pt paper fibres |
| Sheet | `#F7F3E9` | Print paper, data plates, icon buttons, input field |
| Rule | `#CFC7B5` | 0.75pt plate borders, dividers, empty-day dashes |
| Deep | `#0A2342` | Fully exposed emulsion, "you" bar, darkest tone step |
| Prussian | `#123A66` | Headlines, brush buttons, active tab, filled avatars |
| Mid | `#3B6A9A` | Other people's bars, under-exposed prints, tone step 3 |
| Pale | `#8DAECB` | Tone step 2, note marks, dashed avatar rings |
| Wash | `#CBD9E3` | Tone step 1, chart area fade |
| Highlight | `#EEF4F7` | Photogram silhouettes, text on blue |
| Sun | `#F2B62B` | The one accent |
| Text / Secondary / Tertiary | `#15233A` / `#5C6875` / `#98A0A6` | Body, mono metadata, axis labels |

### Accent discipline
- **Sun yellow** means "light, now": the expose button, today's cell, the wordmark dot, your own marker on a chart. At most two sun elements in view, never text, never a border on blue.
- **Tone scale** (Wash → Pale → Mid → Prussian → Deep) is the only sequential ramp; it encodes exposure minutes (4 → 20) and nothing else.

Contrast: Prussian on Canvas 9.0:1; Highlight on Prussian 10.4:1; Secondary on Canvas 4.6:1; Tertiary is for axis labels only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Expanded | 84pt | 800 | −3 | The one big number on stats |
| Display | SF Pro Expanded | 35pt | 700 | −0.8 | Cover statement, 3 short lines |
| Screen title | SF Pro Expanded | 31 / 28pt | 700 | −0.6 | "On the line", print titles |
| Section | SF Pro Expanded | 17pt | 700 | −0.2 | Chart headings |
| Button | SF Pro Expanded | 15.5pt | 700 | 0 | Brush button labels, in Highlight |
| Body | SF Pro | 16pt | 400 | 0 | Notes, line spacing +5 |
| Eyebrow | SF Mono caps | 11pt | 500 | +1.4 | Date lines, screen labels |
| Data | SF Mono caps | 9–11pt | 500 | +0.6 | Exposure, UV, times, axis |

Principles: expanded sans always in Prussian (never black); mono is always uppercase and reads like a pencilled darkroom log; plain SF for anything a person wrote. No serif, no italics.

## 4. Component & Surface Craft

- **Print**: square-cornered Sheet rectangle, ~4:5. Emulsion inset 7.5% on all sides with a ragged outline (straight-segment jitter ≈1.4% of width, stronger on left/right where the brush lifts). Fill is a diagonal Deep → Prussian gradient with 20-odd faint horizontal drag bands (white/black 2–5%) and a few 1–2pt dry-brush slivers escaping into the margin. Silhouette in Highlight at 95% over a blurred 45% copy for the light-creep halo. Shadow `#3A3220` 20% / r9 / y8 plus a 1pt contact shadow.
- **Peg**: 9×25pt wood gradient with a grey spring bar; one peg for small prints, two for hero prints. Overlaps the top paper edge by 11pt.
- **String**: 1.3pt `#A99C82` quadratic sagging 8–12pt, running off both screen edges. Prints rotate ±1–5° around their top edge.
- **Brush button**: a ragged Prussian stroke, 58pt (primary) or 50pt tall, label in Highlight. No radius, no shadow.
- **Data plate**: Sheet rectangle, 0.75pt Rule border, square corners; cells split by 0.75pt vertical rules.
- **Avatar**: circle with one expanded initial. Hung today = solid Prussian; not yet = Sheet with dashed Pale ring; you = small sun dot at bottom right.
- **Icon button**: 42pt Sheet circle, Rule hairline, Prussian glyph.
- **Tab bar**: flat Canvas with a top Rule hairline; four mono labels; the active one sits on a small brushstroke; a 54pt sun disc with a Deep plus rises 12pt above the bar centre.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; prints may break it, and on the cover the side prints bleed off the edges.
- Each feed "line" = string + prints + captions; 34pt between lines. Hero line: 212×272 print left, a margin note column right. Standard line: two 152×192 prints, 22pt apart.
- Captions sit 18pt under a print: title (SF 600) then one mono line.
- Section gap 30pt; plate padding 16pt; bottom inset ≥ 130pt above the tab bar.

## 6. Data, Media & Interactive States

- **Month sheet**: 7-column grid of 34pt brushed patches coloured by the 5-step tone scale, day number in 8.5pt mono top-left. Blank days are dashed Rule outlines; today is a 1.5pt Sun outline with a sun dot; future days are dotted.
- **Ranked bars**: 16pt brushed strokes in Mid on a 0.75pt Rule baseline; your row is Deep, bold-labelled, with a sun dot at the bar end. Values right-aligned in mono.
- **Light curve**: 2pt Prussian smooth line over a Mid→Wash fade, a dashed Sun arc for the day, one sun point at the peak with a mono callout.
- **Pressed**: brush buttons darken to Deep; prints swing 1° further. **Kept** state: button label switches to a pin glyph + "Kept".
- **Empty**: a bare string with one unused peg and a mono line "NOTHING HUNG YET".

## 7. Do's & Don'ts

**Do**
- Hang every picture: string, peg, slight tilt, paper border.
- Give every blue fill a brushed edge — buttons, bars, calendar patches, the active tab.
- Keep pictures monochrome photograms on blue; let the paper margin frame them.
- Use sun yellow only for "today" and "expose".

**Don't**
- Don't use rounded-rectangle cards, capsule buttons, or system `List` styling.
- Don't introduce a second hue or full-colour photographs.
- Don't set headlines in black or body text in blue.
- Don't align prints to a rigid grid or drop the tilt.
