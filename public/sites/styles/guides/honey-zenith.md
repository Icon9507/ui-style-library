---
version: alpha
name: Honey Zenith
description: "A sun-drenched iOS style: one full-bleed sunset gradient (amber to coral to plum) behind every screen, bold white SF Pro set straight onto the colour, and only two kinds of object on top — pure white squircle tiles that carry dark plum ink, and frosted white-glass panels that carry white text. Every primary action is the same white capsule with ink label. Numbers are big, rounded and warm."
colors:
  primary: "#FF4D4D"
  accent: "#FF9F1C"
  dark:
    canvas-top: "#FF7A2F"
    canvas-glow: "#FF9F1C"
    canvas-mid: "#FF4D4D"
    canvas-low: "#E5405E"
    canvas-bottom: "#A6477A"
    surface: "#FFFFFF"
    glass: "#FFFFFF29"
    glass-stroke: "#FFFFFF47"
    on-canvas: "#FFFFFF"
    on-canvas-soft: "#FFFFFFC7"
    on-canvas-faint: "#FFFFFF8C"
    ink: "#2B1220"
    secondary: "#7A5B68"
    tertiary: "#B9A4AD"
    well: "#FFF1EA"
    well-strong: "#FFE1D2"
    warm-fill-top: "#FFA51F"
    warm-fill-bottom: "#FF4D4D"
    shadow: "#7A1235"
typography:
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 118px, fontWeight: 700, lineHeight: 0.95, letterSpacing: -4px }
  timer: { fontFamily: SF Pro Rounded, fontSize: 66px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  card-figure: { fontFamily: SF Pro Rounded, fontSize: 52px, fontWeight: 700, lineHeight: 1.0 }
  display: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  pill: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.4px }
  tab: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  cover-tile: 36px
  card: 32px
  glass: 30px
  row: 26px
  icon-tile: 15px
  bar: 11px
  pill: 9999px
  chip: 9999px
spacing:
  margin: 22px
  card-padding: 20px
  row-gap: 10px
  card-gap: 14px
  section-gap: 28px
  tile-gap: 20px
  pill-height: 58px
  row-height: 76px
  chip-height: 34px
  tab-height: 64px
---

# Design System: Honey Zenith (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The app runs with `.preferredColorScheme(.dark)` so the status bar is white on the gradient.

## 1. Visual Theme & Atmosphere

Honey Zenith looks like the last warm hour on a beach towel. Every screen sits on the same **full-bleed sunset gradient**: tangerine `#FF7A2F` at the top with an amber `#FF9F1C` glow radiating from the top-left corner, melting through coral `#FF4D4D` at about a third, rose `#E5405E` at two thirds, and settling into dusty plum `#A6477A` at the home indicator. There is no neutral background anywhere — colour is the canvas.

On that canvas only two materials exist. **White tiles** are opaque `#FFFFFF` squircles with a warm plum-tinted drop shadow; they hold dark plum ink `#2B1220` and are where anything you tap or read closely lives. **White glass** is a 16% white fill with a 1pt 28% white stroke; it holds white text and is where ambient data lives (the hourly UV strip, chips, the tone ladder). Type set directly on the gradient is always white, bold and unapologetically large.

The mood is friendly, confident and hot: heavy weights, rounded numerals, generous radii, a 2×2 grid of illustrated tiles as the cover emblem, no hairlines, no greys.

## 2. Color Palette & Roles

### Canvas
- **Tangerine** `#FF7A2F` / **Amber glow** `#FF9F1C`: top of screen; the glow is a radial from the top-left corner, radius ≈ 430pt.
- **Coral** `#FF4D4D`: the dominant mid tone and the brand colour.
- **Rose** `#E5405E` → **Plum** `#A6477A`: the lower third; gives white CTAs their contrast.

### On-canvas
- **White** `#FFFFFF`: headlines, hero figures, glass chip labels, ring progress.
- **White 78%**: sub-lines, eyebrows, secondary data.
- **White 55%**: inactive hour labels, page dots.
- **Glass** white 16% + stroke white 28%.

### On-tile
- **Ink** `#2B1220`: titles and figures on white; also the small solid "Start" capsule.
- **Secondary** `#7A5B68`: meta lines, units.
- **Tertiary** `#B9A4AD`: scheduled times, inactive tabs, future steps.
- **Blush** `#FFF1EA`: icon-tile wells, delta tags, empty bars.
- **Peach** `#FFE1D2`: past bars, progress tracks.
- **Warm fill** `#FFA51F` → `#FF4D4D`: today's bar, the active icon tile, the selected tab, progress segments.

Contrast: Ink on white 17.2:1; white on coral mid-canvas ≈ 3.4:1, so on-canvas text is never below 14pt semibold and body copy stays at 17pt. No red/green semantics — the palette is the sun.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Pro Rounded | 118pt | 700 | −4 | Live UV index on Today |
| Timer | SF Pro Rounded | 66pt | 700 | −1.5 | Session countdown, monospaced digits |
| Card Figure | SF Pro Rounded | 52pt | 700 | 0 | Weekly sun time; units at 22pt secondary |
| Display | SF Pro | 38pt | 700 | −0.6 | Cover headline, centred, two lines |
| Title | SF Pro | 34pt | 700 | −0.6 | Screen title on canvas |
| Section | SF Pro | 22pt | 700 | −0.3 | Group heads on canvas and glass |
| Pill | SF Pro | 18pt | 600 | 0 | White capsule label |
| Row Title | SF Pro | 17pt | 600 | 0 | Routine rows, nav title |
| Body | SF Pro | 17pt | 400 | 0 | Cover subtitle, line spacing +3 |
| Meta | SF Pro | 14pt | 500 | 0 | Row details, captions |
| Eyebrow | SF Pro | 12pt | 700 | +1.4 | `UV INDEX`, `BACK SIDE`; caps, sparingly |
| Tab | SF Pro | 15pt | 600 | 0 | Selected tab label only |

Principles: words are SF Pro, numbers are SF Pro Rounded. Weight never drops below medium on the gradient. All-caps appears only as a 12pt eyebrow next to a giant numeral.

## 4. Component & Surface Craft

- **Cover tile**: 122pt white squircle, 36pt radius, 20pt gaps in a 2×2 grid. Each holds one Canvas illustration — rayed sun, tilted SPF bottle, sunglasses on a peach wash, sun setting into a plum sea — clipped to the tile.
- **White capsule CTA**: full width minus 22pt margins, 58pt tall, white, ink 18pt semibold label, shadow `#5A0F30 28% / r20 / y10`. Optional leading SF Symbol at 16pt bold.
- **Routine row**: white, 26pt radius, 76pt tall, 14pt inner padding. 48pt blush icon tile (15pt radius, coral glyph) + title/meta + trailing state. Done rows drop to 86% white with strikethrough; the next row gets a warm-fill icon tile and an ink "Start" capsule.
- **White card**: 32pt radius, 20–22pt padding, used for charts and the session plan.
- **Glass card**: 30pt radius, 18–20pt padding, 1pt stroke. White text only.
- **Glass chip**: 34pt capsule, 13pt horizontal padding, 12pt bold glyph + 14pt semibold label.
- **Tab capsule**: floating white capsule, 6pt inner padding, 52pt items. Selected item stretches and fills with warm gradient, white glyph + label; others are 58pt wide tertiary glyphs.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; card gap 14pt; row gap 10pt; section gap 28pt.
- Cover is vertically centred: tile grid, 46pt, headline, 16pt, subtitle; CTA pinned 18pt above the secondary text link.
- Scroll content keeps a 120pt bottom inset so the tab capsule never covers a row. The scroll view is also masked with a 72pt fade ending 44pt above the safe-area bottom, so rows dissolve before reaching the capsule instead of peeking out behind or below it.

## 6. Data, Media & Interactive States

- **Hourly UV strip** (glass): 16pt-wide capsules, height = UV × 7 + 10pt, white 32%; the current hour is solid white with a bold "Now" label.
- **Week bars** (white card): 22pt wide, 11pt radius. Past days peach, today warm fill with its value above in coral, rest days an 8pt blush stub.
- **Delta tag**: 28pt blush capsule, coral arrow + value. Always phrased as time, never a percentage colour code.
- **Tone ladder**: six 34pt skin-tone swatches from `#F6DCC6` to `#8C5230`; the current one sits inside a 46pt 2.5pt white ring. Under it a 3pt white spline with a white 30% → 0% area and a haloed end point.
- **Session dial**: 60 Canvas ticks (major every 5th), lit white 95% up to progress and 30% after; inside it a 16pt ring, track white 20%, progress solid white with round caps and a soft white glow.
- **Pressed**: tiles and pills scale to 0.97; glass brightens to 24% white. **Disabled**: white tile at 60% opacity, never grey.

## 7. Do's & Don'ts

**Do**
- Keep the gradient uninterrupted from status bar to home indicator on every screen.
- Put tappable, readable content on white tiles and ambient data on glass.
- Use rounded bold numerals and let one number dominate each screen.
- Use exactly one white capsule CTA per screen.
- Keep the warm fill for the single current thing inside a white surface.

**Don't**
- Don't introduce grey, black or system grouped backgrounds; there is no neutral canvas.
- Don't put coloured text on the gradient — on-canvas type is white at 100/78/55% only.
- Don't use hairline separators or thin font weights; separation comes from gaps and shadows.
- Don't tint the CTA; it is always white with ink text.
- Don't signal UV risk with red/green; use the number, the word and bar height.
