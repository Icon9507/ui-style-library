---
version: alpha
name: Papaya Tiltgrid
description: "A bright, pop-magazine iOS style for a collage maker: pure white canvas, a wall of colourful template cards tilted 14° and fading into white, heavy near-black grotesk headlines, two flat saturated launch tiles (cobalt and raspberry), thin line-icon tool grid, grey capsule chips, and one orange-to-magenta gradient button that is the only gradient in the chrome."
colors:
  primary: "#1F2024"
  accent: "#F7356B"
  light:
    canvas: "#FFFFFF"
    mist: "#F4F5F7"
    chip: "#F1F2F4"
    hairline: "#E6E7EB"
    bar-idle: "#E4E6EB"
    ink: "#1F2024"
    secondary: "#6B6E76"
    tertiary: "#A9ACB3"
    tile-blue: "#2F6BF0"
    tile-red: "#FF3355"
    heat-start: "#FF6A2B"
    heat-mid: "#F7356B"
    heat-end: "#E8187E"
    pro-gold: "#FFC93C"
    link-teal: "#19B8C9"
  dark:
    canvas: "#111114"
    mist: "#19191D"
    chip: "#232328"
    hairline: "#2E2E34"
    bar-idle: "#34343B"
    ink: "#F5F5F7"
    secondary: "#A2A5AD"
    tertiary: "#6C6F77"
    tile-blue: "#3B76F5"
    tile-red: "#FF4764"
    heat-start: "#FF7A40"
    heat-mid: "#F9477A"
    heat-end: "#EE2B8C"
    pro-gold: "#FFD257"
    link-teal: "#3FCBDA"
typography:
  wordmark: { fontFamily: SF Pro Condensed, fontSize: 30px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.4px }
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  tile-label: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tool: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
  script: { fontFamily: Snell Roundhand, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tile: 8px
  thumb: 8px
  button: 10px
  search: 9px
  card: 14px
  sheet: 24px
  badge: 5px
  chip: 9999px
spacing:
  margin: 20px
  tile-gap: 10px
  thumb-gap: 12px
  tool-row-gap: 20px
  section-gap: 26px
  button-height: 58px
  tile-height: 92px
  chip-height: 34px
  wall-tilt: -14deg
  wall-gap: 10px
---

# Design System: Papaya Tiltgrid (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The showcase product is **Quiltly**, a fictional photo and video collage maker.

## 1. Visual Theme & Atmosphere

Papaya Tiltgrid is a white gallery wall that somebody has covered in party invitations. The chrome is almost colourless — pure white (`#FFFFFF`), near-black ink (`#1F2024`), one pale grey for chips — so that all the joy comes from the **content**: birthday arches, plaid snapshot grids, film strips, polaroids, each a tiny saturated poster.

The signature move is **the tilt wall**: five staggered columns of template cards rotated −14° as a single sheet, bleeding off every edge and dissolving into white through a 150pt gradient. Headlines sit directly on that fade, centred, heavy and tight. It makes a paywall or onboarding page feel like abundance rather than a form.

Below the wall sits the only gradient in the interface: the **heat button**, orange → magenta, 58pt tall with a modest 10pt radius. On the home screen two flat **launch tiles** in cobalt and raspberry repeat the "bold block of colour on white" idea above a calm grid of line icons.

**Key Characteristics:**
- Tilt wall: 122pt cards, 10pt gaps, columns offset −34/+30pt, whole sheet rotated −14°, fading to white
- Heavy grotesk headlines (SF Pro 700, −0.6 tracking), centred on cover, left-aligned elsewhere
- One gradient only: heat (orange → magenta) for the primary button, the "FREE TRIAL" text, and the peak bar
- Two flat launch tiles, 8pt radius: cobalt `#2F6BF0`, raspberry `#FF3355`, white icon top-left, label bottom-right
- Capsule chips: selected = `#F1F2F4` fill + bold ink; unselected = no fill, tertiary grey
- Flat white five-item tab bar, ink glyphs, filled glyph for the selected tab, tiny red "New" pill

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#1F2024`: headlines, wordmark, icons, tab glyphs, selected chip labels.
- **Secondary** `#6B6E76`: price lines, attributions, bar values.
- **Tertiary** `#A9ACB3`: unselected chips, placeholder text, footer links, axis labels.
- **Chip** `#F1F2F4`: search field, selected chip, circular nav buttons.

### Brand colour
- **Heat gradient** `#FF6A2B → #F7356B → #E8187E`: primary button fill, gradient text for the trial prompt, the peak chart bar (rotated top → bottom), streak glyph tile. Shadow under the button: pink 28% / r14 / y8.
- **Magenta** `#E8187E`: outline button stroke and label, peak value label.
- **Pro gold** `#FFC93C`: PRO badge only. **Link teal** `#19B8C9`: the single "Restore" link.

Template artwork may use any colour; those colours never leak into chrome.

Contrast: Ink on white 16.1:1; Secondary on white 5.1:1; white on tile blue 4.6:1; Tertiary is for metadata and inactive chips only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Condensed | 30pt (22 on cover) | 800 | −0.4 | Product name |
| Display | SF Pro | 31pt | 700 | −0.6 | Cover headline, screen title |
| Title | SF Pro | 25pt | 700 | −0.5 | Template name |
| Figure | SF Pro | 38pt | 700 | −1.0 | Stat tile numerals, monospaced digits |
| Section | SF Pro | 18pt | 600 | 0 | Row headers with a trailing chevron |
| Button | SF Pro | 18pt | 700 | 0 | Heat and outline buttons |
| Tool / Tab | SF Pro | 12 / 10.5pt | 500 | 0 | Icon labels |
| Script | Snell Roundhand | relative | 700 | 0 | Inside template art only |

Principles: chrome is one sans family in two moods — heavy for claims, regular for facts. Title Case for headlines and buttons. Script and serif faces belong to template artwork and never to interface text.

## 4. Component & Surface Craft

- **Tilt wall**: 5 columns × 5 cards, widths 122pt, heights 150–176pt, 10pt gaps, card radius 10pt, shadow `black 10% / r6 / y3`. Rotate the whole sheet −14°, clip to the hero frame, overlay a clear → white gradient on the bottom 150pt.
- **Heat button**: full width minus 40pt, 58pt tall, 10pt continuous radius, white 18pt bold label, optional leading 16pt glyph.
- **Outline button**: same box, white fill, 1.2pt magenta stroke, magenta label. A square 58pt variant holds a single glyph.
- **Launch tile**: 92pt tall, 8pt radius, flat fill, a 10%-white circle bleeding off the top-right, icon top-left, label bottom-right, 12pt white-78% sub-label bottom-left.
- **Sheet**: white, top corners 24pt, shadow `black 4% / r12 / y−4`, content starts 26pt in.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt everywhere; tool grid uses 12pt so the four columns breathe.
- Cover: wall occupies the top 500pt, clipped to the screen width (the oversized wall must never widen the layout — all content keeps its 20pt side margins); badge row begins on the fade; headline 8pt below; pager 20pt below; buttons pinned to the bottom with 12pt between them and a 22pt gap to the footer links.
- Detail: a 372pt stage, clipped to the screen width, with a faded wall, two ghost cards at ±8–9°, and the hero card at 236 × 316pt with a 4pt white keyline.
- Leave 120pt of bottom inset in scrolling content so the tab bar never covers the last row.

## 6. Data, Media & Interactive States

- **Bars**: 22pt wide, 5pt radius, max height 96pt; idle bars `#E4E6EB`; exactly one peak bar takes the heat gradient and a magenta bold value. Values sit above each bar, weekday initials below.
- **Stat tiles**: reuse launch-tile colours; numeral 38pt bold, a white-20% capsule shows `↗ +12`.
- **Media**: photos are procedural — gradient skies, faceless figures, hills, balloons — always inside template frames (arch, polaroid, film strip, white-bordered snap).

## 7. Do's & Don'ts

**Do**
- Let template artwork supply the colour; keep chrome white, ink and grey.
- Tilt the wall as one sheet and always fade it into white before any text.
- Use the heat gradient for exactly one primary action per screen.

**Don't**
- Don't tint the tab bar, icons or section headers with brand colour.
- Don't place headlines on top of unfaded artwork.
- Don't introduce a second gradient, or use heat as a background wash.
- Don't put line icons in coloured circles or cards — they sit bare on the canvas.
