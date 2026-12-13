---
version: alpha
name: Glint Tray
description: "A quiet, object-first iOS style: a pure white canvas, matte light-grey trays moulded like a disc-player drawer, and one holographic compact disc seated in each circular well. The disc is the only colour on screen. Type is a tight neutral grotesque in near-black, catalogue codes are tiny monospace, and every primary action is a single solid ink capsule."
colors:
  primary: "#161616"
  accent: "#2F5BEA"
  light:
    canvas: "#FFFFFF"
    tray-hi: "#F3F3F1"
    tray-lo: "#E2E2DF"
    tray-edge: "#C8C8C4"
    well-hi: "#C6C6C2"
    well-lo: "#DCDCD9"
    fill: "#F4F4F2"
    hairline: "#E7E7E4"
    ink: "#161616"
    text: "#2A2A2A"
    secondary: "#8B8B89"
    tertiary: "#B4B4B1"
    bar-idle: "#CFCFCB"
    disc-silver: "#C9D2D6"
    disc-indigo: "#4A5AA6"
    disc-amber: "#6B4514"
    disc-moss: "#2C8040"
    disc-rose: "#CB2F6E"
    disc-violet: "#3A2C8C"
  dark:
    canvas: "#0E0E0E"
    tray-hi: "#2A2A29"
    tray-lo: "#1E1E1D"
    tray-edge: "#121212"
    well-hi: "#151515"
    well-lo: "#232322"
    fill: "#1C1C1B"
    hairline: "#2A2A29"
    ink: "#F5F5F3"
    text: "#E4E4E1"
    secondary: "#8F8F8C"
    tertiary: "#5E5E5B"
    bar-idle: "#3A3A38"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  hero: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  engraved: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.0 }
  code: { fontFamily: SF Mono, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  time: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tray: 44px
  tray-wide: 34px
  tile: 24px
  pill: 9999px
  dock: 9999px
  disc: 9999px
spacing:
  margin: 20px
  tray-inset: 8.5%
  grid-gap: 14px
  row-height: 50px
  section-gap: 28px
  pill-height: 54px
  dock-height: 60px
---

# Design System: Glint Tray (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Glint Tray looks like a product photograph of a small piece of hardware on a white sweep. The canvas is pure white (`#FFFFFF`) and almost empty. On it sit **matte grey trays** — soft squircles moulded top-to-bottom from `#F3F3F1` to `#E2E2DF`, with a white top lip, a darker bottom lip and a long soft shadow so they read as injection-moulded plastic rather than a flat card. Each tray carries a **circular well** pressed into it, and in the well sits **one holographic disc**.

The disc is the entire colour budget. Its surface is a dyed base (silver, indigo, amber, moss, rose, violet) crossed by two opposing wedges of iridescence — cyan, white, pink, yellow — and finished with a black hub ring, a clear plastic collar and a grey spindle hole. Everything else is greyscale, so six discs in a row feel like jewels on a counter.

**Key Characteristics:**
- Pure white canvas; no tinted backgrounds, no dividers between sections
- Matte tray: vertical gradient `#F3F3F1 → #E2E2DF`, 1.5pt lip stroke white → `#C8C8C4`, shadow `black 10% / r16 / y12`
- Recessed well: gradient `#C6C6C2 → #DCDCD9` (dark at top = inset), disc inset 3.5% inside it
- Holographic disc drawn with angular gradients: two opposite sheen wedges plus a faint ghost wedge at +96°
- Solid ink capsule, 54pt tall, as the only primary action; secondary is a `#F4F4F2` capsule
- One cobalt cursor-blue (`#2F5BEA`) signal per screen: live dot, playing index or positive delta

## 2. Color Palette & Roles

### Ink & text
- **Ink** `#161616`: titles, figures, primary pill fill, played waveform bars, today's bar, selected dock item.
- **Secondary** `#8B8B89`: subtitles, metadata, monospace codes, idle dock icons.
- **Tertiary** `#B4B4B1`: track indexes, inactive counters, decorative codes.

### Plastic
- **Canvas** `#FFFFFF` — the only background.
- **Tray** `#F3F3F1 → #E2E2DF` with edge `#C8C8C4` — hero object, grid tiles, now-spinning bar, plays card, tab dock.
- **Well** `#C6C6C2 → #DCDCD9` — only ever a circle holding a disc.
- **Fill** `#F4F4F2` — flat, shadowless: stat tiles, soft pills, version tags, circular icon buttons.
- **Hairline** `#E7E7E4` (1pt) — list separators only, starting at the text edge.

### Disc tones (content colour only)
Silver `#C9D2D6`, Indigo `#4A5AA6`, Amber `#6B4514`, Moss `#2C8040`, Rose `#CB2F6E`, Violet `#3A2C8C`. Each fades radially to a deeper shade at the rim and carries its own three sheen tints. Disc tones never colour text, buttons or chart marks.

### Accent discipline
- **Cobalt** `#2F5BEA`: the 6pt live dot, the playing track's index, the up-delta. One role per screen; never a fill larger than 8pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.9 | Screen titles (Library, Listening) |
| Hero | SF Pro | 30pt | 700 | −0.8 | Cover headline, project title on detail |
| Figure | SF Pro | 46pt | 700 | −1.6 | Headline stat; tile figures at 32pt |
| Section | SF Pro | 20pt | 700 | −0.3 | Group heads (Trays, Who's listening) |
| Title | SF Pro | 16pt | 600 | −0.2 | Project names, track titles, listener names |
| Pill | SF Pro | 17pt | 600 | 0 | Capsule labels |
| Meta | SF Pro | 13pt | 400 | 0 | Counts, edit times, listener notes |
| Engraved | SF Pro | 6.8% of tray width | 500 | 0 | Name pressed into the tray |
| Code | SF Mono | 10–11pt | 500 | 0 | Catalogue codes, uppercase eyebrows |

Principles: bold and tight for names, regular grey for explanation, mono for anything a machine would stamp. Centre-align only on the cover and the detail hero; lists and dashboards are left-aligned. Uppercase is allowed only in monospace eyebrows.

## 4. Component & Surface Craft

- **Tray card**: width `w`, radius `0.19w` continuous, disc well `w − 2 × 0.085w`. With a label the tray grows `0.30w` taller and the name sits centred in that band; without one it stays square. Code at top-left, inset `0.075w`.
- **Disc**: always a perfect circle with a 1.2% white rim highlight. Rotate each instance to a different angle (multiples of ~37°) so no two sheens line up. Standalone discs (avatars, pickers, listeners) get no well and no shadow.
- **Ink pill**: capsule, 54pt, `#161616`, white label, optional 15pt glyph. **Soft pill**: same geometry on `#F4F4F2` with ink label. Pair them 50/50 with a 12pt gap.
- **Stat tile**: flat `#F4F4F2`, 24pt radius, 16pt padding: mono eyebrow → 32pt figure with 15pt unit → one-line note.
- **Track row**: 50pt tall; mono index (22pt column) · title · mono version tag in an 18pt fill capsule · spacer · duration. Hairline starts at 34pt.
- **Tab dock**: a miniature tray — capsule with the tray gradient, lip stroke and shadow, 6pt padding, three 64×48 slots; the selected slot is a solid ink circle with a white glyph.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24–28pt on the cover); grid is 2 columns with a 14pt gutter and 20pt row gap.
- Title block → first object: 20pt. Section gap: 28pt. Tray → caption: 14pt.
- Hero trays are centred and take 56–62% of screen width; never full-bleed.
- Scroll content ends 120pt above the bottom so the dock floats over canvas, not over a tray.
- A 150pt canvas-coloured fade scrim (transparent → opaque by 45%) sits behind the dock, so mid-scroll rows dissolve into the canvas instead of colliding with the capsule.

## 6. Data, Media & Interactive States

- **Bars**: 14pt-wide capsules on a tray; idle `#CFCFCB`, current day ink with its value in mono above. No axes, no gridlines; single-letter day labels.
- **Waveform**: rounded bars at 52% duty; played portion ink, remainder `#D3D3D0`. Used as the scrubber and as the "playing" indicator in a row.
- **Deltas**: cobalt arrow-up-right + percentage in SF Pro 13/600; negative deltas fall back to secondary grey, never red.
- **Playing**: index turns cobalt, title steps to 600, a 52pt mini waveform appears before the duration.

## 7. Do's & Don'ts

**Do**
- Let discs be the only saturated colour; keep every chart mark and control greyscale.
- Give every tray both the lip stroke and the long shadow — one without the other looks flat.

**Don't**
- Don't tint the canvas or put trays on grey bands.
- Don't place photos, cover art or emoji in a well — only discs.
- Don't use more than one ink pill per screen, or colour a pill.
- Don't use system `List`/`Form` styles, large navigation bars or coloured tab tints.
