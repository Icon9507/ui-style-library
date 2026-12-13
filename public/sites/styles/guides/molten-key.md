---
version: alpha
name: Molten Key
description: "A dark studio lit by one molten key: soft-black canvas under an ember haze, borderless graphite panels, grey capsule chips and white helper discs. Only the full-width molten capsule — orange to coral, mottled with amber like heated metal — and the live waveform carry colour."
colors:
  primary: "#FE502A"
  accent: "#F2306E"
  light:
    canvas: "#FBF8F6"
    haze: "#F6E6DF"
    panel: "#FFFFFF"
    chip: "#F0ECE9"
    outline: "#E2DCD8"
    hairline: "#ECE7E3"
    ink: "#17161A"
    secondary: "#66636B"
    tertiary: "#A19DA6"
    disc: "#17161A"
    disc-glyph: "#FFFFFF"
    molten-fleck: "#FFA033"
    stop: "#FF3B1F"
  dark:
    canvas: "#101012"
    haze: "#3E2925"
    panel: "#1C1B20"
    chip: "#2A292E"
    outline: "#3A393F"
    hairline: "#2A292E"
    ink: "#FFFFFF"
    secondary: "#A6A5AB"
    tertiary: "#6C6B72"
    disc: "#FFFFFF"
    disc-glyph: "#101012"
    molten-fleck: "#FFA033"
    stop: "#FF3B1F"
typography:
  timer: { fontFamily: SF Pro Display, fontSize: 52px, fontWeight: 500, lineHeight: 1.0, letterSpacing: -1.0px }
  request: { fontFamily: SF Pro Display, fontSize: 20px, fontWeight: 500, lineHeight: 1.35, letterSpacing: -0.2px }
  summary: { fontFamily: SF Pro Display, fontSize: 19px, fontWeight: 500, lineHeight: 1.32, letterSpacing: -0.2px }
  screen-title: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 500, lineHeight: 1.2, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro Text, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.25, letterSpacing: -0.1px }
  capsule: { fontFamily: SF Pro Text, fontSize: 16px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  body: { fontFamily: SF Pro Text, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4, letterSpacing: 0px }
  section: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  chip: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0px }
  axis: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  tab: { fontFamily: SF Pro Text, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  thumb: 8px
  check: 9999px
  inner: 14px
  panel: 18px
  chip: 9999px
  disc: 9999px
  capsule: 9999px
spacing:
  margin: 14px
  panel-padding: 14px
  panel-gap: 8px
  section-gap: 20px
  chip-height: 34px
  disc: 36px
  capsule-height: 52px
  tab-height: 83px
---

# Design System: Molten Key (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A dark studio with one light source. Soft black canvas `#101012`; the top ~160pt carries an ember haze (`#3E2925` fading to canvas), like a forge just off-screen. Content sits on borderless graphite panels `#1C1B20`, one tone up, no shadow.

The signature anchor is **the molten capsule**: a full-width 52pt pill pinned above the tab bar, a mottled gradient — orange `#FE502A` into coral `#F2306E`, amber `#FFA033` flecks like heated metal — with a white glyph and label. It is the only saturated object on a working screen. The second anchor is **the live waveform**: mirrored bars in the same gradient, amber at the tips, crossing the full width while the product listens.

Everything else is grey restraint: capsule chips, white helper discs, grey section labels with a tiny chevron. The user's own words are the largest text on screen. **Mode:** dark-led; light is a supported counterpart, but every reference render is dark.

**Key Characteristics:**
- Canvas `#101012` + 160pt ember haze `#3E2925`
- Borderless panels `#1C1B20`, 18pt radius, no shadow
- One molten gradient, only on the capsule and waveform
- 34pt chips: selected `#2A292E` + check; unselected 1pt `#3A393F` outline
- 36pt white helper discs, black glyphs, panel top-right
- 56pt result tiles: generated colour fields with a waveform glyph
- Stop square `#FF3B1F` only while capturing
- Flat 5-item tab bar; selected white, others tertiary

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: request, titles, timer, selected tab, capsule label.
- **Secondary** `#A6A5AB`: section labels, meta, past transcript, bullets.
- **Tertiary** `#6C6B72`: timestamps, axis, counters, unselected tabs.

### Surfaces
- **Canvas** `#101012` — the only background, tab bar included.
- **Haze** `#3E2925` — top gradient only.
- **Panel** `#1C1B20` — request block, list cards, transcript, summary, action list.
- **Chip / key** `#2A292E` — selected chips, header discs, checked boxes, in-panel separators.
- **Outline** `#3A393F` — 1pt border of unselected chips, control discs, empty checks.

### Accent discipline
- **Molten** `#FE502A`→`#F2306E`, flecks `#FFA033`: capsule and waveform only.
- **Stop** `#FF3B1F`: flat capture square only.
- **Result tiles**: muted generated fields (`#A4482F`, `#9A7224`, `#6E2A2E`, `#7A4A38`) — content, never UI.
- Light: canvas `#FBF8F6`, panel `#FFFFFF`, chip `#F0ECE9`, outline `#E2DCD8`, ink `#17161A`/`#66636B`/`#A19DA6`; discs invert to black.

Contrast: Ink on Panel 16.6:1; Secondary on Panel 7.4:1; Tertiary on Canvas 3.6:1 (metadata only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Timer | SF Pro Display | 52pt | 500 | −1.0 | Live elapsed time |
| Request | SF Pro Display | 20pt | 500 | −0.2 | User prompt, live line |
| Summary | SF Pro Display | 19pt | 500 | −0.2 | Summary headline |
| Screen title | SF Pro Text | 17pt | 500 | −0.2 | Header title |
| Row title | SF Pro Text | 15.5pt | 500 | −0.1 | Cards, action items |
| Capsule | SF Pro Text | 16pt | 500 | 0 | Capsule label |
| Body | SF Pro Text | 14.5pt | 400 | 0 | Bullets, past transcript |
| Section | SF Pro Text | 14pt | 400 | 0 | Group labels + ›|
| Chip | SF Pro Text | 13pt | 500 | 0 | Chip and meta-pill labels |
| Meta | SF Pro Text | 13pt | 400 | 0 | Time · length · count |
| Axis | SF Pro Text | 11pt | 400 | 0 | Waveform ticks |
| Tab | SF Pro Text | 10.5pt | 500 | 0 | Tab labels |

Principles: one plain grotesk, Medium and Regular only; sentence case; `.monospacedDigit()` for times and counts. Chinese: PingFang SC Medium for the request and titles, PingFang SC Regular for labels and meta; CJK line height 1.45, tracking 0.

## 4. Component & Surface Craft

- **Header**: no large title. Left: 17pt title + 13pt secondary subtitle (centred on Capture/Detail, with a 36pt `#2A292E` back disc left). Right: 36pt `#2A292E` disc, 18pt white glyph.
- **Request panel**: 14pt padding. `Your request ›` ··· two 36pt white discs (8pt gap); request text 12pt below; hairline, then attachment row: 48pt thumb, title + meta, trailing `×` tertiary.
- **Chips**: 34pt capsule, 14pt h-padding, 8pt gaps, wrapping. Selected: `#2A292E` fill + 12pt check. Unselected: transparent + 1pt `#3A393F`. Meta pills = outlined chips with a 15pt glyph.
- **Note card**: panel, 12pt padding; 56pt tile (8pt radius) + 12pt + title / two meta lines + trailing 36pt white disc with black `↗`.
- **Molten capsule**: full width minus 2×14pt, 52pt; gradient ~100° plus 2–3 soft amber radial blooms (40%, r≈60pt); glow `#F2306E` 25% / r24. White 18pt glyph + label. 12pt above the tab bar.
- **Transcript**: 16pt padding; name 13 secondary + time; past text secondary; live line in Request role with 2pt caret.
- **Capture controls**: 52pt outlined discs for Pause/Mark, 13pt label 8pt below; centre 68pt disc holding a 24pt `#FF3B1F` square (5pt radius).
- **Action list**: 44pt rows: 20pt check circle (done = `#2A292E` + white check), title + owner 13 secondary, date tertiary right; 0.5pt separators from the text edge.
- **Tab bar**: 83pt, flat on canvas, 5 items, 24pt glyphs; selected white. No blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 14pt; panel padding 14–16pt; panel gap 8pt; section gap 20pt (label to content 8pt).
- Bottom content inset ≥ 160pt to clear capsule + tab bar.
- Fade content to canvas over 24pt above the capsule.
- 4pt grid; one capsule per screen, always bottom-most.

## 6. Data, Media & Interactive States

- **Waveform**: 3pt bars, 2pt gaps, round caps, mirrored, max 150pt; gradient orange → coral left→right, amber tips on tall bars. Playhead 1pt white at ~80% width; future = 1pt dotted `#3A393F` line; 11pt tertiary ticks, `now` at the playhead.
- **Timer**: centred 52pt white + 24pt tertiary tenth; `Recording · source` 14 secondary below.
- **Selected**: `#2A292E` fill + check, never gradient.
- **Pressed**: chips/discs `#3A393F`; capsule scale 0.98.
- **Disabled**: capsule `#2A292E`, tertiary label.
- **Empty**: one panel, grey glyph, one line; capsule stays.

## 7. Do's & Don'ts

**Do**
- Make the user's request the largest text on a working screen.
- Keep the molten capsule full width, 52pt, pinned above the tab bar or keyboard.
- Draw the waveform in the capsule's gradient.
- Depth from haze and glow only.
- White discs for helpers, dark discs for header chrome.

**Don't**
- Never add a second gradient or put it on text, icons or outlines.
- Never use cool accent colours.
- Never use flat orange buttons.
- Never use glass blur.
- Never show white panels in the dark appearance.
- Don't add panel shadows or borders.
- Don't show the stop square outside capture.
