---
version: alpha
name: Brass Fretlight
description: "A lamplit rehearsal-room iOS style: warm near-black canvas, a brick-and-tungsten studio scene drawn behind a sunburst guitar, one amber capsule that always means 'play', condensed sans headlines that read like amp faceplates, hairline charcoal cards, a brass floating notice pill and a single cobalt tuner button as the only cool colour."
colors:
  primary: "#F2B03D"
  accent: "#1F6FEB"
  dark:
    canvas: "#0B0A08"
    surface: "#151311"
    raised: "#1F1C18"
    bar: "#12100E"
    hairline: "#2D2924"
    amber: "#F2B03D"
    brass: "#C9A24D"
    amber-ink: "#1A1205"
    text: "#F5F0E7"
    secondary: "#A69E91"
    tertiary: "#6E675D"
    chip-teal: "#3E7C8A"
    chip-bronze: "#8A6A3E"
    chip-rust: "#8F4B3B"
    cobalt: "#1F6FEB"
    fretboard: "#1D140D"
    binding: "#E9D9B4"
  light:
    canvas: "#F6F1E8"
    surface: "#FFFFFF"
    raised: "#EDE6DA"
    bar: "#FBF8F2"
    hairline: "#DDD5C7"
    amber: "#E09A1F"
    brass: "#A9832F"
    amber-ink: "#1A1205"
    text: "#1A1612"
    secondary: "#6B6358"
    tertiary: "#A0978A"
    chip-teal: "#3E7C8A"
    chip-bronze: "#8A6A3E"
    chip-rust: "#8F4B3B"
    cobalt: "#1F6FEB"
    fretboard: "#3A2A1C"
    binding: "#E9D9B4"
typography:
  screen-title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  headline: { fontFamily: SF Pro Condensed, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro Condensed, fontSize: 22px, fontWeight: 600, lineHeight: 1.15, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro Condensed, fontSize: 12.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.1px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  card: 18px
  banner: 16px
  bar: 5px
  caption: 8px
  chip: 9999px
  pill: 9999px
  fab: 9999px
spacing:
  margin: 16px
  title-margin: 20px
  card-padding: 16px
  card-gap: 12px
  section-gap: 22px
  pill-height: 50px
  float-height: 62px
  progress-line: 3px
  tab-height: 56px
---

# Design System: Brass Fretlight (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the designed mode. The sample product is "Tonewell", a fictional guitar-lesson app.

## 1. Visual Theme & Atmosphere

Brass Fretlight feels like walking into a rehearsal room after hours: one pendant lamp, a brick wall, an amp with its pilot light on, and a guitar waiting. The canvas is a warm near-black (`#0B0A08`) — never blue-black, never neutral grey — and everything that glows is the colour of a tungsten filament.

The signature move is **the lamplit studio frame**. Every screen that teaches opens on a full-bleed scene drawn in Canvas: staggered brick in umber, a screen-blended amber glow from the upper left, a wood floor, and a sunburst archtop with cream binding. Directly under the frame runs a **3pt playback line** (white 16% track, amber fill) — the frame is always "a video", even when still. Below it the screen drops to pure black and offers exactly one **amber capsule**.

Type speaks in two widths. **Condensed SF Pro** (bold/semibold) carries headlines, section titles, big numerals and kerned all-caps eyebrows. **Regular-width SF Pro** does everything explanatory. Cards are defined by a 1pt hairline, not shadow. The only cool colour anywhere is the **cobalt tuner button**, a utility that floats above content beside a wide brass notice pill.

**Key Characteristics:**
- Warm near-black canvas `#0B0A08`; charcoal cards `#151311` with a 1pt `#2D2924` hairline, 18pt continuous radius, no shadow
- 3pt amber playback line welded to the bottom edge of every scene
- One amber capsule `#F2B03D` with near-black label `#1A1205` per screen; brass `#C9A24D` for secondary pills and links
- Condensed bold headlines and numerals; kerned (+1.1) condensed caps for eyebrows
- Floating row above the tab bar: 62pt brass notice pill + 62pt cobalt circular tuner button

## 2. Color Palette & Roles

### Glow & action
- **Amber** `#F2B03D`: the primary capsule, playback fill, today's bar, mastered fret dots, selected tab, the playing chapter marker.
- **Brass** `#C9A24D`: quieter gold — the small "Play" pill, the notice pill, "See all" links, deltas, done-state check marks (at 18% as a fill).
- **Cobalt** `#1F6FEB`: the tuner FAB, with a 45% cobalt shadow. Nothing else is blue.

### Surfaces
- **Canvas** `#0B0A08` — page background; the cover's lower third is true black so the scene fades into it.
- **Surface** `#151311` — cards, banners, chapter list, unselected range chips.
- **Hairline** `#2D2924` (1pt) — every card edge and row separator.

### Text
- **Text** `#F5F0E7` warm white for titles and values; **Secondary** `#A69E91` for explanations and eyebrows; **Tertiary** `#6E675D` for durations, axis labels and idle tabs.

- **Level chips**: Beginner `#3E7C8A`, Intermediate `#8A6A3E`, Advanced `#8F4B3B`, white label. Scene sunburst runs `#F3B64C → #6E2F12 → #2B1208` with `#E9D9B4` binding.

Labels on amber or brass are always amber ink `#1A1205`, never white. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Screen title | SF Pro | 34pt | 700 | 0 | "Home", "Progress" — regular width |
| Headline | SF Pro Condensed | 32pt | 700 | 0 | Cover promise, lesson title |
| Figure | SF Pro Condensed | 46 / 38pt | 700 | 0 | Stat numerals; unit in SF Pro 15–17 secondary |
| Section | SF Pro Condensed | 21–23pt | 600 | 0 | "Latest releases", "Chapters" |
| Eyebrow | SF Pro Condensed | 12.5pt | 700 | +1.1 | ALL-CAPS labels: "LESSON 01", "PRACTICE TIME" |
| Pill | SF Pro | 17pt | 600 | 0 | Capsule labels |

Principles: condensed is for names and numbers, regular width is for sentences. Caps appear only in condensed eyebrows. All times and counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Studio scene**: Canvas layers in order — brick wall, screen-blended radial glow (centre 20%/30%), floor band from 82% height, optional amp, pendant lamp, blurred guitar shadow, guitar, radial vignette.
- **Amber capsule**: 50pt tall (56pt in a sticky bar), 250pt wide on the cover, full width elsewhere; optional 14pt `play.fill`.
- **Scene card**: 186pt tall, 18pt radius, hairline; left-to-right black scrim (88% → 0%); eyebrow, condensed title, brass meta, 3pt mini progress; 34pt brass "Play" pill bottom-right.
- **Floating row**: brass capsule (62pt, dismiss `xmark` left, bell + label + chevron centred) and the cobalt FAB (62pt, `tuningfork`), 14pt apart, 10pt above the tab bar.
- **Chapter row**: 54pt; 28pt state disc (brass-tint check / solid amber waveform / hairline numeral); separators inset 54pt.

## 5. Layout, Spacing & Rhythm

- Card margin 16pt; screen titles and section heads sit at 20pt so text overhangs the cards slightly, as on a setlist.
- Card padding 16pt; card gap 12–14pt; section gap 22pt.
- Cover: scene takes 64% of full height, copy block starts 22pt below the playback line, capsule and link anchor to the bottom safe area.

## 6. Data, Media & Interactive States

- **Bars**: seven columns, 5pt radius, max height 92pt on a 60-minute scale; past days Brass 45%, today solid Amber, zero days a 4pt Raised stub. Value above each bar (today in Amber), weekday below. A dashed Secondary line marks the 30-minute goal; it runs behind the bars and value labels (labels sit on a Surface chip so the line never strikes through a number), and its "30 min goal" key sits in the card header under the week-over-week delta.
- **Ring**: 6pt Amber stroke with round cap on a 6pt Raised track, 50pt diameter, small brass glyph centred; the figure sits beside it, not inside.
- **Fretboard map**: 12 frets × 6 strings on `#1D140D`, cream nut, strings thickening toward low E; mastered = solid Amber dot, learning = Amber ring, unknown = empty.
- **Deltas** are Brass with an up-right arrow. **Selected**: amber fill with amber-ink label (range chips) or amber tint (tabs). **Pressed**: capsules scale to 0.98 and dim 8%.

## 7. Do's & Don'ts

**Do**
- Open every teaching surface with the lamplit scene and weld the amber playback line beneath it.
- Keep one amber capsule per screen; demote everything else to brass or text.
- Use condensed type for names and numerals, regular width for sentences.
- Keep the tuner button cobalt and alone — it is a tool, not a brand colour.

**Don't**
- Don't use cool greys, blue-blacks or pure white text; every neutral leans warm.
- Don't use red/green for progress, deltas or states.
- Don't use system `List`/`Form` styles, large nav bars, or photographic imagery fetched from the network — scenes are drawn.
