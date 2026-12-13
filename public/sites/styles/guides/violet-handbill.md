---
version: alpha
name: Violet Handbill
description: "A nightlife-poster iOS style: true-black canvas warmed by faint violet, pink and amber corner glows and a whisper of vertical pinstripes; smoked-glass cards with white hairlines; heavy white SF Pro headlines. One violet→pink→peach→amber sweep is the only colour in the chrome — it fills the primary button, outlines whatever is selected, and lights a single bar or step."
colors:
  primary: "#F7519F"
  accent: "#8F5BFF"
  dark:
    canvas: "#000000"
    dock: "#15131A"
    glass: "#FFFFFF12"
    glass-strong: "#FFFFFF1F"
    hairline: "#FFFFFF1C"
    track: "#FFFFFF29"
    ink: "#FFFFFF"
    secondary: "#FFFFFFA3"
    tertiary: "#FFFFFF66"
    sweep-violet: "#8F5BFF"
    sweep-pink: "#F7519F"
    sweep-peach: "#FF9A6C"
    sweep-amber: "#FFD166"
  light:
    canvas: "#FBF9FD"
    dock: "#FFFFFF"
    glass: "#1B06380A"
    hairline: "#1B06381F"
    ink: "#120A1C"
    secondary: "#120A1CA3"
    tertiary: "#120A1C66"
typography:
  display: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  heading: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  scrawl: { fontFamily: New York, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  flyer: 5%
  icon-tile: 14px
  button: 16px
  card: 18px
  hero-card: 22px
  dock: 24px
  bar: 8px
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  card-gap: 12px
  grid-gap: 14px
  section-gap: 24px
  button-height: 58px
  dock-height: 66px
---

# Design System: Violet Handbill (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode is the designed mode; light values are a derived fallback.

## 1. Visual Theme & Atmosphere

Violet Handbill looks like a club wall at 1 a.m.: everything is black until a poster catches the light. The canvas is true black (`#000000`), not charcoal. Three very faint radial glows sit behind it — violet top-left, pink mid-right, amber mid-left — and the top 320pt carries 1pt vertical pinstripes at 3.5% white that fade to nothing.

On that wall sit **smoked-glass cards**: 7% white fill, a 1pt 11%-white hairline, no shadow. Text is bold white SF Pro.

The signature is **the sweep**: one horizontal gradient, violet `#8F5BFF` → pink `#F7519F` → peach `#FF9A6C` → amber `#FFD166`. It is the only chrome colour, and it always means *this one*: the primary button, the border of the selected card, the filled check, the active step segment, the peak bar. Everything unselected stays monochrome glass. The flyers supply all other colour — acid yellow, tomato, pool blue, cream — and they are drawn full-saturation so they glow against the black.

**Key Characteristics:**
- True-black canvas with three low-opacity corner glows and fading pinstripes at the top
- Smoked-glass cards: white 7% fill + 1pt white 11% hairline, 18pt continuous radius, no shadow
- One four-stop sweep (violet → pink → peach → amber) reserved for the selected / primary element
- Primary button: 58pt tall, 16pt radius, sweep fill, 1pt white 55% inner rim, pink glow beneath
- The chosen flyer floats forward with a 2pt sweep outline and pink halo; neighbours dim to ~32–60%
- One serif-italic "scrawl" line in sweep colour, tilted −4°, used once as a human aside

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#000000` — the only background.
- **Glass** white 7% — every card, chip, circular icon button.
- **Hairline** white 11% at 1pt — card borders and row separators.
- **Dock** `#15131A`, fully opaque — the tab bar only, so scrolling content never ghosts through the labels.

### Ink
- **Ink** `#FFFFFF` — headlines, figures, option titles, button labels.
- **Secondary** white 64% — subtitles, option descriptions, tile labels.
- **Tertiary** white 40% — metadata, axis labels, inactive tab labels, "Skip for now".

### The sweep
- Stops in order: `#8F5BFF`, `#F7519F`, `#FF9A6C`, `#FFD166`. Horizontal on buttons, borders, chips and progress; diagonal (top-left → bottom-right) on icon tiles, checks, avatar; vertical with amber on top for chart bars.
- As a text fill it is allowed only on tiny emphatic strings: an eyebrow, a delta, the scrawl line.
- Glow: pink at 35–55%, r22–34, only under the primary button, hero flyer and peak bar.

Flyer artwork is content, not chrome: any palette, but 3–4 flat colours each so thumbnails read at 42pt wide.

Contrast: Ink on Canvas 21:1; Secondary ≈ 9:1; Tertiary ≈ 4.6:1 (metadata only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 36pt | 700 | −0.8 | Cover headline, centred, 2 lines |
| Title | SF Pro | 32pt | 700 | −0.6 | Screen titles on feed / insights |
| Figure | SF Pro | 52pt | 700 | −1.5 | The one hero number, monospaced digits |
| Heading | SF Pro | 20pt | 700 | 0 | Section heads, featured name |
| Option title | SF Pro | 18pt | 600 | 0 | Selectable card title |
| Body | SF Pro | 16pt | 400 | 0 | Cover subtitle, 64% white |
| Meta | SF Pro | 14pt | 400–600 | 0 | Descriptions, chips |
| Eyebrow | SF Pro | 11pt | 700 | +0.8 | One caps label per card, sweep fill |
| Scrawl | New York italic | 18pt | 600 | 0 | Single hand-written aside |

Principles: bold and plain. No thin weights, no all-caps headlines. Figures always use `.monospacedDigit()`. Type inside a flyer is free and scales with its width.

## 4. Component & Surface Craft

- **Glass card**: 18pt continuous radius (20–22pt for hero cards), 7% white fill, 1pt hairline. Padding 14pt; 18pt on the hero.
- **Selectable option card**: 58–62pt icon tile on the left (14pt radius; sweep-filled when selected, 8% white otherwise), title + one-line description, 32pt selection mark on the right. Selected adds the sweep tint and 1.5pt sweep border.
- **Selection mark**: 32pt circle. Off = 5% white fill + 1.5pt 28% white ring. On = diagonal sweep fill, white 85% ring, heavy white check.
- **Primary button**: full width, 58pt, 16pt radius, sweep fill, 1pt white 55% rim, shadow `pink 35% / r22 / y8`. Label is always text + `arrow.right`. One per screen.
- **Flyer**: aspect 0.72, corner radius 5% of width. Hero treatment: 2pt diagonal sweep outline + pink halo + a tight black drop shadow. Supporting flyers get a black 38% veil or 32% opacity.
- **Chips**: 36pt capsule. Selected = sweep fill with white 50% rim; others = glass + hairline, secondary label.
- **Dock**: floating, 20pt side margins, 66pt tall, 24pt radius, four items; active glyph in sweep with white label.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; grid gutter 14pt; cards 12pt apart; sections 22–24pt apart.
- Cover and detail are centred: step bar on top, artwork, headline, button pinned 8pt above the home indicator.
- Browsing screens are left-aligned: 32pt title + 14pt subtitle, then a featured selected card, a chip rail, and a two-column grid of glass tiles (8pt inner padding around the flyer).
- Bottom scroll inset ≥ 110pt so the dock never covers a caption.

## 6. Data, Media & Interactive States

- **Bar chart**: seven bars, 8pt radius, 10pt gaps. Inactive = 14% white. The peak day alone uses the vertical sweep with a pink glow and its value printed above in 11pt bold. Three 1pt gridlines at 7% white; no axis numbers.
- **Delta**: `arrow.up.right` + percentage in sweep, followed by tertiary "vs last week". Never red or green.
- **Rank rows**: 42pt flyer thumbnail, title + monospaced count, tertiary location, then a 4pt progress capsule — sweep for rank one, 42% white for the rest, on a 10% track.
- **Step bar**: 5pt capsules, 6pt gaps; completed segments sweep, pending 16% white.
- **Pressed**: scale 0.98, glow removed.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let the glows stay barely perceptible.
- Use the sweep for exactly one selected or primary thing per group.
- Give the chosen flyer the outline and halo, and visibly dim its neighbours.

**Don't**
- Don't fill large surfaces or body text with the sweep.
- Don't add drop shadows to glass cards — the hairline is the edge.
- Don't introduce a second accent (no blue links, no green success, no red deltas).
- Don't show two sweep buttons on one screen.
