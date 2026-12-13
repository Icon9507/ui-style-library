---
version: alpha
name: Ember Hollow
description: "A dark, poster-first iOS style for nature sound and sleep apps: a pure black canvas that behaves like a gallery wall, hung with flat layered-silhouette landscape posters in warm dusk palettes. Titles are wide-tracked geometric capitals set directly on the artwork; chrome is almost absent. One amber marks where you are and what is playing."
colors:
  primary: "#FFFFFF"
  accent: "#F4B62A"
  dark:
    canvas: "#000000"
    panel: "#1B1B1D"
    panel-line: "#38383B"
    button: "#1E1E20"
    ink: "#FFFFFF"
    soft: "#D6D6D2"
    mute: "#9A9A96"
    accent: "#F4B62A"
    scene-gold: "#F3CF63"
    scene-coral: "#E58F74"
    scene-slate: "#4E6B78"
    scene-teal: "#2F7983"
    scene-indigo: "#383D66"
    scene-moon: "#E8DFCD"
typography:
  hero: { fontFamily: Futura, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 3.6px }
  banner-title: { fontFamily: Futura, fontSize: 22px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 2.6px }
  poster-title: { fontFamily: Futura, fontSize: 15px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 2.2px }
  figure: { fontFamily: Futura, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  eyebrow: { fontFamily: Futura, fontSize: 12px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 2px }
  segment: { fontFamily: Futura, fontSize: 13px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.8px }
  section: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  poster: 4px
  banner: 5px
  segment: 6px
  segment-track: 8px
  arch-top: 64px
  bar: 3px
  button: 9999px
spacing:
  margin: 15px
  grid-gap: 18px
  row-gap: 15px
  carousel-gap: 10px
  section-gap: 30px
  poster-height: 228px
  banner-height: 136px
  segment-height: 32px
  tab-height: 92px
---

# Design System: Ember Hollow (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Ember Hollow is a gallery wall at night. The canvas is true black (`#000000`) and it never competes: there are no cards, no panels, no elevation. Everything with colour is a **landscape poster** — a flat, layered-silhouette illustration built from four to six bands of one hue family: a gradient sky, receding ridgelines that darken toward the viewer, a row of saw-toothed pines on each ridge, and often a pair of near-black tree trunks standing in front like a window frame.

Type is laid **directly on the artwork**: geometric bold capitals (Futura Bold) with very wide tracking, white, centred at the bottom of a poster or dead centre on a wide banner. A fine pair of white hairlines flanking a small label (`—— 7 NIGHTS ——`) is the only ornament. Quiet humanist sans (SF Pro) is reserved for one-line subtitles and section heads.

Amber (`#F4B62A`) is the single interface colour. It marks the selected tab, the lead slider, today's bar and the play control. Nothing else in the chrome has hue.

**Key Characteristics:**
- Pure black canvas `#000000`; no cards, shadows or borders on content
- Flat layered-silhouette landscapes drawn procedurally: sky gradient → 3–5 ridges → pine rows → foreground trunks
- Futura Bold capitals, tracking +2 to +4.5, white, set on the image itself
- Hairline-flanked eyebrow (`—— 7 NIGHTS ——`) above banner titles
- Tight poster corners (4–5pt) — printed-paper feel, never pill-soft
- Arch-topped tiles (64pt top radius, 4pt bottom) for night and sleep content

## 2. Color Palette & Roles

### Chrome
- **Canvas** `#000000`: every screen background, the fade target of every hero.
- **Panel** `#1B1B1D` + **Panel line** `#38383B`: the segmented control track and its 1pt outline, slider tracks, chart baseline. The only grey surfaces allowed.
- **Button** `#1E1E20`: 36pt circular icon buttons floating over artwork.
- **Ink** `#FFFFFF`: all titles, selected segment fill, default slider fill.
- **Soft** `#D6D6D2` / **Mute** `#9A9A96`: unselected tabs and values / meta, units, axis numbers.

### Accent
- **Amber** `#F4B62A`: selected tab, lead sound layer, today's bar and label, play disc and its progress ring, favourite heart. Maximum one amber cluster per region of the screen. Icons on amber are black.

### Scene families (artwork only)
Each poster picks one family, sky → foreground: gold haze `#F3CF63` → `#15110D`; olive grove `#E9DE9E` → `#171C10`; coral marsh `#E58F74` → `#3B1D24`; rust mesa `#CB5A3D` → `#351816`; sunset ridge `#E6753A` → `#1C2036`; teal fog `#A6D8D4` → `#123C45`; plum fire `#352A3A` + `#F7A93A` flame; indigo storm `#272B4E` → `#121428`; moon river `#1B2540` → `#0C101E`.

Scene colours never leave the artwork except in the weekly bar chart, where each day borrows one scene hue and today takes amber.

Contrast: white on black 21:1; Mute on black 7.4:1. Titles on artwork always sit over a bottom scrim (black 0 → 55%) plus a soft text shadow.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | Futura | 31pt | Bold | +3.6 | Place name on the detail hero |
| Screen title | Futura | 26–28pt | Bold | +3.2 to +4.5 | Product line on cover, `NIGHT LEDGER` |
| Banner title | Futura | 22pt | Bold | +2.6 | Programme banners |
| Poster title | Futura | 15pt | Bold | +2.2 | Bottom of every poster, up to 2 lines |
| Figure | Futura | 50pt / 30pt | Bold | 0 | Weekly total; tile numerals |
| Eyebrow | Futura | 12pt | Medium | +2 | Between hairlines; layer names at 12.5pt |
| Section | SF Pro | 17pt | 600 | 0 | `Wander and Unwind`, title case |
| Lead | SF Pro | 16–17pt | 400 | 0 | One-line subtitle under a title |

Principles: capitals name places, sentence case explains them. Never track SF Pro; never set Futura in lowercase. Unit letters after a big figure (`H`, `M`) drop to 18pt bold. Counters and clocks use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Poster card**: full-bleed scene, 4pt continuous radius, no stroke. Bottom scrim from centre to 55% black. Title centred, 12pt above the bottom edge. Grid width ≈177pt at 228pt tall; carousel width 183pt at 222pt.
- **Programme banner**: full width minus margins, 136–140pt tall, 5pt radius, 12% black wash. Centred stack nudged 6pt up: ruled eyebrow (two 78pt × 1pt white rules, 10pt gap), banner title, lead subtitle.
- **Arch tile**: scene clipped with 64pt top radii and 4pt bottom radii, 158pt tall; figure + unit baseline-aligned, capital label beneath.
- **Segmented bar**: 32pt track in Panel with 1pt Panel-line outline, 8pt radius, 2pt inner padding. Selected segment is a white 6pt-radius block with black label. 1pt × 16pt dividers sit only between two unselected neighbours. Icon segments are fixed 52pt wide.
- **Hero**: 318pt (cover) or 430pt (detail) scene from y=0, overlaid with a clear → 55% → 100% black gradient starting at mid-height; title block overlaps the fade.
- **Tab bar**: 46pt clear-to-black fade, then a 90% black strip; five items, 21pt regular SF Symbol over an 11pt label, 5pt gap, 32pt bottom inset.

## 5. Layout, Spacing & Rhythm

- Screen margin 15pt — narrower than iOS default so posters feel hung edge to edge.
- Poster grid: 2 columns, 18pt gutter, 15pt row gap. Carousels use a 10pt gap and let the third poster crop off the right edge; the row is overlaid on a screen-width spacer so it never widens the page.
- Section head sits 30–34pt below the previous block and 12pt above its content.

## 6. Data, Media & Interactive States

- **Weekly bars**: seven columns, 12pt gap, 3pt radius, height = minutes × 0.74pt. Each bar a different scene hue walking from slate to orange; today is amber with an amber value and day label. 1pt Panel-line baseline; a 1pt Panel-line goal rule at 90 minutes crosses behind the bars, keyed by a small `90 MIN GOAL` legend (14pt Mute dash + 9.5pt label) in the chart's top-left corner so it never collides with bar values.
- **Headline figure**: `11 H 42 M` centred, delta line beneath with an amber `arrow.up.right` and Soft copy. No red or green.
- **Play control**: 78pt — 3pt Panel-line ring, amber progress arc from 12 o'clock, 62pt amber disc, black `pause.fill`. Elapsed and end time flank it in Futura 20.
- **Locked**: artwork stays at full colour; only the lock badge signals it. Never grey out a poster.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let the posters supply every colour.
- Build scenes from flat fills only: gradient sky, solid ridges, solid silhouettes.
- Set place names in tracked Futura capitals on the art itself, with a scrim underneath.
- Use amber exactly where the user is or what is playing.

**Don't**
- Don't put posters inside cards, add borders, or round corners beyond 5pt (arch tops excepted).
- Don't use photographs, textures, glows on chrome, or blur materials.
- Don't introduce a second interface colour, or tint buttons with scene hues.
