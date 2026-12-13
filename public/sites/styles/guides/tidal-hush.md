---
version: alpha
name: Tidal Hush
description: "A night-sound journal in deep teal dusk: one top-to-bottom gradient from ink navy to sea-slate, bold rounded white headlines, dark 'well' capsules with a thin steel-blue rim, and a single bright cyan pill with a lighter rim as the only solid action. Data is drawn as soft rounded bars in a four-step loudness scale — teal, amber, orange, coral — sitting on striped night panels."
colors:
  primary: "#0B93D6"
  accent: "#4FB9F0"
  dark:
    canvas-top: "#101C27"
    canvas-mid: "#17303F"
    canvas-low: "#2C566E"
    panel: "#0E1E28"
    band: "#132A36"
    well: "#12242E"
    stroke: "#3C6076"
    stroke-soft: "#29475A"
    cta: "#0B93D6"
    cta-rim: "#56BDEE"
    ink: "#FFFFFF"
    mist: "#C4D6E2"
    fog: "#86A3B5"
    dim: "#587789"
    quiet: "#45C8C2"
    light: "#F3C552"
    loud: "#F28B3D"
    epic: "#EA5460"
  light:
    canvas-top: "#EEF5F9"
    canvas-mid: "#E2EEF4"
    canvas-low: "#CFE2EC"
    panel: "#FFFFFF"
    band: "#F1F7FA"
    well: "#F4F9FB"
    stroke: "#A9C3D2"
    stroke-soft: "#CADBE5"
    cta: "#0B93D6"
    cta-rim: "#0A7FBA"
    ink: "#0E1E28"
    mist: "#2F4A5A"
    fog: "#5E7C8E"
    dim: "#8FA8B6"
    quiet: "#1FA39D"
    light: "#C9960F"
    loud: "#D96F1E"
    epic: "#D23A48"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 35px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 700, lineHeight: 1.15 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  lede: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 400, lineHeight: 1.35 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 2.4px }
  axis: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bar: 9999px
  date-tile: 15px
  row: 22px
  panel: 24px
  hero: 28px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 20px
  cover-margin: 26px
  panel-padding: 18px
  hero-padding: 20px
  row-gap: 10px
  section-gap: 26px
  cta-height: 56px
  chip-height: 38px
  dock-height: 64px
---

# Design System: Tidal Hush (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the native mode; the light map exists only for parity.

## 1. Visual Theme & Atmosphere

Tidal Hush looks like the sky twenty minutes after the lamp goes off. The whole screen is **one vertical gradient** — ink navy `#101C27` at the status bar, deepening teal `#17303F` through the middle, lifting to sea-slate `#2C566E` at the home indicator.

Everything on top is **capsule-shaped and rimmed**. Options, filters and icon buttons are dark wells (`#12242E`) with a 1pt steel-blue rim (`#3C6076`); they read as pressed into the sky rather than floating on it. Exactly one element per screen is solid: the **cyan action pill** (`#0B93D6`) with a lighter rim (`#56BDEE`) and a soft cyan glow beneath.

Type is **SF Pro Rounded, bold, white** — friendly and confident, centred on onboarding and left-aligned once you are inside. Data is drawn as rounded bars in a four-step loudness scale that warms as it gets louder: teal → amber → orange → coral.

**Key Characteristics:**
- Full-bleed gradient `#101C27 → #17303F → #2C566E`; no flat background anywhere
- Dark well capsules with 1pt `#3C6076` rim; selected = cyan 22% tint + `#56BDEE` rim
- One solid cyan pill per screen, 56pt tall, rim + `cyan 35% / r18 / y8` glow
- Panels `#0E1E28` at 78% over the gradient, 24–28pt continuous radius, 1pt `#29475A` rim
- Loudness scale: Quiet `#45C8C2`, Light `#F3C552`, Loud `#F28B3D`, Epic `#EA5460`

## 2. Color Palette & Roles

### Sky & surfaces
- **Canvas gradient** `#101C27` / `#17303F` / `#2C566E` (stops 0, 0.45, 1): the only background.
- **Panel** `#0E1E28` @ 78%: cards, rows, the dock (100%, opaque). Always darker than the sky behind it.
- **Band** `#132A36`: alternate stripe in chart panels.
- **Well** `#12242E`: capsule chips, icon circles, date tiles, bar tracks, ring track.
- **Stroke** `#3C6076` (interactive rims) and **Stroke-soft** `#29475A` (panel rims, dividers).

### Text
- **Ink** `#FFFFFF`: headlines, figures, row titles.
- **Mist** `#C4D6E2`: lede copy, chip labels, status words.
- **Fog** `#86A3B5`: metadata, captions, legends.
- **Dim** `#587789`: axis labels, inactive tab items.

### Action
- **Cyan** `#0B93D6` fill + `#56BDEE` rim: the primary pill, the playing clip button. **Sky** `#4FB9F0` for links, icon glyphs, played waveform and "today" bar.

### Loudness scale (data only)
Quiet teal, Light amber, Loud orange, Epic coral. They colour bars, 6–8pt status dots and delta figures — never buttons, never backgrounds larger than a 14% tint capsule.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 35pt | 700 | 0 | Cover headline, centred, 2 lines |
| Title | SF Pro Rounded | 29–33pt | 700 | 0 | Screen titles and greeting |
| Figure | SF Pro Rounded | 54pt | 700 | 0 | Hero score; ring figure is 34% of ring size |
| Section | SF Pro Rounded | 19pt | 700 | 0 | Group heads, with a 14pt sky link on the right |
| Lede | SF Pro Rounded | 18pt | 400 | 0 | Cover subtitle in Mist, centred |
| Pill | SF Pro Rounded | 19pt | 600 | 0 | Primary action label |
| Chip | SF Pro Rounded | 14–15pt | 500 | 0 | Well capsule labels |
| Row title | SF Pro Rounded | 16pt | 600 | 0 | Factor names, clip times |
| Axis / Tab | SF Pro Rounded | 11pt | 600 | 0 | Hour ticks, dock labels |

Principles: one family, weight does the work. Sentence case; the wordmark is the single all-caps string. Scores and times use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Primary pill**: full capsule, 56pt (52pt inside cards), `#0B93D6`, 1.2pt `#56BDEE` inner rim, white 19pt semibold label, optional 16pt bold glyph, glow `cyan 35% / r18 / y8`.
- **Well capsule**: 36–40pt tall, 16pt horizontal padding, `#12242E`, 1pt `#3C6076` rim. Selected swaps to cyan 22% fill, `#56BDEE` rim, white label, sky glyph.
- **Panel**: `#0E1E28` 78%, continuous radius 22 (rows) / 24 (cards) / 28 (heroes), 1pt `#29475A` rim, no shadow.
- **Night row**: 46×52 date tile (well, 15pt radius, weekday 10.5pt over day 21pt) · mini loudness bars + caption · score 27pt bold with a status dot.
- **Icon circle**: 44pt well circle with rim, 16pt semibold Mist glyph; 38pt variant inside lists with a Sky glyph.
- **Cover art**: 22pt-radius striped panel; a white tile rotated +13° with a cyan waveform glyph, and a near-black score card rotated −7°, both with deep soft shadows.
- **Dock**: floating capsule, 22pt side margins, 7pt inner padding, 50pt segments; selected segment cyan 26% with a rim; others Fog. Fully opaque, sitting on a 150pt sea-slate `#2C566E` fade so scrolled rows dissolve before reaching it. The Tonight chip row ends in a 36pt well circle with a plus glyph (add factor) so it never clips.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (26pt on the cover); panel padding 18pt, heroes 20pt, rows 12–14pt.
- Row gap 10pt; card gap 12pt; section gap 26pt with 12pt between label and content.
- Cover stacks centred: hairline → wordmark (30pt) → headline (16pt) → lede (14pt) → art (30pt) → pill pinned low → quiet text link.
- Scroll content keeps 120pt bottom inset so nothing hides under the dock.

## 6. Data, Media & Interactive States

- **Loudness bars**: fully rounded columns, 1.6–3pt gaps, colour by threshold (<30% quiet, <58% light, <84% loud, else epic); silent minutes fall back to a 3pt `#3C6076` stub.
- **Night map**: bars over eight alternating bands; a 1.5pt white playhead with a white capsule time flag; hour ticks in Dim beneath.
- **Trend bars**: 14pt-wide capsules on full-height well tracks, coloured by score band; the latest night is Sky; a dashed Fog line marks the average.
- **Score ring**: 12pt round-capped stroke, angular teal → sky → cyan gradient on a well track.
- **Waveform**: centred rounded sticks in Mist 55%; the played portion turns Sky.
- **Deltas**: capsule with 14% tint + 50% rim of the scale colour; positive = teal, negative = orange. No red/green pair.

## 7. Do's & Don'ts

**Do**
- Keep the gradient visible between panels — it is the atmosphere.
- Give every interactive shape a 1pt rim; rims replace shadows.
- Use one solid cyan pill per screen and let everything else stay a dark well.
- Round every bar cap, and let chart colour mean loudness only.

**Don't**
- Don't use pure black, flat grey cards, or drop shadows on panels.
- Don't fill chips with the loudness colours or use them for buttons.
- Don't mix in a serif or default SF Pro; the rounded face is the voice.
- Don't use square bars, sharp corners, or system `List`/`Form` styling.
