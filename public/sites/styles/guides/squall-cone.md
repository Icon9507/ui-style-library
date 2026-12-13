---
version: alpha
name: Squall Cone
description: "An airy, reassuring storm-tracking iOS style: a pale sky-blue canvas with soft cloud glows, frosted white glass cards with a bright white rim, navy bold headlines, and one cyan-to-azure gradient button with a trailing arrow. The hero is a pastel map carrying a vivid radar bloom (green through red) and a translucent white forecast cone. Red is reserved for the warning itself; gold appears only as laurels, stars and lightning."
colors:
  primary: "#2F7BF0"
  accent: "#E8392F"
  light:
    canvas: "#F1F6FE"
    canvas-deep: "#DCE9FB"
    sky-glow: "#C6DCF9"
    surface: "#FFFFFF"
    well: "#E4EAF2"
    navy: "#0C1E4A"
    ink: "#111827"
    secondary: "#5B6780"
    tertiary: "#93A0B8"
    cta-start: "#2FB4EA"
    cta-end: "#2F7BF0"
    warning: "#E8392F"
    gold: "#F2B01E"
    map-land: "#DFECDF"
    map-park: "#CFE4CF"
    map-water: "#B7D5F6"
    radar-green: "#3FB85C"
    radar-lime: "#9AD44A"
    radar-yellow: "#F7D63E"
    radar-orange: "#F59A2E"
    radar-red: "#E5432F"
  dark:
    canvas: "#0A1226"
    canvas-deep: "#0F1B38"
    sky-glow: "#1B3566"
    surface: "#16223F"
    well: "#22304F"
    navy: "#EAF1FF"
    ink: "#F3F6FC"
    secondary: "#A3B0CB"
    tertiary: "#6B7A99"
    cta-start: "#35BDF2"
    cta-end: "#3B86F7"
    warning: "#FF5A4F"
    gold: "#F7C243"
    map-land: "#182A33"
    map-park: "#1D3438"
    map-water: "#12305C"
    radar-green: "#3FB85C"
    radar-lime: "#9AD44A"
    radar-yellow: "#F7D63E"
    radar-orange: "#F59A2E"
    radar-red: "#E5432F"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  hero: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  laurel-figure: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  metric: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.1 }
  metric-unit: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.1 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  label: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.2 }
  map-label: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  legend: 14px
  chip: 21px
  cta: 22px
  tile: 26px
  card: 28px
  hero-card: 30px
  pill: 9999px
spacing:
  margin: 16px
  card-padding: 18px
  card-gap: 14px
  metric-gap: 10px
  chip-height: 42px
  cta-height: 58px
  action-height: 46px
  tab-height: 64px
---

# Design System: Squall Cone (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Squall Cone is a severe-weather tracker that refuses to look alarming. The canvas is a pale, slightly overcast sky — `#F1F6FE` washing into `#DCE9FB`, with large blurred glows of `#C6DCF9`, white and a breath of cyan, so the screen feels like light through thin cloud. Everything that carries information floats on **frosted white glass**: ultra-thin material, a 66% white wash, a crisp 1.2pt white rim and a wide, weak navy shadow.

The signature image is **the cone on the bloom**. A pastel map (sage land, powder-blue water, white roads) carries a radar bloom drawn as nested organic blobs — green, lime, yellow, orange, red — and over it a translucent white forecast sector with a solid white track, two time dots and an arrowhead. The map is quiet so the storm is the only saturated thing on screen.

Colour has strict jobs: navy speaks in headlines, the cyan→azure gradient is the single way forward, red belongs to the hazard, and gold is ceremonial (laurels, stars, lightning).

**Key Characteristics:**
- Sky canvas `#F1F6FE`/`#DCE9FB` with 80–90pt blurred glows; never flat white
- Glass cards: ultra-thin material + white 66% + 1.2pt white rim + shadow `navy 10% / r18 / y8`
- One gradient CTA: 58pt tall, 22pt continuous radius, centred label, arrow pinned right
- Radar bloom in five stops, 86% opacity, metaball-soft edges
- White forecast cone: 42% fill, 2pt white stroke, dashed time arcs at 40% and 70%

## 2. Color Palette & Roles

### Text
- **Navy** `#0C1E4A`: display titles, laurel figures, glass icon buttons.
- **Ink** `#111827`: card titles, metric values, chip labels.
- **Secondary** `#5B6780`: metric labels, subtitles, units.
- **Tertiary** `#93A0B8`: axis labels, unselected tabs, past times.

### Surfaces
- **Canvas** `#F1F6FE` → `#DCE9FB` diagonal, with glow blobs.
- **Glass** white 66% over material; rim white 95%.

### Action & status
- **CTA gradient** `#2FB4EA → #2F7BF0`, leading to trailing; shadow `#2F7BF0 32% / r16 / y10`.
- **Blue** `#2F7BF0`: selected tab, precipitation percentages, the "you" dot and its 20% halo.
- **Warning** `#E8392F`: badge, shelter capsule, live dot, peak-rate tag (11% tint behind red text).
- **Gold** `#F2B01E`: laurels (deepening to `#D98A0B` at the stem), stars, bolt glyph.

### Map & radar
- Radar ramp: `#3FB85C` → `#9AD44A` → `#F7D63E` → `#F59A2E` → `#E5432F`. The same ramp colours the nowcast bars so chart and map read as one language.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.6 | Screen titles in navy |
| Hero | SF Pro | 29pt | 700 | −0.5 | Cover promise, two centred lines |
| Laurel Figure | SF Pro | 34pt | 800 | 0 | Proof stats between laurels |
| Card Title | SF Pro | 19–21pt | 700 | 0 | Warning name, nowcast headline |
| Metric | SF Pro | 22pt | 700 | 0 | Values; unit follows at 14pt 500 |
| Button | SF Pro | 18 / 16pt | 600 | 0 | CTA / action capsules |
| Chip | SF Pro | 16pt | 600 | 0 | Location and layer chips |
| Label | SF Pro | 13.5pt | 400 | 0 | Metric captions in secondary |
| Tab | SF Pro | 11pt | 600 | 0 | Tab bar labels |

Principles: one family, weight does the work. Values are bold and short; units are lighter and sit on the same baseline. Sentence case throughout. All times and counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Glass card**: 28pt continuous radius (30pt for the hero warning card), 18pt padding, rim and shadow as above.
- **Warning card**: 44pt red badge (16% red halo ring, solid core, white tornado glyph), title + one-line cause, the 2×2 metric grid, then the action pair.
- **Action pair**: equal-width 46pt capsules, 10pt gap. Left solid red with a red 28% shadow; right Well fill with ink label.
- **Gradient CTA**: only one per screen, always at the bottom, 22pt side margins.
- **Legend pill**: 20pt-wide gradient capsules stacked with 3pt gaps inside a 14pt-radius glass sleeve.
- **Scrubber**: 48pt glass capsule — gradient play disc, 25 ticks (every fourth taller), a 3×22pt blue "now" tick, time and Live dot at the right.
- **Tab bar**: floating glass, 26pt radius, 6pt inner padding, four items; selected item gets a 20pt-radius blue 12% well.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (22pt for the cover CTA); card gap 14pt; card padding 18pt.
- Map screens are full bleed under the status bar with a white 55% → 0% fade over the top 150pt so chips stay legible.
- Reading order on the map: chips, legend and controls, storm, scrubber, warning card, tab bar. The storm sits at roughly 38% of screen height so the card never hides the cone tip.
- Keep 72pt clear at the bottom for the tab bar; on the detail screen the action pair replaces the tab bar.

## 6. Data, Media & Interactive States

- **Radar bloom**: each intensity is its own blurred-then-thresholded layer so cells merge organically; hot cores get a 26pt red disc with white ring and white centre.
- **Forecast cone**: sector from the storm origin (24pt white disc in a 44pt halo); the user pin is a deep-blue 26pt disc with white ring and location glyph inside a 52pt blue halo.
- **Nowcast bars**: 30 capsules at 3pt gaps, coloured by the radar ramp, over three 0.5pt gridlines; labels at Now / 15 / 30 / 45 / 60 min.
- **Path timeline**: passed stops are red dots joined by a red 50% line; the current stop is a blue dot in a halo with a blue caption; upcoming stops are hollow grey rings.

## 7. Do's & Don'ts

**Do**
- Keep the map pastel and let the radar ramp be the only saturated colour on it.
- Float every control on glass with the white rim; the rim is what separates glass from sky.
- Pair every value with its unit on one baseline, value bold, unit medium grey.

**Don't**
- Don't use red for anything that is not the active hazard or its action.
- Don't put more than one gradient CTA on a screen, and never tint it red.
- Don't use dark map tiles, heavy shadows or opaque grey cards — the style is weightless.
- Don't outline the forecast cone in colour — it is always white on the bloom.
