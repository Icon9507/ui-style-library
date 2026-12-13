---
version: alpha
name: Doodle Refrain
description: "A late-night songwriting iOS style: a near-black canvas wallpapered with faint line doodles of instruments, charcoal chat bubbles and cards floating on top, one solid white circle for the primary action, and a thin crimson text cursor that reappears as playhead, progress marker and insight tick. Colour beyond that only shows up as four muted artwork tints."
colors:
  primary: "#FFFFFF"
  accent: "#F42F5E"
  dark:
    canvas: "#0A0A0B"
    surface: "#1B1C1E"
    raised: "#2A2B2E"
    hairline: "#FFFFFF14"
    doodle: "#FFFFFF16"
    ink: "#FFFFFF"
    text: "#ECECEF"
    secondary: "#9A9BA2"
    tertiary: "#63646A"
    cursor: "#F42F5E"
    art-plum: "#3D1E2C"
    art-plum-ink: "#F6A8C1"
    art-slate: "#1F2B3D"
    art-slate-ink: "#A1C4F6"
    art-moss: "#243326"
    art-moss-ink: "#A8DFAE"
    art-amber: "#3D2F19"
    art-amber-ink: "#F5CB7E"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  song-title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  lyric-now: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.3 }
  bubble: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.3 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  bubble: 20px
  card: 26px
  artwork: 36px
  chip: 9999px
  action: 9999px
spacing:
  margin: 16px
  card-padding: 18px
  card-gap: 12px
  section-gap: 26px
  chip-height: 34px
  action-size: 40px
  play-size: 72px
  tab-height: 64px
---

# Design System: Doodle Refrain (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Doodle Refrain looks like a rehearsal-room wall at midnight: a near-black canvas (`#0A0A0B`) covered edge to edge with faint, hand-tilted line drawings of guitars, piano keys, metronomes, headphones, stars and hearts. The doodles sit at roughly 8% white, so they read as texture, never as content. Everything functional floats above that wall as a **charcoal object** (`#1B1C1E`) with a 0.5pt white hairline at 8% and a deep black shadow.

The product talks to you: a charcoal bubble asks, your answer comes back in a white bubble, and a composer card holds the line you are typing. The single primary action on any screen is a **solid white circle with a black glyph**.

The signature detail is the **crimson cursor** (`#F42F5E`): a 2pt vertical bar. It blinks after the text you type, marks the playhead on a waveform, shows progress on a song being written, and prefixes the current lyric line and the weekly insight. Crimson is never a fill, only that bar, a text link, or a tiny "now" glyph.

**Key Characteristics:**
- Near-black canvas `#0A0A0B` with a full-bleed doodle wall of light-weight SF Symbols at ~8% white, each rotated ±28° on a staggered 50pt grid
- Charcoal surfaces `#1B1C1E`, raised charcoal `#2A2B2E`, 0.5pt hairline `white 8%`
- White is the action colour: white circle buttons, white selected chips, white user bubble, all with black content
- Crimson `#F42F5E` only as a 2pt cursor bar, link text, and the "playing" glyph
- Waveforms made of 3pt capsules on a 6pt pitch: white when played, grey when not

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#FFFFFF`: headlines, song titles, primary action fill, selected chip fill, played waveform bars, today's bar.
- **Text** `#ECECEF`: bubble copy, composer text, chip labels.
- **Secondary** `#9A9BA2`: metadata, section heads, units, deltas.
- **Tertiary** `#63646A`: inactive tab labels, unplayed waveform, non-current lyric lines, play counts.

### Surfaces
- **Canvas** `#0A0A0B` — the only background, always carrying the doodle wall.
- **Surface** `#1B1C1E` — bubbles, cards, composer, circle icon buttons, tab capsule.
- **Raised** `#2A2B2E` — the "I have lyrics" pill, icon wells, bar tracks, selected tab, row play buttons.
- **Hairline** `white 8%` at 0.5pt — every card and pill edge, row separators.

### Accent discipline
- **Cursor crimson** `#F42F5E`: the 2pt cursor bar, navigation text (`Back`, `Sort`, `Edit lyrics`), today's count label, the playing glyph. At most three crimson marks per screen. Never a button or card fill.
- **Artwork tints**: plum `#3D1E2C`/`#F6A8C1`, slate `#1F2B3D`/`#A1C4F6`, moss `#243326`/`#A8DFAE`, amber `#3D2F19`/`#F5CB7E`. A tint belongs to a song or a style and appears only on its art tile, its hero artwork, or its style bar.

Contrast: Ink on Canvas 20:1; Secondary on Surface 6.3:1. Tertiary is metadata only. Deltas stay neutral: no red or green.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 700 | −0.8 | Screen titles, cover headline (2 lines max) |
| Figure | SF Pro Rounded | 60pt | 700 | −1.5 | Hero stat numeral; unit in SF Pro 17 secondary |
| Song Title | SF Pro | 26pt | 700 | −0.5 | Player title |
| Lyric Now | SF Pro | 18pt | 600 | 0 | Current lyric line, after a cursor bar |
| Bubble | SF Pro | 17pt | 400 | 0 | Chat bubbles and composer text |
| Row Title | SF Pro | 16.5pt | 600 | 0 | Song rows, card titles |
| Chip | SF Pro | 14pt | 500 | 0 | Mood and filter chips |
| Meta | SF Pro | 13.5pt | 400 | 0 | Style · length, captions |

Principles: one bold weight for anything you would hum, regular for anything you would read. Sentence case everywhere, no all-caps eyebrows. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Doodle wall**: Canvas-drawn SF Symbols, light weight, 17–34pt, on a 50pt grid with odd rows shifted half a cell, ±8pt jitter, ±28° rotation, deterministic per cell. Inside artwork the same wall is redrawn at 42pt in the tint's ink at 20%.
- **Bubbles**: 20pt continuous radius, 16pt h / 11pt v padding, max width 300pt, no tail, no border. Bot = Surface fill, left; user = white fill with black text, right.
- **Composer card**: Surface, 26pt radius, hairline, shadow `black 50% / r18 / y8`. Top: typed text followed by the crimson cursor. Bottom row: tool glyphs at 18pt on the left, mic and the 40pt white send circle on the right.
- **Suggestion pill**: Raised fill, capsule, 42pt tall, glyph + 16pt semibold label, centred above the composer.
- **Chips**: 34pt capsules. Selected = white with black label; idle = Surface with hairline.
- **Song row**: 56pt art tile (16pt radius, tint fill, light glyph tilted −10°), title + meta, play count in tertiary, 36pt play circle (Raised; white when playing). Separators start at the text edge.
- **Tab capsule**: floating, 20pt side margins, Surface, hairline, shadow `black 50% / r20 / y10`; four items; selected sits in a Raised inner capsule with white glyph and label. Glyphs sit in a fixed 22pt-tall slot so all four labels share one baseline.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; composer sits at 12pt so it feels wider than the conversation.
- Card padding 16–18pt, card gap 12pt, section gap 26pt, bubble gap 12pt.
- Song titles in list rows are one line and must fit without truncation (≈18 characters max at 16.5pt).
- Scrolling screens keep ≥ 130pt bottom inset so nothing hides behind the tab capsule.

## 6. Data, Media & Interactive States

- **Waveform**: 3pt capsules, 3pt gaps, heights from a seeded envelope, minimum 14% height. Played = white, remaining = tertiary 70%. Playhead is the 2pt crimson cursor, 10pt taller than the bars.
- **Week bars**: 26pt wide, 8pt radius, 12pt per song. Past days Raised, today white; the count above today is crimson, the rest tertiary.
- **Style bars**: 8pt capsule track in Raised, fill in that style's pastel ink, count right-aligned in secondary.
- **Lyrics**: previous and next lines in tertiary 16pt, current line white 18pt semibold behind a cursor bar.

## 7. Do's & Don'ts

**Do**
- Keep the doodle wall visible on every screen; leave at least one open stretch of canvas.
- Use white for the one primary action and for the selected state.
- Reuse the crimson cursor wherever something is "at this moment": typing, playing, writing, today.
- Keep tints attached to a song or style, and keep them muted.

**Don't**
- Don't fill buttons, cards or chips with crimson.
- Don't raise doodle opacity above 10% or let doodles overlap text without a surface between them.
- Don't use gradients, glows or blur panels; depth comes from charcoal steps and black shadow.
- Don't put more than one white circle action on a screen.
