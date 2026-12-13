---
version: alpha
name: Onyx Visor
description: "A dark, playful-but-precise iOS style for a speaking tutor: a green-tinted near-black canvas, smoked-glass capsules with a top-lit hairline, one ice-white pill that carries every primary action, and a polished onyx sphere with a glowing visor floating over low-poly stone slabs. A cyan → violet → pink aurora gradient is the only colour, and it is reserved for 'live' things: the voice, today, the current turn."
colors:
  primary: "#E6F1F3"
  accent: "#52D9F2"
  dark:
    canvas: "#0D1012"
    surface: "#171B1D"
    surface-hi: "#21272A"
    well: "#2A3135"
    hairline: "#FFFFFF1A"
    hairline-soft: "#FFFFFF0F"
    ice: "#E6F1F3"
    ink-on-ice: "#0D1012"
    text: "#F2F6F7"
    secondary: "#939DA1"
    tertiary: "#5C666A"
    aurora-cyan: "#52D9F2"
    aurora-violet: "#8E7DFF"
    aurora-pink: "#F26DB9"
    positive: "#74E4B4"
    hint: "#F2C36B"
    slab-top: "#3A4246"
    slab-side: "#15191B"
typography:
  display: { fontFamily: Avenir Next, fontSize: 34px, fontWeight: 500, lineHeight: 1.12, letterSpacing: -1.0px }
  figure: { fontFamily: Avenir Next, fontSize: 56px, fontWeight: 500, lineHeight: 1.0, letterSpacing: -2.2px }
  title: { fontFamily: Avenir Next, fontSize: 28px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.8px }
  section: { fontFamily: Avenir Next, fontSize: 20px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.4px }
  utterance: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 500, lineHeight: 1.3, letterSpacing: -0.2px }
  row-title: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  pill: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: Avenir Next, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  micro: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  metric: 12px
  icon-tile: 15px
  pill: 20px
  bubble: 22px
  row: 24px
  card: 26px
  hero: 30px
  capsule: 9999px
spacing:
  margin: 18px
  card-padding: 20px
  row-gap: 10px
  card-gap: 12px
  section-gap: 28px
  pill-height: 54px
  row-height: 76px
  dock-height: 62px
---

# Design System: Onyx Visor (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Onyx Visor looks like a small stage at night. The canvas is a near-black with a faint green-blue cast (`#0D1012`) — colder than charcoal, never pure `#000`. On it float **smoked-glass capsules**: surfaces one or two steps lighter than the canvas, each finished with a 1pt hairline that is brighter at the top edge than the bottom, so everything reads as lit from above.

The hero is **Vivo, the tutor**: a polished onyx sphere with a black visor band and two small white eye-capsules that glow cyan. It hovers above chunky low-poly stone slabs, with a thin aurora orbit ring, a handful of four-point sparkles and a soft-cornered speech tag.

Colour is rationed. The **ice pill** (`#E6F1F3`, near-white with a cold tint, black label) is the only bright surface and always means "go". The **aurora gradient** (cyan `#52D9F2` → violet `#8E7DFF` → pink `#F26DB9`) only appears on things that are alive right now: the wordmark dot, waveforms, today's bar, the current turn, the mic halo.

**Key Characteristics:**
- Cold near-black canvas `#0D1012`; surfaces `#171B1D` / `#21272A` with a top-lit 1pt white hairline (16% → 4%)
- One ice-white primary pill per screen: `#E6F1F3`, 20pt continuous radius, 54pt tall, black label
- Onyx sphere tutor: radial gloss, black visor, two white eye-capsules with cyan glow, aurora orbit ring
- Aurora gradient reserved for voice / today / current — never for static chrome
- Geometric sans, medium weight, −0.8 to −1.0 tracking on headlines; two-tone headlines (text + tertiary)
- 40pt circular glass buttons for navigation; floating capsule tab dock with an ice selected segment

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0D1012` — the only background, edge to edge.
- **Surface** `#171B1D` — list rows, chips, the hint capsule.
- **Surface-hi** `#21272A` — cards (as a top-to-bottom gradient into Surface), tutor bubbles, circular buttons.
- **Well** `#2A3135` — ring tracks, progress tracks, the speech tag, metric cells, inactive page dots.
- **Hairline** white 10% (rows, chips); cards use a vertical gradient 16% → 4%.

### Text
- **Text** `#F2F6F7`: headlines, row titles, figures.
- **Secondary** `#939DA1`: translations, metadata, units.
- **Tertiary** `#5C666A`: native-language sub-labels, bar values for past days, the dimmed half of two-tone headlines.

### Action & accent
- **Ice** `#E6F1F3` with **Ink-on-ice** `#0D1012`: primary pill, selected tab segment, user speech bubble, mic button, completed turn segments.
- **Aurora** cyan → violet → pink: live elements only. Single aurora stops (cyan, violet, pink, mint) may tint a scene icon tile at 14% fill / 28% stroke.
- **Positive** `#74E4B4`: deltas and their 13% capsule. **Hint** `#F2C36B`: the lightbulb glyph only.
- Mispronounced word inside an ice bubble: `#C2378A` with a single underline.

Contrast: Text on Canvas 17.3:1; Secondary on Surface 6.3:1; Ink-on-ice on Ice 16.4:1. Tertiary is decorative metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | Avenir Next | 34pt | 500 | −1.0 | Cover headline, two-tone |
| Figure | Avenir Next | 56pt | 500 | −2.2 | Hero stat; unit at 18pt secondary |
| Title | Avenir Next | 27–30pt | 500 | −0.8 | Greeting, screen title, hero card title |
| Section | Avenir Next | 18–20pt | 600 | −0.4 | Group heads, card heads, nav title |
| Utterance | Avenir Next | 17pt | 500/600 | −0.2 | Chat lines (tutor medium, user demibold) |
| Body | Avenir Next | 14.5–16pt | 400 | 0 | Supporting copy, tutor notes, line spacing +3 |
| Meta | Avenir Next | 12.5–14pt | 500 | 0 | Chips, captions, translations |
| Micro | SF Pro Rounded | 10.5–12pt | 600 | 0 | Ring percentages, bar values, timers |

Principles: one family, weight contrast kept narrow (400–600) so size and colour do the work. Sentence case everywhere, no all-caps. Target-language text is always the brighter line; its translation sits beneath in Secondary.

## 4. Component & Surface Craft

- **Ice pill**: 54pt tall (50pt inside cards), 20pt continuous radius, 1pt white 70% inner stroke, cyan 12% glow `r18 / y6`. Optional leading 14pt bold glyph.
- **Glass card**: gradient Surface-hi → Surface, radius 26pt (30pt for hero cards), 16–20pt padding, gradient hairline. No drop shadow — depth comes from the lit edge.
- **Circular button**: 40pt (48pt in the mic dock), Surface-hi fill, white 16% stroke, 16pt medium glyph.
- **Scene row**: 76pt tall, 24pt radius, Surface + hairline. 48pt tinted icon tile (15pt radius) · title + native name inline (title never wraps; the native name scales to 85% then truncates) · meta · trailing 34pt aurora ring with a rounded numeral, or a play glyph when untouched.
- **Tutor bubble**: Surface-hi, 22pt radius with a 6pt bottom-leading corner, 26pt mini-orb sitting at its foot. **User bubble**: Ice, 6pt bottom-trailing corner, a footer of grey waveform + timer + black score capsule.
- **Tab dock**: floating capsule, 28pt side margins, 8pt inner padding; the selected item expands to an ice capsule with glyph + label (single line, never truncated — it takes its natural width first), the rest are glyph-only in Secondary and share what is left.
- **Tutor orb**: radial gloss `#5A656B → #070909`, white → cyan rim light, black visor capsule with two glowing eye-capsules.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; cover copy indents to 26pt so text sits optically inside the pill's corner radius.
- Top chrome: 40pt circular button left, wordmark or title centred, 10pt below the safe area.
- Card gap 12pt, row gap 10pt, section gap 28pt; a section head sits 12pt above its first row.
- The conversation screen does not scroll: header, turn bar, three bubbles, the note card and the mic dock must fit between the safe areas, so translations and the note stay to one line each (bubble gap 10pt).
- Scrolling screens reserve 120pt at the bottom and fade into the canvas behind the tab dock with a 110pt gradient.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 11pt continuous radius, graphite gradient `#4A555A → #2B3236` with an 8% stroke; today's bar is aurora (pink at top) with a violet glow. Values sit above in Micro, weekday labels below.
- **Rings**: Well track + angular aurora stroke with round caps; 3.5pt at 34pt, 7pt at 66pt; numeral centred.
- **Waveforms**: 3pt capsule bars, 3pt gaps, aurora when live, flat grey (`#5C666A`) when recorded.
- **Turn progress**: six 5pt capsules — done = Ice, current = aurora, upcoming = Well.
- **Mic**: 62pt ice disc inside a 74pt ring and 86pt halo; while listening add a 2pt aurora ring and a 10% cyan halo.
- **Pressed**: scale 0.97 and drop the glow; never darken the ice.

## 7. Do's & Don'ts

**Do**
- Keep exactly one ice pill per screen and let it be the brightest thing on it.
- Use aurora only for what is happening now — voice, today, the current turn.
- Show target-language text first and brighter; translation second and greyer.
- Light every surface from above with the gradient hairline.

**Don't**
- Don't use pure black backgrounds or pure white buttons; both carry the cold tint.
- Don't fill buttons or cards with the aurora gradient, and don't apply it to body text.
- Don't use red for mistakes — a pink underline on the word plus a kind note is the whole correction.
- Don't use system `List`, large navigation bars, or all-caps eyebrows.
