---
version: alpha
name: Grain Tile
description: "A dark-led chooser of moods: a true-black page holding black rimmed tiles, each carrying one thin colour band that previews its option. The chosen tile floods with its own finely grained gradient, the only large colour on screen. A soft butter serif asks the question; a compact neo-grotesk names everything else."
colors:
  primary: "#F2F0B0"
  accent: "#E8E6DC"
  dark:
    canvas: "#000000"
    tile: "#000000"
    rim: "#2C2C2E"
    chip: "#1C1C1E"
    chip-frost: "#FFFFFF24"
    track: "#2C2C2E"
    disc: "#E8E6DC"
    disc-ink: "#111111"
    ink: "#FFFFFF"
    display: "#F2F0B0"
    secondary: "#8E8E93"
    tertiary: "#5A5A5E"
    band-rain: "#2F6FB0>#E8433A"
    band-fire: "#E2551F>#F08A3C"
    band-field: "#7E9A5C>#A9C49A"
    band-rail: "#6F6F72>#D8D8D8"
    band-sea: "#1F5E5E>#8C3A2E"
    flood-forest: "#1F7A5A>#E9B35A"
  light:
    canvas: "#F4F2EC"
    tile: "#FFFFFF"
    rim: "#DDDAD2"
    chip: "#E9E6DE"
    chip-frost: "#FFFFFF3D"
    track: "#DDDAD2"
    disc: "#111111"
    disc-ink: "#F4F2EC"
    ink: "#111111"
    display: "#111111"
    secondary: "#77746C"
    tertiary: "#A3A097"
typography:
  display: { fontFamily: New York, fontSize: 27px, fontWeight: 400, lineHeight: 1.22, letterSpacing: -0.3px }
  tile-name: { fontFamily: SF Pro Display, fontSize: 24px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.4px }
  hero-name: { fontFamily: SF Pro Display, fontSize: 28px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Display, fontSize: 26px, fontWeight: 500, lineHeight: 1.0, letterSpacing: -0.4px }
  row-name: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 1.25, letterSpacing: -0.1px }
  row-value: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 500, lineHeight: 1.25, letterSpacing: 0px }
  body: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0px }
  selector: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  chip: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  axis: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  band: 2px
  slider: 2px
  mini-tile: 10px
  art: 16px
  summary: 22px
  tile: 22px
  chip: 9999px
  disc: 9999px
spacing:
  margin: 26px
  tile-padding: 14px
  tile-gap: 10px
  band-height: 4px
  band-inset-bottom: 18px
  section-gap: 28px
  disc: 64px
  mini-tile: 44px
---

# Design System: Grain Tile (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Black tiles on a black page. Tiles separate from the true-black canvas (`#000000`) only through a 1pt `#2C2C2E` rim at r22. Each holds a grey eyebrow (`Rain · Cool blue`), a white name and a **4pt colour band** that previews the option before it is chosen.

The signature move is **the flood**: the chosen tile fills edge to edge with its own grained gradient (green `#1F7A5A` → apricot `#E9B35A`, diagonal). Only one tile floods at a time. The same gradient reappears in the art frame, the 44pt mini-tile and the summary tile, so the choice carries across screens.

Display lines use a soft butter serif (`#F2F0B0`), everything else a compact neo-grotesk in white and two greys. The only solid control is a bone disc (`#E8E6DC`).

**Key Characteristics:**
- True-black canvas and black tiles; 1pt `#2C2C2E` rim, r22 continuous, no shadow
- One 4pt band per tile, inset 14pt, 18pt above the bottom
- Exactly one flooded tile per screen: full grained gradient, no rim, white text on top
- Butter serif display (New York 27/400), two lines max, top-left
- Eyebrows always read `Category · Mood` with a mid-dot, in 12pt secondary grey
- Frosted chips (white 14%) over art; `#1C1C1E` capsules on black
- Transport: 44pt r10 mini-tile, 64pt bone disc, dark capsule chip
- Text-only selectors: active butter Semibold, rest grey
- Grain only on gradients and art, never on black

## 2. Color Palette & Roles

**Mode:** dark-led. Light is a counterpart (bone `#F4F2EC`, white tiles, `#DDDAD2` rims); bands and floods are unchanged.

### Ink
- **Ink** `#FFFFFF`: names, values, chip labels, thumbs. 21:1.
- **Display** `#F2F0B0`: serif lines, active selector items. 18.6:1.
- **Secondary** `#8E8E93`: eyebrows, captions, weekdays, %, counters. 6.2:1.
- **Tertiary** `#5A5A5E`: axis, `longest`, `No sound`, `—`. 3.0:1, never interactive.

### Surfaces
- **Canvas / Tile** `#000000`: page and unselected tiles.
- **Rim** `#2C2C2E`: tile border, slider track.
- **Chip** `#1C1C1E`: status capsule on black.
- **Frost** white 14% + 20pt blur: chips over art.
- **Disc** `#E8E6DC`: the play/pause key, glyph `#111111`.

### Accent discipline
- Bands (two or three stops, left→right): rain `#2F6FB0→#E8433A`, fire `#E2551F→#F08A3C`, field `#7E9A5C→#A9C49A`, rail `#6F6F72→#D8D8D8`, sea `#1F5E5E→#8C3A2E`.
- A flood uses the option's own palette at higher saturation, e.g. forest `#1F7A5A→#E9B35A` running bottom-left to top-right.
- Colour belongs only to options; chrome stays black, white, grey, butter, bone.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 27pt | 400 | −0.3 | Butter question/sentence, 2 lines |
| Hero name | SF Pro Display | 28pt | 600 | −0.5 | Detail title, flooded summary name |
| Tile name | SF Pro Display | 24pt | 600 | −0.4 | Option name in a tile |
| Figure | SF Pro Display | 26pt | 500 | −0.4 | Stat numerals (`3 h 59`), unit inline at same size |
| Row name / value | SF Pro Text | 15pt | 400 / 500 | −0.1 / 0 | Chart rows, slider labels; values right-aligned |
| Body | SF Pro Text | 14pt | 400 | 0 | Flooded-tile line, nav back label |
| Selector | SF Pro Text | 13pt | 400 (active 600) | 0 | Sound strip; sleep timer uses 15pt |
| Eyebrow | SF Pro Text | 12pt | 400 | 0 | `Category · Mood`, section heads, captions |
| Chip | SF Pro Text | 12pt | 500 | 0 | Capsules; value part 600 (`Timer **45 min**`) |
| Axis | SF Pro Text | 10pt | 400 | 0 | `0 / 30 / 60 min` |

Principles: serif only for butter display lines; sentence case; `.monospacedDigit()` on values. Chinese: PingFang SC Semibold for names, Regular for eyebrows, body and display; no serif substitute (no Songti).

## 4. Component & Surface Craft

- **Option tile**: 350pt wide, ~84pt tall, black, 1pt rim, r22, 14pt padding. Eyebrow, name 2pt below, 4pt r2 band across the inner width 18pt above the bottom.
- **Flooded tile**: ~120pt, grained gradient, no rim or band; eyebrow white 80%, white name, 14pt body line 18pt from the bottom.
- **Art frame**: r16, grained flat-layer illustration; frosted chips inset 12pt bottom-left, 28pt tall, 12pt h padding, 6pt gap.
- **Sound strip**: evenly spaced 13pt names 12pt below the art; active butter 600, rest secondary; no underline or pill.
- **Transport row**: 44pt r10 grained mini-tile left; 64pt bone disc centre (22pt black glyph); `#1C1C1E` capsule right, 32pt tall, 14pt h padding, 13pt white.
- **Top chrome**: no nav bar. Left eyebrow or `‹ Sounds` back (15pt white); right a 14pt white link or secondary `1 of 6`.
- **Detail hero**: art r16 ~190pt with chips; 14pt below: eyebrow, hero name, full-width band.
- **Layer slider**: label 15pt white ··· secondary %; 10pt below, 4pt `#2C2C2E` track, band-gradient fill, 14pt white thumb; 22pt apart.

## 5. Layout, Spacing & Rhythm

- Screen margin 26pt. Tile gap 10pt; tile inner padding 14pt.
- Eyebrow 16pt below status bar, display +6pt, content +20pt.
- Stats: three equal columns, figure + 12pt caption 6pt below.
- Chart rows 40pt pitch; 40pt weekday column, value right-aligned.
- Section heads 12pt secondary, 28pt above.
- Transport 16pt above home indicator; 96pt bottom inset; no tab bar.
- 4pt multiples; black space is the material, no dividers.

## 6. Data, Media & Interactive States

- **Night bars**: 4pt r2 band in the option's gradient, length ∝ minutes on a 0–60 axis; 10pt tertiary ticks below.
- **Annotations**: `longest`/`shortest` 12pt tertiary left of the value; no badges.
- **Empty night**: `No sound` and `—` in tertiary, no bar.
- **Summary**: one flooded r22 tile (eyebrow, hero name, 14pt total); the screen's one flood.
- **Selected**: the flood; in text selectors, butter 600, no background.
- **Pressed**: tile 0.98 + rim `#3A3A3C`; disc 0.94; chips white 22%.
- **Grain**: mono noise 6–8%, 1pt, overlay on gradients/art only.
- **Motion**: flood fades in 280ms ease-out; previous tile returns to black.

## 7. Do's & Don'ts

**Do**
- Give every option a band that previews its flood palette.
- Flood exactly one tile to show the current choice, and echo it in the mini-tile.
- Keep tiles black, separated by rim alone.
- Write display lines as calm butter-serif sentences, 2 lines max.
- Keep the bone disc the only solid control.

**Don't**
- Never use grey panels or filled card backgrounds on black.
- Never put gradients on text.
- Never show more than one flooded tile.
- Never colour the rims; they stay `#2C2C2E` (light: `#DDDAD2`).
- Never put icons inside tiles.
- Don't add grain to black surfaces, or use a tab bar or large nav title.
- Don't use Chinese serifs or all-caps.
