---
version: alpha
name: Violet Ruler
description: "A light, time-honest audio queue style: cool pearl canvas, white hairline cards, one ink-black player slab, and a 'minute ruler' that replaces every progress bar — one tick per minute, a taller tick every five, so an episode's length is something you can see. Violet marks what is played and what is tappable; a single lime capsule with an ink outline marks exactly where you are."
colors:
  primary: "#15131F"
  accent: "#5B3DF5"
  light:
    canvas: "#F2F1F6"
    surface: "#FFFFFF"
    well: "#E7E5EE"
    hairline: "#DFDCE8"
    tick: "#C9C6D6"
    ink: "#15131F"
    ink-raised: "#24212F"
    secondary: "#646074"
    tertiary: "#9C98AC"
    violet: "#5B3DF5"
    violet-soft: "#E8E3FF"
    lime: "#D4F23A"
    art-tangerine: "#FF7A3D"
    art-teal: "#0FA89A"
    art-rose: "#F0518A"
    art-blue: "#2743D9"
    art-mustard: "#F2B63C"
    art-forest: "#1E6B4E"
  dark:
    canvas: "#0E0D14"
    surface: "#1A1823"
    well: "#262331"
    hairline: "#322F3F"
    tick: "#4A4659"
    ink: "#F4F3F8"
    ink-raised: "#2E2B3A"
    secondary: "#A6A2B6"
    tertiary: "#6F6B80"
    violet: "#8B74FF"
    violet-soft: "#2A2350"
    lime: "#D4F23A"
typography:
  display: { fontFamily: SF Pro Expanded, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 40px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.4px }
  title: { fontFamily: SF Pro Expanded, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.7px }
  card-title: { fontFamily: SF Pro Expanded, fontSize: 18px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Expanded, fontSize: 15px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  time: { fontFamily: SF Mono, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.0 }
  tag: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tick: 9999px
  artwork: 24%
  row: 24px
  card: 26px
  hero-card: 30px
  player-slab: 34px
  pill: 9999px
spacing:
  margin: 20px
  row-margin: 16px
  card-padding: 18px
  slab-padding: 20px
  row-gap: 10px
  section-gap: 26px
  ruler-height: 46px
  tab-height: 60px
  action-height: 56px
---

# Design System: Violet Ruler (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Violet Ruler is a podcast and spoken-essay player built around one honest question: *how much listening is this, really?* The canvas is a cool pearl grey with a breath of lilac (`#F2F1F6`). On it sit white hairline cards for anything you browse, and exactly one **ink-black slab** (`#15131F`) for whatever is playing — a full player on Today, a compact mini-player elsewhere. The slab is the only dark object on screen, so "what's on" is always findable in a glance.

The signature is **the minute ruler**. No smooth progress bars anywhere: time is drawn as rounded ticks, one per minute, with every fifth tick full height. A 17-minute essay is a short ruler; a 71-minute documentary is a long one, and queue rows draw them at the same scale so lengths compare by eye. Played ticks turn violet (white on the slab). The current position is a **lime capsule with an ink outline** — the one lime thing on screen.

Type is confident and wide: SF Pro Expanded bold for titles and figures, plain SF Pro for reading, SF Mono for every timestamp and duration. Generated square artwork — flat two-stop gradients with one geometric motif — supplies all the remaining colour.

**Key Characteristics:**
- One ink slab per screen for the current episode, radius 34 (full) or 22 (mini), soft ink shadow
- Minute ruler: 1 tick/min, tall tick every 5, ticks ≤2.2pt wide with round ends
- Lime `#D4F23A` playhead capsule, 8pt wide, 1.5pt ink outline — position only
- Violet `#5B3DF5` for played time, primary action, links and selected emphasis
- Squircle artwork (radius 24% of side) with a single motif: quote mark, rings, bars, half-disc, dot grid, arc

## 2. Color Palette & Roles

### Ink & text
- **Ink** `#15131F`: headings, row titles, player slab, selected tab and chip, weekday ticks.
- **Ink Raised** `#24212F`: secondary controls on the slab (speed, sleep timer).
- **Secondary** `#646074`: show names, descriptions, durations.
- **Tertiary** `#9C98AC`: played chapter titles, rank numbers, drag handles, inactive day labels.

### Surfaces
- **Canvas** `#F2F1F6` — the only page background.
- **Surface** `#FFFFFF` — cards, rows, circular icon buttons, tab capsule.
- **Well** `#E7E5EE` — empty chart slots, bar tracks, segmented control trough.
- **Hairline** `#DFDCE8` (0.5pt) — card and button outlines, separators.
- **Tick** `#C9C6D6` — unplayed ruler ticks on light surfaces (white 24% on the slab).

### Accent discipline
- **Violet** `#5B3DF5`: played ticks, the primary pill, the play button on the slab, text links, the active row's 1.5pt outline. **Violet Soft** `#E8E3FF` backs tags and soft buttons with violet labels.
- **Lime** `#D4F23A`: "you are here" — playhead, current chapter dot, today's top chart tick, mini-player pause button. Always paired with ink; never text, never a large fill.
- **Artwork hues** (tangerine, teal, rose, blue, mustard, forest) appear only inside artwork and the queue budget bar that maps segments to episodes.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Expanded | 32pt | 700 | −0.9 | Screen titles (Queue, Listening) |
| Figure | SF Pro Expanded | 40pt | 700 | −1.4 | Weekly total |
| Title | SF Pro Expanded | 26pt | 700 | −0.7 | Episode title on detail |
| Card Title | SF Pro Expanded | 18–22pt | 700 | −0.3 | Slab title, tile values |
| Section | SF Pro Expanded | 15pt | 700 | 0 | Group heads, sentence case |
| Row Title | SF Pro | 16pt | 600 | 0 | Episode and chapter rows |
| Body | SF Pro | 15.5pt | 400 | 0 | Descriptions, line spacing +4 |
| Meta | SF Pro | 13.5pt | 400–500 | 0 | Show · date, captions |
| Time | SF Mono | 11.5–13pt | 500 | 0 | Timestamps, durations, deltas |

Principles: expanded for names of things, regular for reading, mono for anything measured in minutes. Sentence case only. Durations read `42 min` in lists and `18:29` on a ruler — never mixed in one row.

## 4. Component & Surface Craft

- **Minute ruler**: canvas-drawn; ticks bottom-aligned, minor ticks 46% height. Heights: 46pt on the slab, 44pt in the chapter card, 12pt in idle queue rows (22pt in the playing row), 9pt in the mini-player without playhead. Queue rows scale at 2.3pt per minute so the longest episode (71 min) still fits beside its duration; the ruler may shrink, never push the row wider.
- **Player slab**: ink, radius 34, 20pt padding, shadow `ink 22% / r24 / y14`. Artwork 108 + kind tag + title + show; ruler; mono time row with chapter caption centred; controls — speed pill, back 15, 68pt violet pause, forward 30, sleep pill.
- **Queue row**: white, radius 24, artwork 60, title, glyph + show · day, then ruler + mono duration. Playing row gets a 1.5pt violet outline and a 40pt violet pause; others show a tertiary drag handle.
- **Budget card**: one 10pt bar split into capsule segments proportional to each queued episode, coloured from its artwork; below, a lime dot and the finish time at current speed.
- **Tab capsule**: floating white capsule, 60pt, 28pt side margins, shadow `ink 10% / r22 / y10`; selected item is a 48pt ink pill with icon and a single-line label (never wraps), others icon-only in secondary. A canvas fade sits behind the bottom chrome so scrolled content dissolves instead of peeking around it.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; queue rows sit at 16pt so cards read wider than text.
- Card padding 18pt (slab 20pt); row gap 10pt; section gap 26pt; card-to-card 12–14pt.
- No navigation bar: the title starts 8pt under the safe area with one circular button opposite.
- Bottom chrome is a safe-area inset: mini-player (60pt) stacked over the tab capsule; detail swaps both for a pill-plus-two-circles action bar over a canvas fade that is fully opaque by the top of the buttons. Segmented-control labels are fixed-size and never truncate; the screen title yields first.

## 6. Data, Media & Interactive States

- **Week chart**: seven columns of ten 30×7pt capsule slots, 4pt gap, one slot = 15 minutes. Filled slots are ink; today's are violet with a lime, ink-outlined top slot and a mono value above. Empty slots are Well.
- **Proportion bars**: 5pt capsules on a Well track; the leader is violet, the rest ink.
- **Chapters**: played = tertiary title with a check; current = lime dot with waveform glyph, semibold title, violet timestamp; upcoming = ink title. Chapter numbers sit above the ruler at their start minute.
- **Artwork**: always generated — gradient plus one motif, show initials bottom-left at 84pt and above. No photos.

## 7. Do's & Don'ts

**Do**
- Draw every duration and progress value as a minute ruler at a consistent scale.
- Keep lime for position only, and always outline it in ink.
- Keep one ink slab per screen so the current episode has a fixed visual home.

**Don't**
- Don't use smooth sliders, circular progress rings or waveform scribbles for playback.
- Don't use violet as a background wash or lime as text.
- Don't add shadows to white cards; the hairline is enough. Only the slab and tab capsule float.
- Don't put photographic or network artwork in a row; covers are generated geometry.
