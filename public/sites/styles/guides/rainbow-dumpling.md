---
version: alpha
name: Rainbow Dumpling
description: "A playful coach-in-your-pocket iOS style: white canvas, chunky condensed-heavy headlines, grey speech bubbles with a tail, and a black-outlined dumpling mascot on a five-band rainbow hill. Data lives in tilted blue, coral and charcoal sticker tiles; every screen ends in one near-black capsule."
colors:
  primary: "#232323"
  accent: "#46B05C"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    bubble: "#F1F1EF"
    track: "#EFEFED"
    hairline: "#EDEDEA"
    ink: "#232323"
    secondary: "#6F6F6D"
    tertiary: "#A9A9A6"
    green: "#46B05C"
    blue: "#3D8BF2"
    coral: "#F4694C"
    yellow: "#FFD54A"
    mint: "#A6E3D8"
    pink: "#FBD5DD"
    butter: "#FFF1A8"
    charcoal: "#5D5E62"
    panel: "#2B2B2E"
    dough: "#FFF4DE"
    toast: "#F3B466"
  dark:
    canvas: "#151516"
    surface: "#1F1F21"
    bubble: "#2A2A2D"
    track: "#303033"
    hairline: "#333336"
    ink: "#F6F6F3"
    secondary: "#A5A5A2"
    tertiary: "#6E6E6C"
    green: "#55C56C"
    blue: "#559BF7"
    coral: "#FA7B60"
    yellow: "#FFDB62"
    mint: "#7CCFC1"
    pink: "#E9A9B8"
    butter: "#E8D77F"
    charcoal: "#3A3B3F"
    panel: "#19191B"
    dough: "#FFF4DE"
    toast: "#F3B466"
typography:
  display: { fontFamily: SF Pro Condensed, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 42px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.5px }
  title: { fontFamily: SF Pro Condensed, fontSize: 34px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.6px }
  bubble: { fontFamily: SF Pro Condensed, fontSize: 23px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Condensed, fontSize: 26px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.4px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
rounded:
  icon-tile: 14px
  card: 24px
  bubble: 26px
  panel: 24px
  tile: 34px
  hero: 38px
  button: 9999px
  tab: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  card-gap: 10px
  tile-padding: 18px
  section-gap: 26px
  rainbow-band: 32px
  button-height: 58px
  tab-height: 72px
---

# Design System: Rainbow Dumpling (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Nomlet**, a photo-first food diary coached by Bao, a pan-fried dumpling.

## 1. Visual Theme & Atmosphere

Rainbow Dumpling is a children's-book cover that happens to count calories. The canvas is plain white and everything on it is either **very black or very colourful**. A chunky condensed headline shouts the idea, a grey speech bubble repeats it in the mascot's voice, and a fat near-black capsule at the bottom does the thing.

The signature scene is **the rainbow hill**: five wide bands — pink, butter, mint, green, blue — arcing edge to edge, each more curved than the last, ending in a white hill the mascot stands on. Bao is drawn like a sticker: cream dough, toasted base, thick black outline, coral cheeks, soft ground shadow. Data arrives first as **sticker tiles** — 34pt-radius squares in blue, coral or charcoal, tilted and overlapping — and only then calms into white outlined cards.

**Key Characteristics:**
- White canvas, near-black `#232323` ink, flat solid colour, no gradients
- SF Pro Condensed 800 for headlines, numbers and bubble copy; SF Pro for small text
- Grey bubble `#F1F1EF`, 26pt radius, small curved tail
- Five-band rainbow hill, 32pt bands, bleeding off both edges
- Black-outlined mascot with three moods: happy, sleepy, heart-eyes
- White cards with 1.5pt `#EDEDEA` outline; one 58pt Ink capsule CTA per screen

## 2. Color Palette & Roles

- **Ink** `#232323`: headlines, row titles, CTA fill, today's chip, camera button.
- **Secondary** `#6F6F6D` supporting copy; **Tertiary** `#A9A9A6` timestamps, axis letters, idle tabs.
- **Bubble** `#F1F1EF`: speech bubbles, circular nav buttons, neutral chips. **Hairline** `#EDEDEA`, **Track** `#EFEFED`.
- **Rainbow, fixed order outside-in**: Pink `#FBD5DD` → Butter `#FFF1A8` → Mint `#A6E3D8` → Green `#46B05C` → Blue `#3D8BF2` → white. Pastels are decoration only; never carry text.
- **Green** `#46B05C`: progress, completed days, on-target bars, selected-tab dot.
- **Blue** `#3D8BF2`: scan hero tile, protein, today's in-progress bar.
- **Yellow** `#FFD54A`: fat macro, sparkles.
- **Coral** `#F4694C`: energy — flame ring, kcal figures, over-goal bars, heart eyes.
- **Charcoal** `#5D5E62` + **Panel** `#2B2B2E`: dashboard tile and its inner screen.
- **Dough** `#FFF4DE` / **Toast** `#F3B466`: mascot only.

Macros are fixed everywhere: protein blue, carbs green, fat yellow. Contrast: Ink on white 15.9:1; Secondary on white 5.0:1; coral figures only on Panel or at ≥34pt on white.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Condensed | 42–44pt | 800 | −0.8 | Screen headline, 2 lines |
| Figure | SF Pro Condensed | 42–60pt | 800 | −0.5 | Hero numerals |
| Title | SF Pro Condensed | 34pt | 800 | −0.6 | Meal name on detail |
| Section | SF Pro Condensed | 22–26pt | 800 | −0.4 | Group heads, card titles |
| Bubble | SF Pro Condensed | 20–26pt | 800 | −0.3 | Everything the mascot says |
| Unit | SF Pro Condensed | 12–17pt | 800 | 0 | `KCAL` suffix on the baseline |
| Button | SF Pro | 17pt | 600 | 0 | Capsule CTA |
| Row title | SF Pro | 16–16.5pt | 600 | 0 | Meal and ingredient names |
| Body / Meta | SF Pro | 14.5 / 13.5pt | 400 / 500 | 0 | Notification copy, slot · time |

Principles: mascot speech and brag-worthy numbers are condensed heavy; sentence case everywhere, `KCAL` the only all-caps string.

## 4. Component & Surface Craft

- **Speech bubble**: 22pt side / 16pt top padding; a 12pt curved hook 64pt from the left (bottom tail; pulled inward on narrow bubbles so it never leaves the body) or a 10pt hook on the left side when the mascot sits beside it. Mini white bubbles (12–14pt radius) sit on coloured tiles.
- **Mascot**: outline 3% of size with round caps; three-bump pleated topknot; wavy toasted base clipped inside the body. 204pt hero, 76–104pt companion, 40pt in a mint notification icon.
- **Rainbow hill**: six stacked ellipses, tops 32pt apart, half-width shrinking from 1.45× to 0.58× of the screen so outer bands read flat and the hill reads round.
- **Sticker tile**: 34pt radius, 18pt padding, white type, overlapping 30–50pt, with two or three 12–18pt sparkles nearby.
- **Dashboard tile**: Charcoal shell (12pt padding) around a Panel (24pt radius) holding a 62pt flame ring with 7pt stroke, a coral figure and a 9pt macro bar; the legend sits on the charcoal rim.
- **Card**: white, 24pt radius, hairline, shadow `black 5.5% / r14 / y6`; meal rows carry a 46pt coloured icon tile and a condensed kcal value.
- **Top chrome**: 44pt Bubble circle + three 8pt progress capsules (green on Track). No nav bar.
- **Tab bar**: floating white capsule, 72pt, shadow `black 10% / r22 / y10`; four glyphs around a 56pt Ink camera circle; selected glyph is Ink with a 5pt green dot.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; CTA and tab bar 24pt. Rainbow and hero art run full-bleed.
- Cover: chrome → centred display → bubble → mascot on hill → notification stack (two back cards peeking 8pt and 16pt below the front card) overlapping the hill by 44pt → CTA.
- Dashboard: mascot + bubble → 38pt day chips → dashboard tile → section head (26pt gap) → cards at 10pt gap.
- Keep ≥120pt bottom inset under scrolling content.

## 6. Data, Media & Interactive States

- **Flame ring**: coral on white-14% track, starts at 12 o'clock, flame glyph centred.
- **Macro bar**: capsule segments with 3pt gaps; remaining budget is white-14% on dark, absent on white.
- **Week bars**: 26pt columns, 11pt radius. Green on target, coral over goal, blue for today with an Ink value pill; goal is a dotted Tertiary line.
- **Food**: top-down on a white plate over the blue hero tile, framed by white 5pt corner brackets; a translucent capsule in the tile's top-left, clear of the brackets, reports scan time.
- **Mood as state**: wave to greet, sleepy for quiet reminders, heart-eyes for a good log. Never a sad face for going over.
- **Pressed**: scale 0.97 on tiles and CTA. Disabled CTA: Bubble fill, Tertiary label.

## 7. Do's & Don'ts

**Do**
- Let the mascot speak every headline-level message through a bubble.
- Keep the rainbow order and let it bleed off both edges.
- End each screen with a single Ink capsule.

**Don't**
- Don't tint the canvas or add gradients.
- Don't thin the mascot outline or drop its ground shadow.
- Don't use red warnings or guilt copy when a day runs over.
- Don't rotate anything past 8° or stack more than three tiles.
- Don't use system `List`, grouped forms or a large-title nav bar.
