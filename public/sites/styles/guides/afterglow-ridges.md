---
version: alpha
name: Afterglow Ridges
description: "A dark-led dusk iOS style: a sand-to-umber gradient sky closed by stacked ridge silhouettes under a low sun, with frosted glass cards floating over it. Everything stays inside the sky's own amber-to-umber ramp; the only opaque object is one full-width cream capsule, echoed by a single haloed cream dot on the point that matters."
colors:
  primary: "#FFFFFF"
  accent: "#FFF1DC"
  light:
    canvas: "#FEF4E8"
    surface: "#FFFFFFB3"
    chip-active: "#3A1A0C1F"
    hairline: "#EBDCCB"
    ink: "#3A1A0C"
    secondary: "#6B4A38"
    tertiary: "#A08672"
    cta: "#3A1A0C"
    cta-ink: "#FFF1DC"
    marker: "#C18D62"
  dark:
    canvas-top: "#B98052"
    canvas-mid: "#744122"
    canvas-low: "#4E230C"
    canvas-floor: "#33110A"
    sky-mauve: "#5F4E59"
    sky-amber: "#C18D62"
    sky-glow: "#F2C88F"
    ridge-far: "#CB9566"
    ridge-near: "#381708"
    surface: "#FFFFFF1F"
    chip-active: "#FFFFFF57"
    image-capsule: "#2A0F0699"
    rim: "#FFFFFF6B"
    hairline: "#FFFFFF2E"
    ink: "#FFFFFF"
    text: "#FFFFFFDB"
    secondary: "#FFFFFFA3"
    bar: "#FFFFFF38"
    cta: "#FFF1DC"
    cta-pressed: "#FFE2B0"
    cta-ink: "#3A1A0C"
typography:
  display: { fontFamily: Avenir Next, fontSize: 58px, fontWeight: 700, lineHeight: 52px, letterSpacing: -1.4px }
  figure: { fontFamily: Avenir Next, fontSize: 96px, fontWeight: 700, lineHeight: 92px, letterSpacing: -3px }
  title: { fontFamily: Avenir Next, fontSize: 38px, fontWeight: 700, lineHeight: 42px, letterSpacing: -0.8px }
  detail-title: { fontFamily: Avenir Next, fontSize: 32px, fontWeight: 700, lineHeight: 36px, letterSpacing: -0.6px }
  dial-figure: { fontFamily: Avenir Next, fontSize: 40px, fontWeight: 700, lineHeight: 44px, letterSpacing: -0.8px }
  tile-figure: { fontFamily: Avenir Next, fontSize: 20px, fontWeight: 600, lineHeight: 24px, letterSpacing: -0.2px }
  card-title: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 600, lineHeight: 21px, letterSpacing: 0px }
  body: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 400, lineHeight: 22px, letterSpacing: 0px }
  button: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 500, lineHeight: 22px, letterSpacing: 0px }
  kicker: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 600, lineHeight: 14px, letterSpacing: 1.4px }
  meta: { fontFamily: Avenir Next, fontSize: 13px, fontWeight: 400, lineHeight: 17px, letterSpacing: 0px }
  chart-label: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 500, lineHeight: 14px, letterSpacing: 0.2px }
rounded:
  bar: 11px
  image: 16px
  tile: 20px
  card: 26px
  hero-card: 28px
  chip: 9999px
  cta: 9999px
spacing:
  margin: 30px
  card-padding: 18px
  tile-gap: 10px
  grid-gap: 12px
  section-gap: 28px
  icon-button: 44px
  chip-height: 36px
  cta-height: 58px
---

# Design System: Afterglow Ridges (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

The hour after sunset. Never flat: a vertical dusk gradient runs sand `#B98052` → `#744122` → umber `#4E230C` → `#33110A`. Hero screens open onto a drawn sky (mauve-taupe `#5F4E59` → amber `#C18D62` → afterglow `#F2C88F` around a low sun) closed by 5–6 ridges darkening toward the viewer (`#CB9566` → `#381708`), each fading to haze at its foot.

Everything floating is **glass**: white 10–15 % with blur and a 1pt rim fading from white 42 % (top) to 10 % (bottom). No interface hue: the single exception is a **cream capsule** `#FFF1DC`, the only opaque object, and its echo — a cream dot in a soft halo on the one point that matters.

Mode: **dark-led** (canonical). Light (cream `#FEF4E8`, 70 % white panels, umber ink) is a secondary mode with identical structure.

**Key Characteristics:**
- Ridge stack under a low sun, tiny figure for scale, as constant backdrop
- Glass: white 12 % + `.ultraThinMaterial`, 1pt gradient rim, no shadow
- One cream capsule, 58pt, margin-to-margin — the single solid action and only shadow
- Cream dot 8–10pt + 24–28pt halo marks exactly one data point
- Avenir Next only: 58 Bold display, 38 Bold titles, one 96 Bold figure per screen
- Picture cards r16, dark-glass duration capsule bottom-left, title beneath
- 44pt glass icon circles, 36pt glass chips, floating 3-glyph tab capsule

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: display, titles, figures, tile values.
- **Text** white 86 %: subtitles, body.
- **Secondary** white 64 %: chart labels, captions, kicker, meta.
- **Hairline** white 18 %: card dividers, dashed gridlines, column separators.
- Light: `#3A1A0C` / `#6B4A38` / `#A08672`, hairline `#EBDCCB`.

### Surfaces
- **Canvas**: dusk gradient (stops 0/35/70/100 %).
- **Sky**: `#5F4E59 → #C18D62 → #F2C88F`; sun disc `#FCE7C8` with a 3× glow at 40 %.
- **Glass**: white 12 % (10 % over pictures, blur ≈ 20); chips 10 %, active 34 %.
- **Image capsule**: `#2A0F06` at 60 % + blur, white label.

### Accent discipline
- **Cream** `#FFF1DC` (pressed `#FFE2B0`): CTA, today's bar, marker dot + halo, dial sun. Label on cream `#3A1A0C`.
- Illustrations stay in the ramp; only the upper sky may tint mauve.
- No cool, green or red hues; status is white opacity.

Contrast: white on `#744122` ≈ 8.6:1; white 64 % on `#4E230C` ≈ 6:1; `#3A1A0C` on cream ≈ 14:1. Over bright sky: Bold ≥ 28pt or on glass.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 58pt | Bold | −1.4 | Cover headline, 2 lines |
| Figure | 96pt | Bold | −3 | One hero number; unit body secondary |
| Title | 38pt | Bold | −0.8 | Screen title |
| Detail title | 32pt | Bold | −0.6 | Item name on hero fade |
| Dial figure | 40pt | Bold | −0.8 | Time in glass card; `PM` 16 Medium |
| Tile figure | 20pt | DemiBold | −0.2 | Stat tiles, timing columns |
| Card title | 16–17pt | DemiBold | 0 | Picture titles, route row |
| Body | 16pt | Regular | 0 | Subtitles, descriptions |
| Button | 17pt | Medium | 0 | CTA label |
| Kicker | 11–12pt | DemiBold | +1.4 | ALL-CAPS date / eyebrow |
| Meta | 13pt | Regular | 0 | Captions, date ranges |
| Chart label | 11–12pt | Medium | +0.2 | Weekdays, gridline values |

All roles Avenir Next. Weight does the hierarchy; kicker is the only uppercase. Tiles use `.monospacedDigit()`; the hero figure stays proportional. **Chinese**: PingFang SC Semibold titles, Regular copy; display tracking −0.5, line height 1.2; kicker 12pt Medium, no tracking.

## 4. Component & Surface Craft

- **Glass card**: r26–28 continuous, 18pt padding, 1pt gradient rim; inner dividers 0.5pt hairline inset to padding.
- **Sunset dial card**: kicker, dial figure + `PM`; right a 90pt half-arc (1.5pt white 64 %) with the cream sun on it. Divider, then route row: glyph + card title, meta right.
- **Cream CTA**: capsule 58pt, `#FFF1DC`, `#3A1A0C` label; shadow `#1A0703` 35 % / r20 / y8; 24pt above the home indicator. One per screen.
- **Icon button**: 44pt glass circle, 20pt glyph; 12pt under status bar, 10pt apart.
- **Chips**: 36pt capsule, 16pt h-padding, 14 Medium, 8pt gap; active white 34 %. Detail info chips add a 14pt leading glyph.
- **Picture card**: 2-col grid, 12pt gutter, ~165pt r16 image; duration capsule 24pt, inset 8pt bottom-left; title 10pt below.
- **Stat tiles**: 3 equal, r20 glass, 14pt padding.
- **Highlight row**: r20 glass, 64pt; 36pt glass glyph circle, two-line label, value right.
- **Timing row**: r20 glass, 3 centred columns split by 0.5pt hairlines inset 14pt.
- **Tab capsule**: floating, centred, ~186×52pt glass, 3 glyph-only items, selected in white 34 % inner capsule.
- **Hero header**: illustration fills top ~330pt, fades over its last 80pt; title starts on the fade.

## 5. Layout, Spacing & Rhythm

- Margin 30pt; content width 342pt; glass cards span it.
- Cover: kicker 76pt from top, display 10pt below; sky owns the middle; dial card 16pt above CTA.
- List/stats: title 20pt under icon row, subtitle 6pt, chips 16pt, content 20pt below.
- Stats: figure 12pt under date range; chart card 20pt; tiles and highlight row 10pt apart.
- Section gap 28pt; 4pt grid.
- Bottom inset ≥ 110pt behind tab capsule or CTA.

## 6. Data, Media & Interactive States

- **Bars**: 7 pillars ~28pt wide, r11, white 22 %, no stroke; today cream with a blurred glow, value 6pt above; zero days 4pt stubs. Dashed 0.5pt gridlines; weekday initials below.
- **Elevation profile**: 2pt white line, fill white 30 % → 0, dashed min/max hairlines; peak = cream dot + halo, label above.
- **Pressed**: glass → white 20 %; CTA → `#FFE2B0`. **Selected**: white 34 %, never a hue.
- **Disabled**: 40 % opacity.
- **Empty**: one glass card on the ridges.
- **Motion**: 0.35s ease-out.

## 7. Do's & Don'ts

**Do**
- Always paint the dusk gradient and a ridge stack behind content.
- Keep every floating surface translucent glass with a top-bright rim.
- Use one cream capsule per screen and one cream marker per chart.
- Put picture titles beneath the image, duration capsule inside it.
- Let weight and size carry hierarchy within one sans.

**Don't**
- Never use flat single-colour pages or opaque panels.
- Never add a cool or green accent, or red/green status.
- Never put two cream capsules on one screen.
- Never put hard drop shadows under glass.
- Never outline bars.
- Never use photos or textures other than fine grain.
- Never print titles over a picture card.
