---
version: alpha
name: Optic Black
description: "A dark instrument-panel style: warm black canvas engraved with uppercase tracked labels, hairlines and ruler-tick scales, where every adjustable value is read off a ruler with one needle. A single marking yellow means 'active / now' and nothing else; a brushed-metal trigger disc is the only dimensional object, and artwork supplies every other colour."
colors:
  primary: "#F5F2EC"
  accent: "#FFE50A"
  light:
    canvas: "#EFEBE4"
    deck: "#E3DED5"
    key: "#FFFFFF"
    hairline: "#CFC8BD"
    ink: "#151313"
    secondary: "#5F564E"
    tertiary: "#958C82"
    marking: "#B88A00"
    marking-ink: "#FFFFFF"
    warning: "#D93D42"
  dark:
    canvas: "#0C0C0C"
    deck: "#151515"
    key: "#262422"
    hairline: "#3B3634"
    ink: "#F5F2EC"
    secondary: "#A39C93"
    tertiary: "#6B655E"
    marking: "#FFE50A"
    marking-ink: "#0C0C0C"
    warning: "#E5484D"
typography:
  title: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 500, lineHeight: 20px, letterSpacing: 2.6px }
  episode: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 500, lineHeight: 18px, letterSpacing: 2.2px }
  section: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 500, lineHeight: 14px, letterSpacing: 1.6px }
  readout-lg: { fontFamily: SF Pro Display, fontSize: 21px, fontWeight: 400, lineHeight: 24px, letterSpacing: 1.2px }
  dial: { fontFamily: SF Pro Display, fontSize: 22px, fontWeight: 400, lineHeight: 26px, letterSpacing: 0.4px }
  row-title: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 20px, letterSpacing: 0px }
  body: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 21px, letterSpacing: 0px }
  caption: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 400, lineHeight: 16px, letterSpacing: 0px }
  readout: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 500, lineHeight: 14px, letterSpacing: 0.6px }
  badge: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 600, lineHeight: 12px, letterSpacing: 1.4px }
  tab: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0.2px }
rounded:
  panel: 2px
  thumb: 3px
  badge: 5px
  tab-item: 22px
  tab-bar: 28px
  key: 9999px
spacing:
  margin: 30px
  row-height: 63px
  section-gap: 22px
  key-size: 40px
  toggle-size: 28px
  trigger-size: 72px
  tab-height: 56px
---

# Design System: Optic Black (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Optic Black reads like engraved markings on a black instrument. A warm near-black canvas (`#0C0C0C`) runs edge to edge; nothing sits on cards. Structure comes only from 1pt hairlines (`#3B3634`), uppercase tracked labels and **ruler ticks**: fine marks, taller every fifth, numbered in small tabular figures. Scrubber, speed control, timeline and histogram are all rulers.

The signature emphasis is **one marking yellow** (`#FFE50A`), used only on what is live: a ruler needle with its filled flag (`22:58`, `1.2×`, `NOW`) or the `PLAYING` badge. Everything else is bone-grey on black. A 72pt **brushed-metal trigger disc** is the only dimensional object.

Artwork supplies all other colour (a coral disc in concentric rings, a half-coral waveform); chrome never borrows it. The style is **dark-primary**; the light tokens are a bone-paper inversion, not a co-equal mode.

**Key Characteristics:**
- Canvas `#0C0C0C`; deck `#151515` (tab bar only); keys `#262422`
- Uppercase SF Pro Medium headings tracked +12–18 %, never bold
- Ruler-tick scales with one yellow needle replace every slider
- Filled yellow badge (r5, black text) = active; 1pt-outlined badge = option
- 28pt ring toggles: filled dot = on, empty ring = off, tracked `ON`/`OFF` label
- 40pt circular keys around one 72pt metal trigger
- Tabular readouts, compact spaced units: `11 H 24 M`, `1.24×`
- No shadows, no blur, no rounded cards; panels are outlined rectangles

## 2. Color Palette & Roles

### Ink
- **Ink** `#F5F2EC`: titles, readouts, selected tab, toggle dot, selected badge ring.
- **Secondary** `#A39C93`: explanations, row meta, captions.
- **Tertiary** `#6B655E`: section labels, axis numerals, sub-titles, `OFF`.

### Surfaces
- **Canvas** `#0C0C0C`, never pure `#000000`. **Deck** `#151515`: tab bar. **Key** `#262422`: keys, selected tab pill.
- **Hairline** `#3B3634` 1pt: separators, section rules, panel outlines, ticks.
- **Metal** radial `#F2EFEA → #A8A39C`: trigger disc only.

### Accent discipline
- **Marking yellow** `#FFE50A` + `#0C0C0C` text: needle, flag, `PLAYING`/`NOW`. Max three per screen.
- **Warning red** `#E5484D`: limit alerts only. Content colour stays inside media frames.
- Light: canvas `#EFEBE4`, ink `#151313`, marking ochre `#B88A00` with white text.

Contrast on canvas: Ink 17.6:1, Secondary 7.4:1, Tertiary 3.4:1 (labels only); black on yellow 15.9:1.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Title | 17pt | 500 | +2.6 | `UP NEXT`, uppercase |
| Episode | 15pt | 500 | +2.2 | Now-playing title, uppercase |
| Section | 11pt | 500 | +1.6 | `NEXT IN QUEUE`, sub-titles, tertiary |
| Readout L | 21pt | 400 | +1.2 | Stat strip figures |
| Dial | 22pt | 400 | +0.4 | `30:00` in timer dial |
| Row Title | 15pt | 400 | 0 | List rows; current row 500 |
| Body | 15pt | 400 | 0 | Key phrase in 600 Ink |
| Caption | 12pt | 400 | 0 | Toggle descriptions |
| Readout | 12pt mono | 500 | +0.6 | Durations, dates, axes |
| Badge | 11pt | 600 | +1.4 | `PLAYING`, `30 MIN` |
| Tab | 10pt | 500 | +0.2 | Tab labels |

Principles: headings small, uppercase, tracked; never weight or size for emphasis. All numbers `.monospacedDigit()`. **Chinese**: PingFang SC Medium headings at +4 % tracking (no uppercase, so tracking and small size carry the engraved feel), Regular body; readouts stay Latin.

## 4. Component & Surface Craft

- **Top chrome**: no nav bar. Title + 4pt + sub, left at margin; 32pt circular keys top-right (`#262422`, 1pt hairline, 8pt gap).
- **Artwork panel**: full-width square, 1pt hairline, 2pt radius; upper zone rings + content colour, corner labels 11pt tracked; lower zone below a hairline holds a 1.5pt-bar waveform.
- **Scrubber ruler**: ticks 8pt, every fifth 14pt, chapter numerals below; 2pt yellow needle 28pt tall under a filled flag.
- **Transport**: skip-15, previous, 72pt trigger (2pt `#A8A39C` ring, black pause glyph), next, skip-30; keys 40pt, evenly spaced.
- **Queue row**: 63pt. Index in 26pt gutter, 44pt thumbnail (r3, hairline), 12pt gap, title over tracked meta, duration over date right-aligned. Separator starts at thumbnail edge.
- **Current row**: no fill; yellow `PLAYING` badge (20pt tall) + mini waveform + `35:16 LEFT`.
- **Stat strip**: 3 columns, 1pt vertical hairlines 36pt tall; label over Readout L.
- **Toggle row**: title over caption; right: `ON`/`OFF` badge text + 28pt ring (on = 14pt Ink dot).
- **Segmented badges**: r5, 22pt tall, 1pt tertiary ring; selected 1.5pt Ink ring; 6pt gap.
- **Tab bar**: floating, 16pt margins, 56pt tall, deck fill, hairline, r28; 4 items (22pt glyph over label); selected = `#262422` pill, 4pt inset.

## 5. Layout, Spacing & Rhythm

- Content margin 30pt; title block 20pt below status bar.
- Section label, 8pt, hairline rule to trailing meta (`STEP 0.04`, `6`).
- Section gap 22pt; label to content 12pt; rows have zero gap.
- Charts 342pt wide, 120–150pt tall; ruler blocks 44pt.
- Bottom inset ≥ 100pt; tab bar 8pt above home indicator. 4pt grid; dense is fine, but every value has a label.

## 6. Data, Media & Interactive States

- **Waveform chart**: mirrored 1.5pt bars on a baseline, dashed gridlines; yellow `NOW` needle; today's label Ink 600.
- **Lollipop scale**: 1pt stems from a ruler, 5pt hollow heads, value above; peak in Ink 600.
- **Tick sparkline**: 1pt ticks per fixed unit (`1 TICK = 10 MIN`), total right-aligned.
- **Speed ruler**: ticks every 0.04, labels every 0.2, yellow needle on selection; summary sentence below.
- **Timer dial**: 120pt, 60 outer ticks, 2pt Ink arc, 6pt knob, `ARMED` below figure.
- **Pressed**: key fill `#33302D`, scale 0.96; no glow. **Off**: tertiary, empty ring.
- **Empty**: bare ruler without needle + tertiary `NOTHING QUEUED`. **Alert**: red outline badge, no fills.

## 7. Do's & Don'ts

**Do**
- Draw every adjustable value as a tick ruler with one yellow needle.
- Keep headings uppercase, tracked, Medium, 11–17pt.
- Label every number and use compact units with tabular digits.
- Separate with 1pt hairlines; let artwork carry the colour.

**Don't**
- Never use yellow as decoration or on more than three elements.
- Never use bold shouting headings.
- Never use soft friendly cards, shadows, glass panels or blur.
- Never use coloured icon tiles.
- Never set pure `#000000` against pure white.
- Never use blue or purple gradients.
- Don't use a stock `Slider` or system `Toggle`.
