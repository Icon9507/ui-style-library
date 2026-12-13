---
version: alpha
name: Vesper Strata
description: "A night-sky weather style: one dusk gradient from deep indigo through slate violet to a dusty rose-brown horizon, scattered with pale stars and moonlit clouds. Everything is written on the sky in white SF Pro, data sits in full-bleed translucent black strata instead of cards, and one electric blue is the only saturated colour."
colors:
  primary: "#2F80F2"
  accent: "#F6A52B"
  dark:
    sky-zenith: "#1D2134"
    sky-high: "#3A3D58"
    sky-mid: "#57566F"
    sky-low: "#6F6173"
    sky-horizon: "#8E7568"
    storm-top: "#0C1519"
    storm-mid: "#1D3239"
    storm-low: "#2B444B"
    sheet: "#06080A"
    band: "rgba(0,0,0,0.22)"
    band-deep: "rgba(0,0,0,0.34)"
    hairline: "rgba(255,255,255,0.28)"
    ink: "#FFFFFF"
    ink-soft: "rgba(255,255,255,0.78)"
    ink-mute: "rgba(255,255,255,0.52)"
    blue: "#2F80F2"
    blue-soft: "#8DBBFF"
    star-badge: "#F6A52B"
    peach: "#F2C2A0"
typography:
  hero: { fontFamily: SF Pro, fontSize: 98px, fontWeight: 200, lineHeight: 1.0, letterSpacing: 0px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 200, lineHeight: 1.05 }
  city: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 400, lineHeight: 1.1 }
  sheet-title: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 800, lineHeight: 1.05 }
  sheet-body: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  band-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.3 }
  slot-label: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.0 }
  pill: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  band: 0px
  now-tag: 0px
  bar: 2px
  strip-pill: 8px
  sheet-top: 46px
  cta: 9999px
spacing:
  margin: 26px
  strip-margin: 15px
  strip-gap: 8px
  band-header: 32px
  sheet-padding: 42px
  cta-inset: 66px
  cta-height: 60px
---

# Design System: Vesper Strata (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Vesper Strata looks like standing outside twenty minutes after sunset. The whole screen is **one sky**: a vertical gradient from deep indigo (`#1D2134`) through slate violet (`#57566F`) to a dusty rose-brown horizon (`#8E7568`). About 150 small stars — white and pale blue — thin out toward the horizon, and two or three soft moonlit clouds drift in from the edges. Nothing is boxed; the city, temperature and air quality are written straight onto the sky in white.

The signature move is **strata**: instead of cards, data lives in full-bleed bands of translucent black (22%, or 34% for band headers) with square ends, so the gradient keeps glowing through. Between bands sit slim 30pt **blue strip pills** — the only saturated colour on the canvas.

Hierarchy comes from weight contrast: a 98pt ultra-light temperature, a regular **underlined** city name, small medium-weight capitals for labels. For focused moments a **near-black sheet** (`#06080A`, 93–95%) rises from the bottom with oversized 46pt top corners, a light eyebrow over a heavy title, and a full-capsule blue CTA.

**Key Characteristics:**
- One continuous five-stop dusk gradient; stars fade out by ~74% of screen height
- Blurred Canvas clouds: dark underside, lavender-grey body, white moonlit crowns
- Ultra-light 98pt temperature with a 156pt hairline between "Feels Like" and High/Low
- Underlined city name; thin target and solid gear glyphs in the corners
- Full-bleed translucent black bands with square corners — no cards, shadows or borders
- Square blue tag behind the "NOW" label; blue strip pills with an orange star badge
- Near-black sheet with 46pt top radii, light + heavy title, 60pt capsule CTA

## 2. Color Palette & Roles

### Sky
- **Zenith** `#1D2134` → **High** `#3A3D58` (26%) → **Mid** `#57566F` (52%) → **Low** `#6F6173` (76%) → **Horizon** `#8E7568`. The only background on forecast screens.
- **Storm variant** (cover): `#0C1519` → `#1D3239` → `#2B444B`, with vertical rain streaks (`#CFE6EC`, 3–12%).

### Strata, sheet & ink
- **Band** black 22% for data strips; **Band deep** black 34% for 32pt headers.
- **Sheet** `#06080A` at 93–95%; a very faint lightning trace (5–7%) may cross it, never strong enough to compete with copy.
- **Hairline** white 28%: hero divider, trio separators, chart baselines.
- **Ink** white at 100% (primary), 78% (lows, secondary readings), 52% (notes, pipes).

### Accent discipline
- **Blue** `#2F80F2`: strip pills, capsule CTA, NOW tag, rain bars ≥ 50%, curve stroke, AQI arc. Never text.
- **Blue soft** `#8DBBFF` and **Peach** `#F2C2A0`: chart fills only.
- **Star badge** `#F6A52B`: only the tiny star-in-circle on pills and the target glyph.

Contrast: white on a band over Mid sky ≈ 9:1; on Horizon ≈ 4.2:1, so text over the lowest strata stays ≥ 15pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Hero | SF Pro | 98pt | UltraLight | Current temperature with degree sign |
| Figure | SF Pro | 46pt | UltraLight | Stat trio numerals, AQI at 34pt |
| City | SF Pro | 31pt | Regular, underlined | Location in the top chrome |
| Sheet title | SF Pro | 28–31pt | Heavy | Second line of a sheet heading |
| Sheet eyebrow | SF Pro | 24–26pt | Light | First line of a sheet heading; cover wordmark is 44pt Thin |
| Sheet body | SF Pro | 17–21pt | Bold | One promise sentence, left aligned |
| Band title | SF Pro | 16pt | Semibold | Band headers, condition caption |
| Body | SF Pro | 15pt | Regular | Feels Like, High/Low, labels |
| Slot label | SF Pro | 13pt | Medium (Bold when NOW) | `7 PM`, `FRI | 4` in capitals |
| Pill / CTA | SF Pro | 15 / 18pt | Semibold | Strip pills / capsule button |

Principles: weight, not colour, makes hierarchy. Lowercase conditions ("broken clouds"), capital slot labels, title-case pills. Highs are bold, lows regular at 78%, separated by a thin pipe.

## 4. Component & Surface Craft

- **Top chrome**: 44pt row, 26pt margins. Light `target` glyph with a 12pt orange star badge, centred magnifier + underlined city, filled gear. Condition caption 3pt below, semibold 16.
- **Hero stack**: temperature, Feels Like, 156×1pt hairline, High/Low pair, then the AQI reading 18pt below and the pollutant line.
- **Hourly band**: 106pt, black 22%, five equal columns: label, 24pt light glyph, semibold temperature. NOW gets a blue rectangle (7/2pt padding, 0 radius).
- **Strip pill**: 15pt margins, 30pt tall, 8pt radius, blue; star badge + semibold 15 label; 8pt above and below.
- **Daily row**: 96pt, directly on the sky: `SAT | 5`, glyph, `59° | 54°`.
- **Band header**: 32pt, black 34%, semibold title left, 13pt muted note right.
- **Bottom sheet**: 46pt continuous top corners, bleeds past the home indicator. Glyph + light/heavy title, bold body, glyph grid, capsule CTA inset 66pt.

## 5. Layout, Spacing & Rhythm

- Margins: 26pt chrome, 15pt strip pills, 16–20pt band content, 32–42pt sheet content.
- Main-screen order is fixed: chrome → hero → hourly band → pill → daily row → pill → report band. Flexible space sits only around the hero so the clouds have room.
- Bands are flush to both screen edges; only pills, bars and the sheet top have a radius.
- Columns are equal fractions of the width (5 time slots, 7 weekdays, 3 for trios).
- The sheet covers 60–68% of the screen; the sky above holds one statement.

## 6. Data, Media & Interactive States

- **Temperature range**: a 3pt white-10% track, 92pt tall, with a 9pt capsule from low to high filled peach → soft blue; high above, low below at 78%.
- **Rain bars**: 24 hourly bars, 2pt radius, max 62pt; blue when ≥ 50%, soft blue 55% otherwise; hairline baseline and five time ticks.
- **AQI arc**: 116pt half-ring, 5pt round-cap stroke, white-16% track, blue progress, ultra-light value centred.
- **Day curve**: 2.5pt blue smoothed line over a blue 34% → 0% fill; white 3pt points, the peak enlarged to 5pt with a halo ring.
- **Sky art**: stars and clouds are drawn in Canvas from a fixed seed, so every render is identical.
- **States**: now/selected = blue square tag; pressed pills dim to 85%; locked features lead with the star badge.

## 7. Do's & Don'ts

**Do**
- Let the gradient show through every surface; keep bands translucent.
- Keep the temperature ultra-light and the largest thing on screen.
- Underline the city name and keep it centred.
- Use blue for at most two strip pills plus one tag per screen.
- Draw glyphs as white outlines at light or thin weight.

**Don't**
- Don't use rounded cards, drop shadows or borders on forecast screens.
- Don't tint text blue or orange; text is white at 100 / 78 / 52%.
- Don't use filled multicolour weather icons.
- Don't flatten the sky to one colour or add a hue such as green or magenta.
- Don't round the NOW tag or the bands.
