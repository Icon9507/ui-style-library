---
version: alpha
name: Opal Clapper
description: "A cinematic, night-first iOS style for an AI short-drama studio: near-black canvas, full-bleed procedural film stills that melt into it, bold geometric white headlines, and one precious object per screen — an opalescent pearl pill with a black circular chevron. Inputs are blue-rimmed glass panels with a fading dot grid; chrome is frosted capsules; tiny ice-blue sparkles mark anything the AI touches."
colors:
  primary: "#F5F6F8"
  accent: "#5B9BFF"
  dark:
    canvas: "#0D0E11"
    surface: "#16181C"
    tile: "#1E2126"
    raised: "#2A2D33"
    panel-from: "#10141D"
    panel-to: "#1B2231"
    hairline: "#FFFFFF17"
    hairline-strong: "#FFFFFF29"
    ink: "#0B0C0F"
    text: "#F5F6F8"
    secondary: "#9BA1AC"
    tertiary: "#636975"
    blue: "#5B9BFF"
    ice: "#A9CCFF"
    opal-1: "#FFFFFF"
    opal-2: "#E7E2FF"
    opal-3: "#CFE2FF"
    opal-4: "#FBE2F2"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  greeting: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.18, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.6px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.2px }
  prompt: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  row-title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.4 }
  tab: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  chip: 10px
  shot: 14px
  genre-tile: 16px
  poster: 18px
  tool-tile: 18px
  panel: 18px
  card: 22px
  hero-card: 24px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  poster-gap: 10px
  section-gap: 26px
  pill-height: 60px
  chip-height: 34px
  dock-height: 58px
  hero-height: 500px
---

# Design System: Opal Clapper (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product name: **Takewell**, an AI short-drama studio.

## 1. Visual Theme & Atmosphere

Opal Clapper is a screening room with the lights off. The canvas is a cool near-black (`#0D0E11`) and the first thing on it is always a **film still**: a full-bleed, procedurally painted scene — night skyline, a glowing portal, a rim-lit figure — that dissolves into the canvas through a long bottom gradient, so UI never sits on a hard image edge. Headlines are heavy, geometric and pure white, set directly on the art with a soft shadow.

Against that darkness sits exactly one precious thing per screen: the **opal pill**. It is a 60pt capsule filled with a white → lilac → ice-blue → blush gradient, topped with a white highlight and a blue under-glow, carrying ink text and a 34pt black circle with a chevron. It is the only light-filled surface in the app, which is why the eye goes there.

Everything else is quiet glass: hairlined charcoal tiles, frosted capsule chrome, and a blue-rimmed **prompt panel** with a fading dot grid. A small ice-blue four-point **sparkle** is pinned to the top-left of anything AI-generated.

**Key Characteristics:**
- Near-black canvas `#0D0E11`; hero art 400–500pt tall that fades into canvas from 50–66% down
- Opal pill: 4-stop pearl gradient, 1pt white rim, shadow `#5B9BFF 38% / r26 / y10`, black 34pt chevron disc
- Bold SF Pro 700 headlines with negative tracking (−0.3 to −0.8); no serif, no all-caps except 10.5pt eyebrows
- Prompt panel: `#10141D → #1B2231`, 1.2pt ice→blue→ice rim, dot grid (1.1pt dots / 7pt step), blue caret
- Tool tiles: 60pt rounded squares (18pt), `#2A2D33 → #1E2126`, sparkle offset at top-left
- Floating dock: 58pt frosted circle + frosted capsule with three labelled tabs; selected = white 14% inner capsule

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0D0E11` — the only page background.
- **Surface** `#16181C` — stat cards, grouped lists.
- **Tile** `#1E2126` / **Raised** `#2A2D33` — tool tiles (as a top-lit gradient), dock tint under material.
- **Hairline** white 9% (0.75pt) on cards and posters; **Hairline strong** white 16% on glass chrome.

### Text
- **Text** `#F5F6F8` headlines and values; pure `#FFFFFF` only on art.
- **Secondary** `#9BA1AC` subtitles, unselected tabs, "See All".
- **Tertiary** `#636975` counters, axis labels, units.
- **Ink** `#0B0C0F` — text and icons on opal, the chevron disc.

### Light & accent
- **Opal gradient** `#FFFFFF → #E7E2FF → #CFE2FF → #FBE2F2` (leading → trailing): primary pill, selected genre pill, rank badges, the hero numeral, one highlighted bar. Never used for large backgrounds.
- **Electric blue** `#5B9BFF`: selection outline, caret, chart stroke, progress fill, glow shadows.
- **Ice** `#A9CCFF`: sparkles, delta text, eyebrow text, rim-gradient start.

Contrast: Text on Canvas 17.6:1; Secondary on Surface 6.6:1; Ink on Opal ≥ 15:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.8 | Screen titles (Discover, Studio) |
| Greeting | SF Pro | 25pt | 700 | −0.5 | Three-line hero greeting |
| Figure | SF Pro | 46pt | 700 | −1.6 | Hero stat, opal-filled; unit 24pt in Ice |
| Section | SF Pro | 19pt | 700 | −0.3 | Group headers |
| Pill | SF Pro | 17pt | 600 | −0.2 | Opal pill label |
| Prompt | SF Pro | 15.5pt | 400 | 0 | Text in the glass panel, +4 line spacing |
| Row Title | SF Pro | 15pt | 600 | −0.2 | List rows, poster titles |
| Body | SF Pro | 14pt | 400 | 0 | Subtitles in Secondary |

Principles: weight does the hierarchy, not colour — titles are 700, supporting copy drops straight to 400. Title Case for section headers and buttons. Numbers in rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Opal pill**: capsule, 60pt tall, 22pt leading / 13pt trailing padding. Leading `sparkles` glyph 18pt bold ink, label, optional ink-55% cost note, 34pt ink disc with white 13pt chevron. Top-half white 70% → 0 highlight overlay.
- **Prompt panel**: 18pt radius, 16pt padding. Body text, 2×18pt blue caret, then a chip row (16pt gap above) with the counter right-aligned in Tertiary.
- **Glass chip**: 34pt tall, 10pt radius, white 8% fill + strong hairline. Active variant: blue 20% fill, blue 55% rim, gradient sparkle icon.
- **Poster**: SceneArt + scrim; optional opal 20pt badge top-left; frosted play-count capsule in feed grids.
- **Scrim rule**: any copy over SceneArt gets a floor scrim (black 60% → 0) on top of the directional one, so a glow orb never sits bright behind text; the home poster rail (150×196) must end above the floating dock at rest.
- **Dock**: 18pt side margins; circle holds `movieclapper.fill` with a 10pt sparkle; capsule has 6pt inner padding and 46pt tab cells. Shadow black 50% / r22 / y10.
- **Stat cards**: Surface, 22pt radius, hairline; the hero stat card upgrades to 24pt radius with the ice→blue rim and dot grid.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; horizontal rails scroll edge-to-edge with 20pt content inset.
- Hero art spans the full width and ignores the top safe area; header chrome sits 6pt below the safe area.
- Bottom content inset ≥ 110pt so the dock or the floating opal pill never covers final content; the detail screen adds a canvas fade behind its pill.

## 6. Data, Media & Interactive States

- **SceneArt**: Canvas-drawn — 3-stop sky, radial glow, hazy far skyline, hard near skyline with lit windows (or pointed trees/spires), optional figure silhouette with a blurred rim light toward the glow, radial vignette. Seeded, so stills are stable.
- **Area chart**: 2.5pt smooth line, blue → pearl gradient stroke, 4pt blurred blue under-glow, area fill blue 38% → 0, dashed white 7% gridlines, white 10pt latest point with a 20pt ice halo and an opal value tag.
- **Ring**: 9pt stroke, blue → ice → pearl angular gradient, round cap, blue glow; bold percentage centred.
- **Selected**: blue outline + corner check (tiles), opal fill (filter pills), white 14% capsule (tabs).

## 7. Do's & Don'ts

**Do**
- Let every hero still fade fully into the canvas before any card begins.
- Keep the opal pill the brightest thing on screen and give it the blue under-glow.
- Pin an ice sparkle to AI-powered entry points — and nowhere else.

**Don't**
- Don't place opal on large areas, or use it for more than one primary action.
- Don't use pure-black backgrounds, grey drop shadows, or coloured card fills.
- Don't introduce a second accent hue in chrome; scene colours stay inside art.
- Don't use system `List`/`Form` styling, large-title nav bars, or thin font weights for titles.
