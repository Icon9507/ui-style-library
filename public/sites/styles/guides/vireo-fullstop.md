---
version: alpha
name: Vireo Fullstop
description: "A dark, confident music style: a charcoal-to-black diagonal canvas, one vivid leaf green, and a giant two-line bold wordmark — first line green, second line white, closed by a green full stop. Flat graphite fields and cards with no borders, squared-off 12pt green buttons, a green pill for the selected tab, and procedural duotone cover art as the only other colour."
colors:
  primary: "#18CC5C"
  accent: "#18CC5C"
  dark:
    canvas-top: "#1B1D1C"
    canvas-mid: "#0E0F0E"
    canvas-bottom: "#040504"
    surface: "#1F2120"
    surface-high: "#2A2D2B"
    hairline: "#FFFFFF12"
    green: "#18CC5C"
    green-deep: "#0E7F3A"
    green-well: "#10291A"
    ink: "#FFFFFF"
    secondary: "#A9ADAA"
    tertiary: "#6C716E"
    on-green: "#FFFFFF"
  light:
    canvas-top: "#F6F7F6"
    canvas-mid: "#F0F2F0"
    canvas-bottom: "#E8EBE8"
    surface: "#FFFFFF"
    surface-high: "#E3E6E3"
    hairline: "#0000000F"
    green: "#0FA94A"
    green-deep: "#0B7A36"
    green-well: "#DDF5E5"
    ink: "#0B0C0B"
    secondary: "#5A5F5B"
    tertiary: "#8F948F"
    on-green: "#FFFFFF"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 84px, fontWeight: 700, lineHeight: 0.86, letterSpacing: -1.7px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  greeting: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 1.2px }
  track-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  row-meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  bar: 3px
  thumb: 8px
  field: 12px
  button: 12px
  art: 12px
  card: 16px
  hero-art: 18px
  tab-pill: 9999px
  avatar: 9999px
spacing:
  margin: 20px
  cover-margin: 28px
  card-padding: 18px
  row-height: 58px
  field-height: 54px
  button-height: 56px
  section-gap: 24px
  tile-gap: 12px
  tab-pill-height: 44px
---

# Design System: Vireo Fullstop (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the canonical mode.

## 1. Visual Theme & Atmosphere

The canvas is a diagonal wash from warm charcoal (`#1B1D1C`, top-left) to near-black (`#040504`, bottom-right). On it sits a **giant two-line bold wordmark**: the first line in leaf green, the second in white, closed by a **green full stop**. That punctuation mark is the brand; it reappears after "November" on the stats screen and after the track title on the player.

Fields, cards and the mini player are flat graphite slabs (`#1F2120`) with no borders and no shadows — depth comes only from the one-step lightness difference. Green (`#18CC5C`) is the single chrome colour and it always means *alive*: the primary button, the playing bar, the selected tab, a rising chart position. The only other colour is content: procedural duotone cover art.

**Key Characteristics:**
- Two-line SF Pro Bold wordmark, 50–84pt, line height 0.86: green line, white line, green full stop
- One accent only: leaf green `#18CC5C`; white label on green fills
- Squared-off green button: full width, 56pt tall, 12pt radius — never a full capsule
- Tab bar without a plate: three grey glyphs plus one green pill (`#10291A` well, green glyph + label)
- Procedural duotone cover art; a soft green glow only under the hero artwork

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#1B1D1C → #040504`: the only background, always the diagonal gradient.
- **Surface** `#1F2120`: search and name fields, cards, mini player, segmented control plate, up-next slab.
- **Surface High** `#2A2D2B`: progress tracks, inactive chart bars, share-bar tracks.
- **Hairline** white 7%, 0.5pt: only as the edge of cover art.

### Ink
- **Ink** `#FFFFFF`: second wordmark line, titles, figures, transport glyphs.
- **Secondary** `#A9ADAA`: artists, units, unselected tab glyphs, the greeting name.
- **Tertiary** `#6C716E`: placeholders, timestamps, axis labels, disclaimers, Restore / Skip.

### Green discipline
- **Green** `#18CC5C`: first wordmark line, full stop, button and play fills, progress, peak bar, #1 rank, links, positive deltas.
- **Green Deep** `#0E7F3A`: secondary data emphasis — weekend bars, share bars for ranks 2–3.
- **Green Well** `#10291A`: tinted plate behind the selected tab, segment and liked heart.
- Negative or flat movement is tertiary grey, never red. There is no second accent.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 84pt | 700 | −1.7 | Cover: "Vireo / Music." |
| Wordmark Small | SF Pro | 50pt | 700 | −1.0 | Screen titles: "Your / November." |
| Figure | SF Pro | 54pt | 700 | −1.2 | Hero stat numeral, monospaced digits |
| Greeting | SF Pro | 34pt | 700 | +1.2 | "Hi There," in green |
| Track Title | SF Pro | 32pt | 700 | −0.5 | Now-playing title + green full stop |
| Section | SF Pro | 20pt | 700 | 0 | Group heads; green 14pt link opposite |
| Button | SF Pro | 19pt | 700 | 0 | Green button label |
| Row Title | SF Pro | 16pt | 600 | 0 | Tracks, artists, albums |
| Row Meta | SF Pro | 13.5pt | 400 | 0 | Artist, genre, play counts |
| Caption | SF Pro | 12pt | 500 | 0 | Axis, timestamps, "Up next" |

Principles: one family, two extremes — huge bold display against small quiet metadata. Title Case for the wordmark, greeting and buttons; sentence case for everything else; no all-caps. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Wordmark block**: two stacked lines, line spacing −14% of size, left aligned; the full stop is its own green run. One per screen.
- **Green button**: full width, 56pt, 12pt continuous radius, flat `#18CC5C`, white bold label. Pressed: 90% opacity, scale 0.98. One per screen.
- **Field**: Surface slab, 54–58pt tall, 12pt radius, 18–20pt inner padding; green SF Symbol, then tertiary placeholder. Focus: 1pt green stroke.
- **Cover art**: square, 12pt radius (8pt for thumbs, 18pt for the hero); artist avatars are the same art in a circle.
- **Mini player**: Surface slab, 14pt radius, 46pt thumb, title/artist, pause + forward glyphs, a 2.5pt green progress line along its bottom edge.
- **Tab bar**: no plate. Selected item is a 44pt Green Well capsule with green glyph + 15pt bold label; the other three are bare secondary glyphs.
- **Top chrome**: no navigation bar; a bare hamburger glyph top-left, an optional Surface capsule top-right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; the cover and player use 24–28pt for a calmer measure.
- Cover: wordmark just above the vertical centre; form stack 64pt under the lead line; a faint green equalizer strip fades out at the bottom.
- Feed: greeting → search → 132pt album tiles bleeding off the right edge → chart rows at 58pt; section gap 24pt.
- Stats: one hero card, two equal tiles (12pt gap), then a ranked list.
- Player: large square artwork, title 24pt below, scrubber, a 72pt green play circle, up-next slab pinned to the bottom.
- Rows have no separators; the 58pt rhythm does the dividing.

## 6. Data, Media & Interactive States

- **Daily bars**: 30 bars, 4pt gaps, 3pt radius, max 84pt tall. Default Surface High; weekends Green Deep; the single peak day full Green. A centred caption names the peak.
- **Delta**: up-right arrow + "12% vs Oct" in green 13pt semibold; declines in tertiary grey.
- **Chart movement**: 8pt filled triangle + number; up is green, down and unchanged ("–") are tertiary.
- **Share bars**: 72 × 5pt capsules on a Surface High track; rank 1 Green, others Green Deep.
- **Scrubber**: 4pt track, green fill, 13pt white knob; elapsed and remaining times in tertiary 12.5pt.
- **Toggles**: active shuffle / liked heart turn green; inactive stay secondary.

## 7. Do's & Don'ts

**Do**
- End every display headline with the green full stop.
- Keep the wordmark's order: green line first, white line second.
- Let cover art be the only source of non-green colour.
- Reserve full Green for one "alive" thing per region — the peak, the #1, the playing state.

**Don't**
- Don't use pure `#000000` as a flat background or add borders to cards and fields.
- Don't round the primary button into a capsule; it is a 12pt-radius bar.
- Don't introduce red, amber or blue status colours — grey is the opposite of green here.
- Don't use more than one wordmark block or one green button on a screen.
