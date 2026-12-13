---
version: alpha
name: Seafoam Segments
description: "A matte graphite sorting bench lit by one seafoam segmented bar: a dark-only queue where every item is a 76pt card with a flat, saturated tile, and progress is always cut into the item's own parts. Seafoam marks only what is played, current or primary; amber is a header-glyph colour that never fills; everything else is graphite, white and grey."
colors:
  primary: "#56DEC2"
  accent: "#EDA83C"
  dark:
    canvas: "#17191A"
    card: "#232527"
    panel: "#2A2C2E"
    well: "#36393C"
    track: "#45484B"
    strip: "#0A0B0C"
    hairline: "#2F3235"
    ink: "#F4F5F5"
    secondary: "#9A9DA0"
    tertiary: "#6A6D70"
    seafoam: "#56DEC2"
    seafoam-dim: "#56DEC273"
    seafoam-wash: "#1E3A35"
    on-seafoam: "#17191A"
    amber: "#EDA83C"
  light:
    canvas: "#F2F3F3"
    card: "#FFFFFF"
    panel: "#E9EBEB"
    well: "#DDE0E1"
    track: "#C9CDCF"
    strip: "#E2E4E5"
    hairline: "#D6D9DA"
    ink: "#17191A"
    secondary: "#5E6265"
    tertiary: "#8C9093"
    seafoam: "#1FA88E"
    seafoam-dim: "#1FA88E73"
    seafoam-wash: "#D5F3EC"
    on-seafoam: "#FFFFFF"
    amber: "#C27F14"
typography:
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 40px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  screen-title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.4px }
  player-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  item-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.1px }
  row-title: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.25, letterSpacing: 0px }
  button: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  tab: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 2.0px }
  section: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.7px }
  figure-small: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  tile-code: { fontFamily: SF Pro Rounded, fontSize: 9px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.4px }
rounded:
  segment: 3px
  cell: 3px
  tile: 8px
  button: 11px
  card: 14px
  panel: 18px
  art: 22px
  round: 9999px
spacing:
  margin: 12px
  card-padding: 12px
  card-gap: 8px
  section-gap: 22px
  item-height: 76px
  tile: 54px
  segment-gap: 4px
  tool-panel: 56px
---

# Design System: Seafoam Segments (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A matte graphite sorting bench. Canvas `#17191A` edge to edge — no texture, gradient or blur. Items are `#232527` cards: a flat saturated tile with a glyph and three-letter code, a two-line title, grey meta, a chevron well — specimen jars on a dark bench.

Light enters through one seafoam `#56DEC2`: the **segmented bar** (a pill track cut into the item's parts, filled to the playhead) and the **waveform comb** (thin mirrored bars, seafoam where heard). Amber `#EDA83C` exists only as header glyphs. The bottom is a two-tier dock: a 56pt `#2A2C2E` tool panel over a `#0A0B0C` transport strip. **Dark-only**; light tokens are a fallback mapping, not a shipped appearance.

**Key Characteristics:**
- Graphite `#17191A`; cards `#232527` r14, flat, no shadow, no border
- Item card 76pt: 54pt tile r8, two-line title, meta, 26pt chevron well
- Segmented bar (6–8pt, 4pt gaps, one piece per part) is the only progress form
- Waveform comb: 2pt round-capped mirrored bars; seafoam before playhead, `#45484B` after
- One open sorting card at a time: 1.2pt seafoam keyline, three 40pt r11 buttons
- Uppercase tracked tabs; selected white, idle grey, no underline
- SF Pro Rounded Heavy for screen titles and hero figures only
- Amber = header glyphs only; all other colour lives on item tiles

## 2. Color Palette & Roles

### Ink
- **Ink** `#F4F5F5`: titles, figures, selected tab, transport glyphs (16.1:1).
- **Secondary** `#9A9DA0`: meta, legends, remaining time — 6.6:1 canvas, 5.6:1 card.
- **Tertiary** `#6A6D70`: idle tabs, section labels, indices, axis ticks — 3.4:1, labels only.

### Surfaces
- **Canvas** `#17191A` only background · **Card** `#232527` items, stat blocks · **Panel** `#2A2C2E` tool panel, part list.
- **Well** `#36393C` chevron wells, quiet buttons, back button · **Track** `#45484B` unfilled segments, unplayed wave, empty cells.
- **Strip** `#0A0B0C` transport only · **Hairline** `#2F3235` 0.5pt row separators inside panels.

### Accent discipline
- **Seafoam** `#56DEC2`: played wave, filled segments, current part, eyebrow, elapsed time, count pill, primary button, play circle, tool dot, keyline, unread dot. Labels on it `#17191A` (11.2:1).
- **Seafoam-dim** (45%): the only second step — `kept` share, heatmap mid levels, current-day piece.
- **Seafoam-wash** `#1E3A35`: the single Trim chip in the player.
- **Amber** `#EDA83C`: 22pt outline header glyphs. Never a fill, never text.
- **Tiles**: flat yellow, crimson, forest, cobalt, orange, sage, violet, cream — content colour only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Pro Rounded | 40 | 800 | −0.6 | `3h 42m`, meta inline after |
| Screen Title | SF Pro Rounded | 32 | 800 | −0.4 | `Queue`, `Inbox` |
| Player Title | SF Pro | 20 | 700 | −0.2 | Centred, 2 lines max |
| Item Title | SF Pro | 15.5 | 600 | −0.1 | Card titles, 2 lines |
| Row Title | SF Pro | 14 | 500 | 0 | Part rows, ranked names |
| Button | SF Pro | 14 | 600 | 0 | Sort buttons, chips |
| Meta | SF Pro | 12.5 | 400 | 0 | `52s · Today 05:36` |
| Tab | SF Pro | 12.5 | 600 | +16% | Uppercase tabs |
| Section | SF Pro | 10.5 | 600 | +16% | Uppercase labels, eyebrows |
| Figure Small | SF Pro | 12 | 600 | 0 | Day totals, durations |
| Tile Code | SF Pro Rounded | 9 | 800 | +0.4 | `ROB` on tiles |

Rounded Heavy only for titles and hero figures. All numerals `.monospacedDigit()`. Section rows: label left, count right. Chinese: PingFang SC Semibold for titles (tracking 0); labels 11pt Medium +8%; no fake bold.

## 4. Component & Surface Craft

- **Header**: amber glyphs 22pt, 14pt apart. Count pill: 22pt, r11, `#17191A` 13/700 label.
- **Tabs**: 3 uppercase labels, 24pt apart, 10pt below title; colour-only selection.
- **Item card**: ≥76pt, r14, 12pt padding; tile 54pt r8; text 12pt right; 26pt Well chevron circle. Unread: 6pt seafoam dot on tile's top-left corner.
- **Sorting card**: 1.2pt seafoam keyline; header row; 28pt mini wave + play glyph; three equal 40pt r11 buttons, 8pt gaps — `Next` seafoam/`#17191A`, `Last` and `Archive` Well/Ink, each with a glyph.
- **Now-reviewing card**: 48pt tile, seafoam eyebrow, 32pt seafoam pause circle, 40pt wave, 6pt segments, seafoam elapsed time.
- **Tool panel**: 56pt, r18, Panel, 12pt inset, four 24pt outline glyphs; active Ink + 4pt seafoam dot 6pt below.
- **Transport strip**: Strip, 56pt + home indicator: chevron-up, back-15, 26pt white play, fwd-30, 28pt mini tile r6.
- **Player**: 32pt Well back circle; centred eyebrow `QUEUE · CLIP 1 OF 7`; amber ellipsis. Art 214pt r22 — the only shadow (black 40% / r24 / y10). Part list: Panel r14, 44pt rows, hairlines; index/check Tertiary, duration right; current row seafoam with wave glyph.
- **Controls**: `1.5×` chip 30pt Well r15; 54pt seafoam play circle; `Trim` chip seafoam-wash, seafoam label.

## 5. Layout, Spacing & Rhythm

- Margin 12; card padding 12; card gap 8; section label 14 above first card; section gap 22.
- Title 20pt below status bar; tabs +10; first card +14.
- Bottom inset = panel 56 + 8 + strip 56 + home indicator + 16; cards scroll beneath the panel.
- Player: art +24, title +22, wave +20, list +20. 4pt grid.

## 6. Data, Media & Interactive States

- **Segmented bar**: 6pt (cards) / 8pt (player), r3, 4pt gaps, widths ∝ part length; current piece fills to the playhead and stops square; future pieces Track.
- **Part-to-whole**: same bar — day totals (label above, figure below) or `41 queued` seafoam / `18 kept` dim / `63 archived` Track, 6pt legend dots.
- **Waveform**: 2pt bars, 2pt gaps, round caps, mirrored; mini 18pt tall, 100pt wide in ranked rows.
- **Heatmap**: 16pt cells r3, 3pt gaps, 5 levels Track → seafoam 25/45/70/100%; peak label seafoam top-right.
- **Selected**: colour only, never a highlighted row.
- **Pressed**: scale 0.98, fill one step lighter.
- **Empty**: one card, seafoam `INBOX ZERO` eyebrow, Secondary line.

## 7. Do's & Don'ts

**Do**
- Cut every progress and part-to-whole into segments matching real parts.
- Keep seafoam to marks; one primary button per screen.
- Let flat saturated tiles carry all non-seafoam colour.
- Keep tabs and labels uppercase and tracked.
- Use tabular numerals for every time and count.

**Don't**
- Never ship a light appearance.
- Never put seafoam on large surfaces or body text.
- Never draw one unbroken progress bar where parts exist.
- Never underline tabs.
- Never fill anything with amber.
- Never keyline every card, or open two sorting cards at once.
- Never use blur, gloss or gradients in the chrome; only the player art may cast a shadow.
