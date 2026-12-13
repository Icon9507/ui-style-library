---
version: alpha
name: Monoline Glyph
description: "A zero-chroma listening style: pure black canvas, near-black cards drawn with a single 1px graphite border, white ink, and a family of circular monoline glyphs — 1.5pt white strokes inside a ring — that name every mode. Line art, starfields and one cool white glow are the only imagery; hierarchy comes from tracked caps eyebrows, medium-weight titles and white-versus-grey."
colors:
  primary: "#FFFFFF"
  glow: "#FFFFFF24"
  light:
    canvas: "#F7F7F7"
    card: "#FFFFFF"
    raised: "#F0F0F0"
    hairline: "#E2E2E2"
    rest: "#C9C9C9"
    ink: "#0A0A0A"
    text: "#2B2B2B"
    secondary: "#727272"
    tertiary: "#A6A6A6"
  dark:
    canvas: "#000000"
    card: "#121212"
    raised: "#1A1A1A"
    hairline: "#262626"
    rest: "#3A3A3A"
    ink: "#FFFFFF"
    text: "#D9D9D9"
    secondary: "#8E8E8E"
    tertiary: "#5C5C5C"
typography:
  timer: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 300, lineHeight: 1.0, letterSpacing: 0px }
  hero-figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 500, lineHeight: 1.0, letterSpacing: -0.5px }
  page-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.5px }
  player-title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.3px }
  card-title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.3px }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.25 }
  tab: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.2 }
  subtitle: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  glyph-label: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0.9px }
rounded:
  bar: 1.5px
  tab-well: 10px
  thumb: 16px
  card: 18px
  hero: 22px
  full: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  row-height: 50px
  session-row: 92px
  chip-height: 44px
  glyph-row-gap: 18px
  section-gap: 24px
  tab-bar: 90px
---

# Design System: Monoline Glyph (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The screens named here are examples — carry the treatment to any calm media, audio, sleep or wellbeing product.

## 1. Visual Theme & Atmosphere

Monoline Glyph is a black page that sounds quiet. The canvas is true `#000000` edge to edge; content sits on near-black cards (`#121212`) that are told apart from the page only by a single 1px graphite border (`#262626`). There is **no colour** — not a muted accent, not a tinted state. Every value on the screen is a step on one grey ramp, and "important" means *whiter*, *larger* or *filled*.

The signature is the **monoline glyph**: a perfect circle drawn with a 1.5pt white stroke, containing one simple line drawing clipped to the ring — a loop, a leaf, a gridded globe, crossing waves, a crescent with a column of dots. Glyphs are the mode names of the product. They appear as a horizontal row of 62pt marks with small labels underneath (the home screen's key row), as 40pt row icons in history, 30pt heads in charts, 22pt in the mini player, and as a 196pt animated centrepiece in the player. They read like notation in a score: same pen, same weight, different symbol.

Imagery is line art and night sky only: a hero card with white strokes radiating from a glowing centre and outlined tiles; starfield thumbnails with scattered points, light streaks and the edge of a planet. A **single cool white glow** (white at 12–16% in a radial gradient) is the one atmospheric effect, used behind the hero centre and the player glyph.

Type is a crisp grotesk (SF Pro; Neue Haas / Inter feel): 11pt uppercase eyebrows tracked +8% in grey introduce every section; titles are 15–16pt medium in white; numbers are light or medium, never heavy. The bottom navigation is a flat bar of text segments — no icons — with the current one sitting in a graphite well.

**Key Characteristics:**
- True black `#000000` canvas; cards `#121212` with 1px `#262626` borders; no shadows except under the floating mini player
- Zero chroma: white `#FFFFFF`, text `#D9D9D9`, secondary `#8E8E8E`, tertiary `#5C5C5C`, rest `#3A3A3A`
- Circular monoline glyphs (1.5pt white stroke, line drawing clipped to the ring) as the product's mode vocabulary
- Tracked uppercase eyebrows (11pt / 500 / +0.9pt) above every section
- Outline pill chips (44pt, `#121212` fill, `#262626` border) in two horizontally scrolling rows
- Line-art hero card and starfield thumbnails; one cool white radial glow
- Floating "now playing" capsule above a flat text-segment bottom bar
- Selection = white fill with black text (filter pill, toggle) or graphite well (tab)

## 2. Color Palette & Roles

### Accent
- **White** (`#FFFFFF`): the only accent and also the ink. "Selected / current / live" is expressed by a white *fill* (filter pill, toggle track, tab text, best bar, peak dot) against grey everything else.
- **Glow** (`#FFFFFF` at 12–16%): radial gradient only, behind one focal object per screen.

### Surfaces (Dark — primary)
- **Canvas** `#000000`: every screen, behind status bar and home indicator.
- **Card** `#121212`: content groups, hero card, chips, bottom bar.
- **Raised** `#1A1A1A`: floating mini player capsule only.
- **Hairline** `#262626`: card borders, row dividers, chart tracks, selected tab well, empty bars.
- **Rest** `#3A3A3A`: inactive data marks (bars, slider ticks, pager dots).

### Surfaces (Light — secondary)
Inverted ramp: canvas `#F7F7F7`, card `#FFFFFF`, border `#E2E2E2`, ink `#0A0A0A`; glyphs drawn in ink. Glow becomes black at 5%.

### Text
- **Ink** `#FFFFFF`: titles, row titles, values, chip labels, glyph strokes.
- **Text** `#D9D9D9`: glyph labels, icon buttons, secondary rows.
- **Secondary** `#8E8E8E`: eyebrows, subtitles, meta, inactive tabs.
- **Tertiary** `#5C5C5C`: chart axes, disabled chevrons.

### Semantic
No red, no green. Live = playing badge (white disc with black bars) or white fill. Errors are plain white sentences.

## 3. Typography Rules

### Font Family
- **Everything**: SF Pro (system). Digits that change or align use `.monospacedDigit()`.
- **Chinese**: PingFang SC, Medium for titles, Regular elsewhere; eyebrows in Chinese drop the uppercase and use +0.4pt tracking.

### Hierarchy

| Role | Size | Weight | Colour | Tracking | Notes |
|------|------|--------|--------|----------|-------|
| Timer | 44pt | 300 | Ink | 0 | Player elapsed time, tabular; total "/ 50:00" 15pt Secondary |
| Hero Figure | 46pt | 500 | Ink | −0.5 | Units "h"/"m" 18pt Secondary on baseline |
| Page Title | 30pt | 600 | Ink | −0.5 | Tab-level screens, left on 20pt margin |
| Player Title | 24pt | 600 | Ink | −0.3 | Centred |
| Card Title | 22pt | 600 | Ink | −0.3 | Over hero art, centred |
| Chip | 16pt | 400 | Ink | 0 | |
| Row Title | 15.5pt | 500 | Ink | 0 | Session / setting rows |
| Tab | 15pt | 400 (500 current) | Secondary (Ink current) | 0 | |
| Subtitle | 14pt | 400 | Secondary | 0 | Under titles |
| Glyph Label / Meta | 12.5pt | 400 | Text / Secondary | 0 | Centred under glyphs; max 2 lines |
| Eyebrow | 11pt | 500 | Secondary | +0.9 | UPPERCASE |
| Capsule Eyebrow | 10pt | 600 | Black on white capsule | +1.2 | Only on hero art |

### Principles
- Medium (500) is the title weight; Semibold only for page titles. Never Bold/Heavy.
- Caps only for eyebrows. Everything else sentence case.
- Light 300 is reserved for the running timer.

## 4. Component Stylings

### Monoline Glyph (signature)
- Circle ring + interior drawing, both 1.5pt white, round caps/joins; interior clipped to the ring
- Sizes: 62pt (home row, stroke 1.6) · 40pt (history rows, 1.3) · 30pt (chart heads, 1.2) · 22pt (mini player, 1.2) · 196pt (player, 2.0)
- Vocabulary: Drift = looping line exiting right; Grove = leaf with midrib and 3 vein pairs; Focus = 8×8 grid globe; Tide = two antiphase sine waves + horizon + V; Moon = crescent with inner arc + 4-dot column
- Playing badge: 20pt white disc, three black bars, 2pt black ring, bottom-trailing offset +3pt
- Never filled, never tinted, never inside a tile

### Glyph Row
- Horizontal scroll, 20pt leading inset, 18pt gaps, 68pt slot; glyph 62pt, 9pt gap, label 12.5pt centred; the last item is clipped by the screen edge on purpose

### Hero Card
- 214pt tall, 22pt radius, 1px hairline border; Canvas line art: 44 rays at 22% white, three outlined rounded tiles (18–26pt radius), a central glyph, cool white glow
- Bottom gradient to black 85%; white capsule eyebrow + 22pt title centred, 18pt from bottom; pager dots 6pt below the card (white current, Rest others)

### Chips
- Outline pill: 44pt tall, capsule, `#121212` fill, 1px `#262626` border, 16pt Ink label, 18pt side padding
- Leading variant: 24pt vinyl mark (concentric rings + dot), 12pt padding
- Two rows, 10pt row gap, 8pt chip gap, horizontal scroll
- Filter pill: 32pt, 14pt label; selected = white fill + black label; others outline

### Cards & Rows
- Card: 18pt radius, `#121212`, 1px `#262626`, 16pt padding (0 when it hosts rows)
- Session row: 40pt glyph, 14pt gap; title 15.5/500 + trailing duration; meta 12.5 Secondary + trailing ♥ bpm; intensity polyline 22pt tall (1.2pt white over a hairline baseline) indented to the text edge
- Row dividers: 1px hairline starting at the text edge (70pt / 58pt / 52pt), never under the glyph

### Navigation
- **Glyph bar** (top): transparent; leading identity circle (34pt, 1.2pt Secondary ring + arrow) with a two-line context ("Evening Drift" / "Adapting · 21:40 · ♥ 64"), trailing 19pt regular SF Symbols in Text, 40pt hit areas
- **Segment bar** (bottom): 90pt incl. safe area, `#121212` with top hairline; 5 text segments; current sits in a 10pt-radius `#262626` well, 40pt tall; 1×16pt hairline separators between non-current segments
- **Mini player**: capsule 40pt, `#1A1A1A` + 1px `#333333`, 22pt glyph + name + bars symbol, black 80% shadow radius 16; floats 14pt above the bar
- Player screen: no bottom bar; chevron.down / centred eyebrow "NOW PLAYING" / ellipsis

### Data
- **Line graph**: 112pt, white 1.5pt line, white 12%→0 area fill, black dots with white 1.3pt ring, current/best dot filled white with a 30% halo ring; gridlines hairline (baseline solid, others dashed 2/4); weekday letters 11.5pt, best in Ink semibold
- **Mode bars**: 30pt glyph + 15pt name (56pt column) + 4pt capsule track (Hairline) with fill (leader white, others Secondary) + value 14/500 trailing
- **Hour strip**: 24 bars, 3pt gaps, 1.5pt radius, max 40pt; peak white, others Rest, zeros 3pt Hairline stubs
- **Week summary**: three columns in one card divided by 1×38pt hairlines; value 19/500, label 12pt Secondary

### Controls
- **Transport**: 66pt outline circle (1.5pt white) with filled pause; side symbols 22pt light in Text, 44pt apart
- **Intensity slider**: 25 tick marks (1.2pt wide, 6pt / 12pt every 6th), filled side white, rest `#3A3A3A`; 22pt white thumb with 35% white glow
- **Toggle**: custom 50×28 capsule; on = white track + black knob; off = Hairline track + Secondary knob. Never green.

## 5. Layout Principles

- Page margin 20pt everywhere; cards inset 20pt; horizontal scrollers start on the margin and bleed off the trailing edge
- Section rhythm: 24pt above an eyebrow, 10–14pt from eyebrow to content
- Glyph bar 46pt from status bar; page title directly beneath on tab screens
- Bottom content inset 150pt so the mini player and segment bar never cover content
- Radius ladder: 1.5 (bars) → 10 (tab well) → 16 (thumbs) → 18 (cards) → 22 (hero) → capsule (chips, pills, mini player)

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| 0 | `#000000` | Canvas |
| 1 | `#121212` + 1px `#262626` | Cards, chips, bottom bar |
| 2 | `#1A1A1A` + 1px `#333333` + black shadow r16 | Mini player only |
| Glow | radial white 12–16% | One focal object per screen |

## 7. Do's and Don'ts

**Do**
- Draw every mode as a monoline glyph with the same stroke weight
- Let horizontal rows clip at the trailing edge to imply more
- Express state with white fill on black, or graphite well
- Keep imagery to line art and starfields

**Don't**
- Add any hue — no purple, blue, teal or neon "night" tints
- Fill glyphs, put them in coloured tiles, or mix stroke weights within a row
- Use heavy weights, coloured headers, or gradients other than the white glow and bottom fades
- Use green/red for state, or system-tinted toggles

## 8. Responsive Behavior

- 375pt phones: glyph row slot 62pt with 14pt gaps; hero card 196pt; chips keep 44pt height and keep scrolling
- 440pt phones: margin 22pt; glyph row shows 5 full glyphs plus a sliver
- Dynamic Type: eyebrows cap at 13pt; glyph labels may wrap to 2 lines but glyphs never shrink below 52pt on the home row
- Light mode: invert the ramp; glyphs stroke in ink `#0A0A0A`; starfields become graphite dots on `#EDEDED`

## 9. Agent Prompt Guide

- "Pure black canvas, #121212 cards with 1px #262626 border, white ink, #8E8E8E secondary, no colour at all."
- "A horizontal row of 62pt circular monoline glyphs (1.5pt white ring + clipped line drawing: loop, leaf, grid globe, waves, crescent) with 12.5pt labels below."
- "11pt uppercase eyebrows tracked +0.9pt in grey above each section; 15pt medium white titles."
- "Outline pill chips 44pt in two scrolling rows; flat text segment bottom bar with the current segment in a #262626 well; floating capsule mini player."
- "Data in white lines: 1.5pt line graph with ringed dots, 4pt capsule bars headed by 30pt glyphs, 24-slot hour strip with one white peak."
