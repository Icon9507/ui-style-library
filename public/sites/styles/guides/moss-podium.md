---
version: alpha
name: Moss Podium
description: "A dark leaderboard style: a near-black stage lit from upper-centre by a soft bottle-green radial glow, ranked rows of round avatars with tiny medal numerals, and right-aligned neon-green monospaced gains. Chrome is reduced to glassy dark pills; colour belongs to the numbers."
colors:
  primary: "#4BE38A"
  medal-gold-mint: "#5BE39A"
  medal-blue: "#6FA8F0"
  medal-violet: "#A47CEB"
  light:
    stage: "#EEF3F0"
    glow: "#CFE8D9"
    surface: "#FFFFFF"
    chip: "#E2EAE5"
    hairline: "#D5DED9"
    ink: "#0B1411"
    secondary: "#5E6B66"
    tertiary: "#8F9A96"
    gain: "#1E9E57"
  dark:
    stage: "#050A09"
    glow: "#0E2A1E"
    glow-core: "#13402B"
    surface: "#0F1917"
    chip: "#16211F"
    rank-tile: "#18221F"
    hairline: "#1A2421"
    ink: "#F1F5F3"
    secondary: "#9AA6A1"
    tertiary: "#5F6B67"
    gain: "#4BE38A"
typography:
  hero-figure: { fontFamily: SF Mono, fontSize: 56px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  page-title: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  display-name: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section-head: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-name: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 400, lineHeight: 1.2 }
  row-figure: { fontFamily: SF Mono, fontSize: 20px, fontWeight: 500, lineHeight: 1.1 }
  chip-label: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  mono-caption: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 500, lineHeight: 1.2 }
  medal-numeral: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  rank-tile: 7px
  card: 22px
  podium: 18px
  chip: 9999px
  full: 9999px
spacing:
  margin: 16px
  row-height: 78px
  avatar: 48px
  rank-column: 40px
  row-gap: 0px
  section-gap: 28px
  chip-height: 30px
---

# Design System: Moss Podium (iOS)

All dimensions are iOS points (written as `px` above). Reference device: iPhone 17 Pro, 402pt wide. Dark mode is the native mode; the light palette exists only for completeness.

## 1. Visual Theme & Atmosphere

Moss Podium is a **stage**. The whole screen is a near-black green (`#050A09`) and, roughly a third of the way down, slightly right of centre, a large soft **bottle-green radial glow** (`#13402B` core → `#0E2A1E` → transparent at ~70% of screen width) lights it like a spotlight through fog. Nothing else has colour except the numbers. Content sits directly on the stage: there are no list cards, no grouped boxes — rows float in the glow, separated by rhythm, not borders.

The signature move is the **leaderboard grammar**: rank → round avatar → name over a small status chip → right-aligned neon-green monospaced figure over a stack of overlapping badge coins with a `+N` overflow pill. Ranks 1–3 get tiny ribbon medals with coloured numerals (mint, blue, violet); everything from 4 down sits in a plain dark rounded tile with a grey numeral. Read any screen as "who, and by how much".

Chrome is glassy and dark: a time-range pill top-left (`30D` + filter glyph), a centred semibold title, a circular glyph button top-right — all on `#0F1917` fills with a 1pt white-8% stroke and an inner top highlight.

**Key Characteristics:**
- Near-black green stage + one soft radial green glow per screen, never a flat colour
- Figures in SF Mono, neon green `#4BE38A`, always right-aligned, always signed (`+42.6 km`)
- Medal numerals 1–3 in mint/blue/violet discs with tiny ribbon tails; 4+ in dark square tiles
- 48pt round avatars with a 18pt badge disc overlapping bottom-right
- Status chips: dark capsule, 7pt green dot + "Following", or plain "Follow"
- Overlapping 22pt badge coins with a dark `+35` overflow capsule
- No hairlines visible above 6% white; no shadows; glow + glass only

## 2. Color Palette & Roles

### Accent
- **Neon Gain** (`#4BE38A`): figures, deltas, the Following dot, sparkline strokes, the single primary button fill. Never body text, never backgrounds larger than a button.
- **Medals**: Mint `#5BE39A` (1), Blue `#6FA8F0` (2), Violet `#A47CEB` (3). Used only on rank discs, podium tops and their tiny glows.

### Stage & Surfaces (Dark)
- **Stage** `#050A09` — base. **Glow** `#0E2A1E` / **Glow core** `#13402B` — radial light only.
- **Surface** `#0F1917` — glass pills, cards on stats/detail (with 8% white stroke).
- **Chip** `#16211F` — status chips, overflow pills, segment tracks.
- **Rank Tile** `#18221F` — square rank cells for 4+.
- **Hairline** `#1A2421` — only when a list needs a separator; inset to start at the name column.

### Text
- **Ink** `#F1F5F3` — names, titles. **Secondary** `#9AA6A1` — chip labels, meta. **Tertiary** `#5F6B67` — axis labels, rank numerals 4+, captions.

### Coin fills (content, not UI)
`#F2F4F3` (white coin with dark glyph), `#F39A2B` orange, `#1C1F1E` black with white glyph, `#7E5BEF` violet, `#2DC5B4` teal. Each coin 22pt with a 2pt stage-coloured ring so overlaps read cleanly.

## 3. Typography & Hierarchy

- **SF Pro** for names, titles, chips. **SF Mono** for every figure that measures performance. **SF Pro Rounded** only inside medal discs.

| Role | Font | Size | Weight | Colour | Tracking |
|------|------|------|--------|--------|----------|
| Hero figure | SF Mono | 56pt | 600 | Ink or Gain | −1.5 |
| Display name | SF Pro | 28pt | 700 | Ink | −0.5 |
| Nav title | SF Pro | 19pt | 600 | Ink | 0 |
| Row figure | SF Mono | 20pt | 500 | Gain | 0 |
| Row name | SF Pro | 19pt | 400 | Ink | 0 |
| Section head | SF Pro | 17pt | 600 | Ink | 0 |
| Chip label | SF Pro | 15pt | 500 | Secondary | 0 |
| Meta | SF Pro | 14pt | 400 | Secondary | 0 |
| Mono caption | SF Mono | 12pt | 500 | Tertiary | +0.3 |
| Medal numeral | SF Rounded | 12pt | 700 | Stage-dark on medal fill | 0 |

Principles: names are *regular*, not bold — weight goes to figures and titles. Units sit inside the mono string at the same size (`42.6 km`) or 60% size on hero figures. Sentence case; only mono captions may be uppercase.

## 4. Component & Surface Craft

- **Glass pill** (range selector): 44pt tall, capsule, Surface fill, 1pt white 8% stroke, label 16pt mono 500 Ink + `line.3.horizontal.decrease` 15pt Secondary.
- **Glyph button**: 44pt circle, same glass; outline SF Symbol 17pt Ink.
- **Medal disc**: 22pt circle, medal fill, numeral 12pt rounded bold `#06100C`; a 10×9pt ribbon notch below in the same colour at 70% opacity.
- **Rank tile**: 26×26pt, 7pt radius, Rank Tile fill, numeral 14pt 500 Tertiary.
- **Status chip**: 30pt capsule, Chip fill, 12pt horizontal padding, 7pt green dot + 15pt label. "Follow" variant omits the dot.
- **Coin stack**: 22pt coins overlapping by 7pt, then a `+N` capsule (22pt tall, Chip fill, mono 12pt Secondary).
- **Podium block**: stepped columns, 18pt top corners, vertical gradient from medal colour 26% → Surface 0%, 1pt medal-tinted top stroke — green glass lit from above.
- **Primary button**: capsule 52pt, Gain fill, label 17pt 600 `#04140B`. One per screen max.
- **Tab bar**: floating glass capsule 64pt, inset 20pt, 4 glyphs; selected glyph Ink with a 4pt Gain dot under it, others Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; rank column 40pt; avatar 48pt; 14pt between avatar and name.
- Rows 78pt tall with no visible divider — rhythm is the separator.
- Nav bar 56pt below the status bar; section gap 28pt; cards 22pt radius with 18pt padding.
- The "you" row is sticky above the tab bar: a Surface glass slab, 1pt Gain 35% stroke, same row grammar.

## 6. Data, Media & Interactive States

- **Sparklines**: 2pt Gain stroke, round caps, area fill Gain 22% → 0%; final point a 6pt dot with 14pt glow.
- **Step charts**: 2pt stroke in Medal Blue for rank (lower is better, axis inverted); mono 12pt tertiary axis.
- **Bars**: 6pt-wide capsules, Chip for past, Gain for current.
- **Badges grid**: 52pt coin + mono `×4` count; locked coins are outline-only in Tertiary.
- **Selected**: segment = Chip capsule with Ink label; unselected = Tertiary label on nothing.
- **Empty**: a centred dim medal disc in Tertiary and one line of Secondary meta.
- **Negative delta**: `#F2706A` mono; used rarely.

## 7. Do's & Don'ts

**Do**
- Always paint the radial glow; position it behind the most important content.
- Right-align every figure in SF Mono with a sign.
- Keep names regular weight and white; let green carry achievement.
- Reserve medal colours for ranks 1–3.

**Don't**
- Don't use List/Form grouped backgrounds or visible full-width dividers.
- Don't use green for body text or large fills.
- Don't put more than one primary (green-filled) button on a screen.
- Don't use pure black `#000000` or flat grey backgrounds — the stage must be tinted green.
- Don't use photos; avatars are flat gradient discs with initials or glyphs.
