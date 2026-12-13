---
version: alpha
name: Lacquer Glow
description: "A night-studio iOS style for an AI songwriting app: pitch-black canvas, a grainy acid-lime haze bleeding down from the status bar, graphite cards, and one lacquered lime capsule that throws its own light onto the floor beneath it. Genres are tiny vinyl records, the selected tab sits on a lime orb, and a wide geometric SF Pro gives titles and buttons a record-sleeve confidence. Gold appears once, on the membership badge."
colors:
  primary: "#C6F221"
  accent: "#F4D56A"
  dark:
    canvas: "#050604"
    surface: "#181A16"
    surface-hi: "#24271F"
    hairline: "#30342A"
    lime: "#C6F221"
    lime-hi: "#E6FF6A"
    lime-low: "#9FD400"
    lime-deep: "#7DB100"
    moss: "#3A4712"
    moss-dark: "#1D230C"
    haze-top: "#A9D81C"
    haze-mid: "#6E9410"
    gold: "#F4D56A"
    gold-deep: "#C99A2E"
    text: "#FFFFFF"
    secondary: "#A2A69A"
    tertiary: "#666A5E"
    on-lime: "#0B0D05"
    vinyl: "#0E0F0D"
    chip-fill: "#33362F"
typography:
  header: { fontFamily: SF Pro Expanded, fontSize: 21px, fontWeight: 700, lineHeight: 1.1 }
  figure: { fontFamily: SF Pro Expanded, fontSize: 54px, fontWeight: 800, lineHeight: 1.0 }
  cta: { fontFamily: SF Pro Expanded, fontSize: 18px, fontWeight: 800, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 600, lineHeight: 1.2 }
  subsection: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.25 }
  prompt: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  chip: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.4px }
  tab: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  thumb: 12px
  card: 24px
  prompt-card: 26px
  media-card: 22px
  chip: 9999px
  capsule: 9999px
  orb: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 14px
  chip-gap: 8px
  section-gap: 22px
  cta-height: 62px
  chip-height: 40px
  tab-height: 84px
---

# Design System: Lacquer Glow (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only. Sample product: **Humwell**, an AI songwriting studio.

## 1. Visual Theme & Atmosphere

Lacquer Glow is a recording booth with the lights off and one sign switched on. The canvas is near-black with a faint green cast (`#050604`), and everything that matters is lit by a single colour: **acid lime** (`#C6F221`). Lime is treated as a light source, not a fill — it hazes down from the top of the screen like stage fog, it pools under the primary button, it sits as an orb behind the active tab.

The signature object is the **lacquer capsule**: a full-width pill with a three-stop lime gradient, a white specular bloom along its top edge, a 1pt light-to-dark rim, and a blurred copy of itself 12pt below acting as its own floor reflection. It looks wet and slightly inflated, like a pressed enamel key. There is exactly one per screen.

The second motif is **vinyl**. Genre choices are 78pt records with coloured centre labels and a name pill overlapping the bottom edge; the player screen is a record on a lime disc with diagonal speed streaks and a tonearm. Everything else — prompt card, stat cards, lyric card — is quiet graphite (`#181A16`) with large 22–26pt continuous corners, so the lime never has to compete.

**Key Characteristics:**
- Near-black canvas `#050604`; graphite cards `#181A16` with a 0.5pt white-6% edge, no drop shadows
- Top haze: vertical gradient `#A9D81C → #6E9410 → clear` over 110–260pt with 1pt black film grain
- One lacquer capsule per screen: 62pt tall, gradient `#E6FF6A → #C6F221 → #9FD400`, near-black label `#0B0D05`
- Wide SF Pro (expanded width, 700–800) for the header, big numerals and capsule labels only
- Outlined 40pt mood chips; selected chip = lime outline + lime text on `#1D230C`
- Vinyl genre tokens with overlapping name pills; selected one gets a 2pt lime ring and lime pill
- Tab bar: glowing lime hairline on top, selected icon sits on a 58pt radial lime orb
- Gold gradient capsule reserved for the membership badge

## 2. Color Palette & Roles

### Light sources
- **Lime** `#C6F221`: primary fills, active tab text underline, selected chip outline, played waveform, current lyric line, positive deltas.
- **Lime Hi** `#E6FF6A`: top stop of every lacquer gradient, hero numerals.
- **Lime Low / Deep** `#9FD400` / `#7DB100`: bottom stop and rim of lacquer surfaces, orb falloff.
- **Haze** `#A9D81C → #6E9410 → #2B3A08 → clear`: status-bar fog. Full strength on Compose, 18–22% on the other screens.

### Surfaces
- **Canvas** `#050604` — the only background.
- **Surface** `#181A16` — prompt card, stat cards, lyric card, round icon buttons.
- **Surface Hi** `#24271F` — nested controls inside a card (shuffle chip, toggle track).
- **Moss** `#3A4712` / **Moss Dark** `#1D230C` — inactive bars, selected-chip fill, icon wells.

### Text
- **Text** `#FFFFFF`, **Secondary** `#A2A69A` (tags, captions), **Tertiary** `#666A5E` (inactive tabs, off-beat lyrics, axis labels).
- **On-Lime** `#0B0D05` — the only label colour allowed on lime. Never white on lime.

### Accent discipline
- **Gold** `#FFF0A8 → #F4D56A → #C99A2E` appears only on the PLUS badge with brown `#3A2A05` text.
- Cover art may use any colour; UI chrome may not. No red/green status colours — up-deltas are lime, everything else is grey.

Contrast: On-Lime on Lime 15.8:1; Text on Surface 17.1:1; Secondary on Canvas 8.2:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Header | SF Pro Expanded | 21pt | 700 | Screen title, top-left |
| Figure | SF Pro Expanded | 54pt | 800 | Hero stat numeral in Lime Hi |
| CTA | SF Pro Expanded | 18pt | 800 | Lacquer capsule label with a leading glyph |
| Section | SF Pro | 21pt | 600 | "Editor's Picks" |
| Subsection | SF Pro | 17–18pt | 600 | Card titles, "Pick a style" |
| Row title | SF Pro | 17pt | 500 | Track names |
| Chip | SF Pro | 15pt | 500 | Mood chips, segmented labels |
| Meta | SF Pro | 12–14pt | 400–600 | Tags, durations, counters (`.monospacedDigit()`) |
| Eyebrow | SF Pro | 11pt | 700, +1.4 | "NOW SPINNING" only |
| Tab | SF Pro | 13pt | 600 / 500 | Tab labels |

Principles: expanded width is a spotlight — if more than three elements on a screen use it, remove one. Long titles drop back to standard width. Sentence case everywhere except the single eyebrow.

## 4. Component & Surface Craft

- **Lacquer capsule**: layers bottom-to-top — blurred lime capsule (r18, 55%, y+12, inset 26pt); gradient capsule; radial white bloom from top-centre (55% → 0, inset 3pt); 1pt rim white-70% → lime-deep. Label On-Lime with a heavy `sparkles` glyph. Mini version (32pt) drops the bloom and uses a simple lime shadow.
- **Prompt card**: 26pt radius, 20pt padding, 226pt tall. Footer row: shuffle chip (Surface Hi, 36pt), trash glyph, right-aligned label + custom toggle (50×30 track, 24pt white knob).
- **Mood chips**: 40pt outlined capsules, 1pt white-28%; the leading "Tuning" chip has a brighter white-55% outline and a slider glyph.
- **Vinyl token**: Canvas-drawn disc — radial graphite, 0.6pt groove rings, two sheen wedges, gradient label, 6.5% spindle hole. Name pill overlaps the disc by 12pt.
- **Tab bar**: no blur; a 1pt horizontal lime gradient line fading at both ends; orb = radial `lime → lime-deep → clear`, 58pt.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; the lacquer capsule breaks it and runs at 14pt so it feels wider than the content.
- Header row 44pt; first block 8–10pt below; cards 14pt apart; section headings 22pt above.
- Horizontal rails (mood chips, vinyls, picks) bleed off the right edge — always leave a partial item visible.

## 6. Data, Media & Interactive States

- **Bars**: 22pt-wide capsules, minimum height equals width so small values stay round. Inactive = `#4D5F16 → #3A4712`; the peak day gets the full lacquer gradient plus a blurred lime twin behind it. Values sit above each bar; the peak's value and weekday turn lime/white.
- **Ring**: 9pt stroke, round cap, lime gradient on a black-35% track, lime shadow r6; expanded numeral centred.
- **Style mix**: one 12pt segmented capsule bar in four lime-to-moss steps (`#C6F221`, `#8FB312`, `#566B10`, `#30362A`) with 3pt gaps; legend below in four equal columns.
- **Waveform**: 56 rounded bars; played = Lime, unplayed = `#3A3E33`; a 2.5pt white playhead with lime glow.
- **Pressed**: capsule scales to 0.97 and its floor glow drops to 30%. **Disabled**: capsule becomes Moss with Tertiary label, no glow.

## 7. Do's & Don'ts

**Do**
- Treat lime as light: gradient + bloom + floor glow, never a flat rectangle.
- Keep one lacquer capsule per screen and let it be the widest thing on it.
- Put near-black text on lime, always.

**Don't**
- Don't add a second accent hue to chrome; gold belongs to the membership badge alone.
- Don't use drop shadows on graphite cards — only lime objects cast light.
- Don't set body copy or long titles in the expanded width.
- Don't use system `List`, grouped forms, translucent bars or large nav titles.
