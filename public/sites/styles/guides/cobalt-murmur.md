---
version: alpha
name: Cobalt Murmur
description: "A quiet voice-capture iOS style: a cool mist-white canvas with almost nothing on it, borderless grey circular chrome, plain SF Pro in near-black, and exactly one saturated object — a floating cobalt microphone orb with a small white satellite button beside it. A fat, hand-drawn grey loop arrow points at the orb when the page is empty. Content appears as borderless rows with soft tinted tiles; white cards are reserved for the one thing that is fresh or playing."
colors:
  primary: "#0B0C0E"
  accent: "#0A62F0"
  light:
    canvas: "#F6F8F7"
    surface: "#FFFFFF"
    well: "#E5E9E7"
    well-soft: "#EEF1F0"
    ghost: "#F0F3F2"
    hairline: "#E1E5E3"
    ink: "#0B0C0E"
    text: "#24272A"
    secondary: "#6B7175"
    tertiary: "#A6ACAE"
    scribble: "#C6CCC9"
    cobalt: "#0A62F0"
    cobalt-soft: "#E3EDFF"
    navy: "#0A1A3D"
    tile-leaf: "#DDF5E5"
    tile-leaf-ink: "#1FB85A"
    tile-ember: "#FFEBDD"
    tile-ember-ink: "#FF5A1F"
    tile-plum: "#EAE5FF"
    tile-plum-ink: "#7A5AF0"
  dark:
    canvas: "#0E1011"
    surface: "#191C1D"
    well: "#25292B"
    well-soft: "#1F2324"
    ghost: "#1A1D1E"
    hairline: "#2A2E30"
    ink: "#F3F5F4"
    text: "#DDE1DF"
    secondary: "#969C9F"
    tertiary: "#62686B"
    scribble: "#3A3F41"
    cobalt: "#3D84FF"
    cobalt-soft: "#12264D"
    navy: "#0A1A3D"
    tile-leaf: "#143422"
    tile-leaf-ink: "#4ED888"
    tile-ember: "#3D2114"
    tile-ember-ink: "#FF8A5C"
    tile-plum: "#262046"
    tile-plum-ink: "#A994FF"
typography:
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.7px }
  card-title: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  nav: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  pill: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 11px
  card: 22px
  chrome: 9999px
  pill: 9999px
  orb: 9999px
  bar: 9999px
spacing:
  margin: 18px
  card-margin: 16px
  card-padding: 18px
  row-gap: 18px
  section-gap: 26px
  chrome-size: 44px
  orb-size: 80px
  satellite-size: 48px
  satellite-offset: 96px
---

# Design System: Cobalt Murmur (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cobalt Murmur looks like a sheet of paper left out in morning fog. The canvas is a cool mist-white (`#F6F8F7`) with the faintest green-grey cast — not pure white, not Apple's grouped grey. Almost nothing sits on it: two **grey circular buttons** in the top corners, a centred 17pt title, a plain section word, and then space. The emptiness is deliberate; the product's job is to listen, so the interface stays out of the way.

Against that quiet, one object is loud: the **cobalt mic orb** (`#0A62F0`, 80pt), floating bottom-centre on its own blue-tinted shadow, with a 48pt white **satellite** button hanging 96pt to its right. It is the only saturated shape on any list screen. When there is nothing to show yet, a fat, hand-drawn **loop arrow** in pale grey (`#C6CCC9`, 7pt round stroke) curls down the middle of the page and points at it — the single moment of personality in an otherwise typographic UI.

**Key Characteristics:**
- Mist-white canvas `#F6F8F7`; no nav bar material, no separators, no tab bar
- 44pt borderless grey circles (`#E5E9E7`) for all chrome; custom two-line menu glyph with a shorter lower bar
- One 80pt cobalt orb with shadow `cobalt 32% / r18 / y10`, plus a 48pt white satellite at +96pt x
- Hand-drawn loop arrow, 60×150pt, 7pt round stroke, `#C6CCC9`, only on empty states
- Borderless list rows; white 22pt-radius cards only for "fresh" and "playing"

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0B0C0E`: titles, row titles, glyphs in chrome circles, the selected filter chip fill.
- **Text** `#24272A`: summary paragraphs, transcript lines, open action items.
- **Secondary** `#6B7175`: meta lines, empty-state hint, unselected segment labels.
- **Tertiary** `#A6ACAE`: timecodes, section trailers, inactive tabs, completed actions.

### Surfaces
- **Canvas** `#F6F8F7` — every screen background; also the bottom fade behind the orb.
- **Surface** `#FFFFFF` — fresh card, player card, stat tiles, satellite button, ask pill.
- **Well** `#E5E9E7` — chrome circles, unselected chips, idle bars and waveform bars.

### Accent discipline
- **Cobalt** `#0A62F0`: the mic orb, primary pills, played waveform, today's bar, checked circles, the active-tab tick. **Cobalt-soft** `#E3EDFF` backs delta badges and the memo tile.
- Never colour a headline, a row title or a background wash with an accent.

Contrast: Ink on Canvas 18.4:1; Secondary on Canvas 4.8:1; white on Cobalt 5.0:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 56pt | 600 | −1.5 | Hero stat numerals; unit letters at 24pt secondary |
| Title | SF Pro | 30pt | 700 | −0.7 | Note title on detail |
| Section | SF Pro | 19pt | 600 | 0 | "Notes", "Today", "Action items" |
| Nav | SF Pro | 17pt | 600 | 0 | Centred screen title |
| Row Title | SF Pro | 16.5pt | 600 | 0 | Note rows, single line |
| Body | SF Pro | 16.5pt | 400 | 0 | Summary and transcript, +4pt line spacing |
| Pill | SF Pro | 14–14.5pt | 600 | 0 | Capsule buttons, chips, segments |

Principles: one family, weight does the work. Semibold for anything you can tap or scan, regular for anything you read. Sentence case everywhere. All time values use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Chrome circle**: 44pt, Well fill, no border, no shadow; glyph at 40% of diameter, semibold, Ink. The menu glyph is two 2.2pt capsules, 19pt and 12pt wide, left aligned, 6pt apart.
- **Mic orb**: 80pt cobalt circle, white `mic.fill` at 30pt, shadow `cobalt 32% / r18 / y10`. Sits over a 110pt canvas fade so scrolled rows dissolve beneath it; at rest the last visible row ends above the fade, never behind the orb.
- **Satellite**: 48pt white circle, shadow `black 10% / r12 / y5`, 15pt bold chevron; centre is 96pt right of the orb centre, vertically centred on it.
- **Loop arrow**: one continuous path with a single small loop a third of the way down, ending in an open two-stroke arrowhead. Drawn, never an SF Symbol.
- **Note row**: 42pt tile (11pt radius) + 14pt gap + title/meta stack + trailing timecode. No separators; 18pt between rows.
- **Fresh / player card**: white, 22pt radius, 18pt padding, shadow `black 5% / r16 / y6`. Never more than one per screen.

## 5. Layout, Spacing & Rhythm

- Text margin 18pt; cards sit at 16pt so their edge is 2pt outside the text column.
- Top bar is 56pt tall with 20pt side padding; first block starts 14–20pt below.
- Leave the canvas visibly empty wherever possible — whitespace is the brand.

## 6. Data, Media & Interactive States

- **Waveform**: 3pt capsule bars, 3pt gaps, heights 16–100% of the lane, vertically centred. Played portion cobalt, remainder Well. Lane is 34pt in cards and 44pt in the player.
- **Week bars**: 26pt-wide capsules, max 118pt, minimum 26pt so a zero day reads as a dot. Today is cobalt with its value above in 11.5pt semibold cobalt; other days Well with tertiary labels.
- **Active tab**: Ink label over a 22×3pt cobalt tick; inactive tabs are tertiary with no underline.

## 7. Do's & Don'ts

**Do**
- Keep exactly one cobalt orb on list screens and let it own the bottom of the page.
- Use the loop arrow only when the screen is empty; remove it the moment a note exists.
- Keep chrome circular, grey and borderless, in the two top corners.
- Let rows sit directly on the canvas; reserve white cards for the single fresh or playing item.

**Don't**
- Don't add a tab bar, a large-title nav bar or a blurred toolbar.
- Don't draw separators or hairline borders around rows and cards.
- Don't use cobalt for headlines, backgrounds or more than one filled button per card.
- Don't use system `List`/`Form` styling or all-caps section headers.
