---
version: alpha
name: Sunray Binder
description: "A dark, playful collector's iOS style: charcoal-black canvas, a soft sky-blue sunburst that fades into the dark, white rounded scanner brackets framing fully drawn foil cards, and a strict three-colour voice — sky blue acts, sun yellow scores, magenta marks the rare and the falling. Rounded heavy numerals, tinted capsule pills, one solid sky button per screen."
colors:
  primary: "#45A8FF"
  accent: "#F5D522"
  dark:
    canvas: "#101012"
    surface: "#1A1B20"
    raised: "#24262D"
    hairline: "#FFFFFF14"
    sky: "#45A8FF"
    sun: "#F5D522"
    magenta: "#EC2A93"
    on-sky: "#0B1420"
    text: "#FFFFFF"
    secondary: "#9BA1AD"
    tertiary: "#5F6570"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 42px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 40px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  title: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  price: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  trading-card: 12px
  art-window: 6px
  button: 16px
  tile-well: 16px
  panel: 22px
  tile: 24px
  hero-card: 26px
  bracket: 26px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  panel-padding: 18px
  tile-padding: 10px
  grid-gap: 12px
  section-gap: 20px
  button-height: 56px
  chip-height: 36px
  tab-height: 66px
---

# Design System: Sunray Binder (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Sunray Binder feels like holding a foil card under a desk lamp in a dark room. Light enters in exactly one way: a **sky-blue sunburst** — fourteen soft wedges radiating from a centre point and dissolving into the dark before they reach the screen edge. Whatever sits on that burst is the thing the product is about: a card.

The second signature is the **scanner frame**: four white rounded corner brackets (round caps, 4.5–5pt stroke, 26pt corner) with open sides. Cards overlap the frame slightly and tilt a few degrees, so the frame reads as a viewfinder rather than a box.

Colour is a three-voice system on black. **Sky** (`#45A8FF`) is every action and every gain. **Sun** (`#F5D522`) is score and status — grades, stars, the live chart point. **Magenta** (`#EC2A93`) is rarity and decline. Nothing else is saturated except the cards themselves, which are drawn in full colour with a diagonal foil sheen.

**Key Characteristics:**
- Flat charcoal canvas `#101012`; surfaces `#1A1B20` with a 1pt white-8% hairline, no card shadows
- Sky sunburst: 14 wedges at 34% opacity over a radial glow, radially masked to transparent
- White rounded scanner brackets around the hero card on cover and detail
- Cards drawn natively: two-stop gradient body, radial art window with mini rays, SF Symbol creature mark, plus-lighter foil sheen, 3–13° tilt
- SF Pro Rounded heavy for the wordmark, titles and all money figures; SF Pro for copy
- Tinted capsule pills: colour text on the same colour at 13–16% fill
- One solid sky button per screen with near-black label (`#0B1420`), 56pt tall, 16pt radius
- Floating capsule tab bar with a glowing sky scan button in the middle

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#101012` — the only screen background.
- **Surface** `#1A1B20` — panels, grid tiles, tab capsule, circular icon buttons, unselected chips.
- **Raised** `#24262D` — wells inside a surface: tile art well, progress tracks, segmented track, secondary square button.
- **Hairline** white 8% (1pt) — every surface edge and row separator. It replaces shadow.

### The three voices
- **Sky** `#45A8FF`: primary button fill, selected chip and range segment, selected tab, links, chart line, sub-score bars, positive change pills, "match" confidence.
- **Sun** `#F5D522`: grade badges and ring, star ratings, counts in the hero card, the live point on a chart, the "scanned" status dot, the second half of the wordmark.
- **Magenta** `#EC2A93`: rarity tags, negative change pills, the third set in a comparison. Never a button.

### Text
- **Text** `#FFFFFF` — titles, figures, row titles. **Secondary** `#9BA1AD` — captions, set/number lines, units. **Tertiary** `#5F6570` — axis labels and unselected tabs only.
- **On-sky** `#0B1420` — label and glyph colour on any sky fill; never white on sky.

Contrast: Text on Canvas 19.0:1; Sky on Canvas 7.6:1; On-sky on Sky 7.3:1; Secondary on Surface 6.5:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 42pt | 800 | −0.8 | Cover only, sky + sun halves |
| Figure | SF Pro Rounded | 34–40pt | 800 | −1.0 | Binder value, market price |
| Title | SF Pro Rounded | 32–34pt | 800 | −0.6 | Screen title, card name on detail |
| Section | SF Pro Rounded | 20pt | 700 | 0 | Panel headings, with a sky action on the right |
| Button | SF Pro | 17pt | 600 | 0 | Primary and secondary actions |
| Row title | SF Pro | 15.5–16pt | 600 | 0 | Tile names, mover and sale rows |
| Price | SF Pro Rounded | 16–17pt | 700 | 0 | Row and tile prices |
| Body / Meta | SF Pro | 15 / 13pt | 400 | 0 | Set lines, captions, dates |
| Pill | SF Pro Rounded | 12pt | 700 | 0 | Change and grade pills |

Principles: anything you would read off a price sticker is Rounded and heavy; anything you would read in a sentence is plain SF Pro. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Sunburst**: always attached as a background so its fixed frame never drives layout; square frame (300–400pt), a radial glow plus 14 wedges each covering 44% of its slice, first wedge pointing straight up. Masked with a radial gradient from opaque at 8% radius to clear at the rim.
- **Scanner brackets**: four L-shaped strokes with quadratic rounded corners, round caps, white 88%. 216pt square on cover; 246 × 312pt around the detail card.
- **Trading card**: 5:7 ratio, 12pt radius at 160pt width (all metrics scale). Gradient body, 15pt header (name, power, type roundel), 112pt art window, two ability lines as dark capsules, mono set number, 1pt white-35% rim, shadow `black 45% / r10 / y8`.
- **Binder tile**: surface, 24pt radius, 10pt padding. A 172pt raised well with a card-tinted radial glow holds an 88pt card at −3°, nudged down so the grade badge sits clear in the top-right corner. Below: name, set · number, then price left and change pill right.
- **Primary button**: sky, 16pt radius, 56pt tall, on-sky label. Secondary is a 56pt raised square with a white glyph. On detail the pair floats over a canvas scrim that turns opaque just above the buttons.
- **Tab capsule**: 66pt tall, 20pt side margins, surface + hairline, shadow `black 50% / r20 / y10`. Four tabs plus a 54pt sky circle holding the bracket glyph, with a sky glow `50% / r12 / y4`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (16pt on the cover so the button runs wider); section gap 20pt; grid gap 12pt.
- Cover is one centred column: burst and frame in the upper half, wordmark, tagline, rating pill, then the button block pinned to the bottom with the legal line last.
- Feed: title row → 178pt value card with the burst clipped on its right → chip row → two-column grid.

## 6. Data, Media & Interactive States

- **Line chart**: 2.5pt sky stroke with smooth cubic joins, area fill sky 36% → 0%, dashed white-7% gridlines, and a 10pt sun dot with an 18pt halo on the latest value, inset 10pt from the top and trailing edges so the halo is never clipped.
- **Progress bars**: 8pt capsules on a raised track; one colour per set (sun, sky, magenta). Sub-scores use 5pt sky bars.
- **Grade ring**: 9pt sun stroke on a raised track, round cap, Rounded 30pt score centred with a sun caption.
- **Change pills**: 22pt capsule, arrow glyph + percentage; up = sky, down = magenta. Green and red are never used.

## 7. Do's & Don'ts

**Do**
- Put exactly one sunburst on a screen and put a card on top of it.
- Let cards tilt and overlap their frame; they are objects, not thumbnails.
- Keep sky for action and gain, sun for score, magenta for rarity and loss.

**Don't**
- Don't add gradients or glows to the canvas itself, or shadows to panels.
- Don't use green/red for price movement or a fourth accent colour in chrome.
- Don't draw the brackets as a closed rectangle or with square caps.
- Don't use system `List`/`Form` styling, large nav bars or all-caps labels.
