---
version: alpha
name: Hertz Mosaic
description: "A nocturnal audio style for iOS: a near-black canvas holding a staggered mosaic of tall landscape cards, each stamped with an ultra-thin, softly glowing frequency numeral ('4 Hz'). Rounded sans names the tracks, a quiet monospace carries captions and data, actions are hollow white-outlined capsules, and a single ember dot marks whatever is live right now."
colors:
  primary: "#F5F3EE"
  accent: "#E9B872"
  dark:
    canvas: "#050506"
    surface: "#111113"
    surface-hi: "#1A1A1D"
    player: "#17171A"
    hairline: "#FFFFFF24"
    card-edge: "#FFFFFF12"
    outline: "#FFFFFF6B"
    ink: "#F5F3EE"
    secondary: "#F5F3EE9E"
    tertiary: "#F5F3EE5C"
    ember: "#E9B872"
    scene-night: "#0E1730"
    scene-violet: "#3A2E6B"
    scene-moss: "#33483D"
    scene-amber: "#B9741C"
    scene-taupe: "#4A443D"
    scene-teal: "#072320"
typography:
  hero-numeral: { fontFamily: SF Pro, fontSize: 104px, fontWeight: 200, lineHeight: 1.0, letterSpacing: 0px }
  stat-numeral: { fontFamily: SF Pro, fontSize: 84px, fontWeight: 200, lineHeight: 1.0, letterSpacing: 0px }
  card-numeral: { fontFamily: SF Pro, fontSize: 42px, fontWeight: 200, lineHeight: 1.0, letterSpacing: 0px }
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 600, lineHeight: 1.1, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 600, lineHeight: 1.15 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 400, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 400, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro, fontSize: 9.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.3px }
  eyebrow: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.6px }
  caption: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 1.4px }
  tab: { fontFamily: SF Mono, fontSize: 9px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1px }
rounded:
  card: 22px
  panel: 22px
  thumb: 12px
  player: 30px
  chip: 9999px
  button: 9999px
spacing:
  margin: 16px
  detail-margin: 20px
  mosaic-gap: 10px
  column-stagger: 34px
  card-padding: 13px
  panel-padding: 18px
  button-height: 56px
  chip-height: 34px
  player-height: 60px
---

# Design System: Hertz Mosaic (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product name: **Noctave**, a binaural-tone library for sleep and focus.

## 1. Visual Theme & Atmosphere

Hertz Mosaic looks like a dark gallery wall hung with small lit windows. The canvas is near-black (`#050506`) and almost everything on it is a **tall landscape card**: a moon, a ridge at dusk, a snowed-in cabin, amber dunes, concentric taupe rings for pure tones. Cards sit in columns that never line up — each column starts at a different height — so the wall reads as a mosaic rather than a grid.

Every card carries the same stamp: an **ultra-thin frequency numeral** in the top-left (`4 Hz`, `19 Hz`), white, with a faint halo as if lit from behind. Beneath it, pinned to the bottom of the card, are a rounded-sans title and a tiny tracked uppercase tag line (`SLEEP · MUSIC`).

Chrome stays out of the way. Buttons are **hollow capsules** with a 1pt white outline and spaced uppercase labels. The only colour that is not a photograph is one **ember** (`#E9B872`) — it marks what is live: the playing dot, tonight's bar, the dominant band.

**Key Characteristics:**
- Near-black canvas `#050506`; no gradients on the canvas itself
- Staggered mosaic: 2 columns in the feed (second column dropped 34pt), 3 columns bleeding off both edges on the cover
- Tall cards, 22pt continuous radius, 0.5pt white-7% edge, full-bleed Canvas scene, top/bottom black scrims
- Thin numeral + `Hz` at 42pt weight 200 with a white 35% / r10 glow
- Hollow white-outline capsule buttons, 56pt tall
- One ember accent per screen, always meaning "now"

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#050506` — every screen background.
- **Surface** `#111113` — data panels and stat tiles; edge `white 7%` at 0.5pt.
- **Player** `#17171A`, fully opaque — the floating mini-player capsule.
- **Hairline** `white 14%` — chip outlines, dividers, inactive tracks.
- **Outline** `white 42%` — the hollow capsule button and the mini-player's pause ring.

### Text
- **Ink** `#F5F3EE` — titles, numerals, the selected chip fill, the play disc.
- **Secondary** Ink 62% — captions, sub-lines, timestamps.
- **Tertiary** Ink 36% — eyebrows, axis labels, unselected tabs.

### Accent
- **Ember** `#E9B872` — the live dot, the beat readout and its dashed envelope, the peak bars in the fingerprint, today's column. Never a button fill, never a large area.

### Scene pigments
Colour enters only through the card artwork: night navy `#0E1730`, cabin violet `#3A2E6B`, moss `#33483D`, dune amber `#B9741C`, tone taupe `#4A443D`, aurora teal `#072320`. Scenes are muted and low-contrast so the white numeral always wins.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero numeral | SF Pro | 104pt | 200 | 0 | Player frequency |
| Stat numeral | SF Pro | 84pt | 200 | 0 | Monthly listening time; units at 40pt secondary |
| Card numeral | SF Pro | 42pt | 200 | 0 | Every card; `Hz` at 86% of the digit size |
| Display | SF Pro Rounded | 34–36pt | 600 | 0 | Cover line, feed greeting |
| Title | SF Pro Rounded | 30pt | 600 | 0 | Track name on the player |
| Card title | SF Pro Rounded | 18pt | 400 | 0 | Two lines max, bottom of card |
| Tag | SF Pro | 9.5–10.5pt | 500 | +1.3 | `SLEEP · MUSIC`, uppercase |
| Eyebrow | SF Mono | 11pt | 500 | +1.6 | Dates, screen labels |
| Caption | SF Mono | 10.5–12.5pt | 400 | 0 | Sub-lines, times, notes |
| Button | SF Pro | 14pt | 400 | +1.4 | Uppercase capsule labels |

Principles: numbers are thin and large, words are small and soft.

## 4. Component & Surface Craft

- **Tone card**: 180–228pt tall, column width, 22pt continuous radius. Layers bottom to top: Canvas scene → vertical scrim (black 30% → 0% → 62%) → content with 13pt side padding, 9pt top, 13pt bottom. Numeral top-left; title and tag bottom-left. Optional black dim layer (58%) for unfocused cards.
- **Hollow capsule**: full width, 56pt, black 35% fill, 1pt Outline stroke, optional 14pt light glyph before the label.
- **Mini-player**: 60pt, 30pt radius, Player fill, 0.5pt hairline, shadow `black 60% / r18 / y8`; 44pt scene thumb (12pt radius), title, ember dot + mono progress, 40pt outlined pause ring.
- **Data panel**: Surface, 22pt radius, 18pt padding, heading left and mono range right.
- **Play disc**: 72pt Ink circle, black glyph, white 35% / r18 glow. The only filled control in the system.
- **Tab bar**: four light-weight glyphs with mono labels over a clear-to-black fade; no bar surface and no divider. In the feed the fade starts 36pt above the mini-player and reaches solid black behind it, so cards dissolve before they meet the player or the tab glyphs.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt in browsing screens, 20pt on the player. Mosaic gap 10pt both ways.
- Feed: two equal columns; the right column begins 34pt lower. Card heights vary by 8–40pt so bottoms never align.
- Cover: three 132pt columns, total wider than the screen so the outer cards bleed; columns shifted −28 / −150 / −4pt; one card per column left undimmed. A vertical black scrim (94% → 84% at 24% → 5% at 40% → 10% at 62% → 93% at 75% → 100%) keeps the headline and the progress block clear of the wall's text, leaving only the middle band lit.
- Player: artwork fills the top 500pt and dissolves into Canvas; content is bottom-anchored in the order numeral, title, binaural panel, scrubber, transport, capsule.

## 6. Data, Media & Interactive States

- **Frequency fingerprint**: 40 vertical bars, one per hertz from 1 to 40, 3pt wide, 1.5pt radius, white at 22–92% opacity scaled by height. The peak bars are ember with a 6pt blur glow. A hairline baseline and five band labels (name, share, range) sit below.
- **Beat wave**: two overlaid sines — the left-ear tone at white 30%, the right-ear tone at white 92% with a 4pt glow — inside a dashed ember envelope showing the beat.
- **Scrubber**: 3pt track (white 14%), Ink fill, 11pt glowing knob; mono elapsed and remaining times.

## 7. Do's & Don'ts

**Do**
- Put the thin `Hz` numeral on every card, same position, same size.
- Stagger the columns and vary card heights; let the outer cards bleed off-screen on hero layouts.
- Dim instead of hiding: unfocused cards stay on the wall at black 58%.
- Keep buttons hollow; the play disc is the single filled control.

**Don't**
- Don't lighten the canvas or add coloured background gradients.
- Don't use heavy weights for numerals, or thin weights for titles.
- Don't let ember appear more than twice in one view or use it decoratively.
- Don't use saturated artwork; scenes stay muted so white type remains legible.
