---
version: alpha
name: Glade Sleeves
description: "A forest-dark iOS music style: near-black green canvas lit by one soft radial glade glow, a loose scatter of tilted, squircle album sleeves with painterly procedural art, bold tight SF Pro headlines in white, translucent hairline capsules for everything secondary, and a single saturated green that is reserved for 'play' — the solid CTA capsule, the pause disc, the played half of the waveform."
colors:
  primary: "#21D863"
  accent: "#B9F442"
  dark:
    canvas: "#050B09"
    glow: "#0F3D2B"
    surface: "#0F1916"
    raised: "#17241F"
    well: "#1D2D27"
    glass: "#FFFFFF0E"
    hairline: "#FFFFFF1A"
    hairline-strong: "#FFFFFF29"
    ink: "#F5FAF7"
    secondary: "#9DB0A8"
    tertiary: "#61736C"
    green: "#21D863"
    lime: "#B9F442"
    on-green: "#04170D"
    teal: "#38C6B4"
    cream: "#EFE7D2"
  light:
    canvas: "#F3F7F4"
    glow: "#D5F2DF"
    surface: "#FFFFFF"
    raised: "#EBF1ED"
    well: "#DFE8E3"
    glass: "#0B1F160A"
    hairline: "#0B1F161F"
    hairline-strong: "#0B1F1633"
    ink: "#07140E"
    secondary: "#51645C"
    tertiary: "#8B9A93"
    green: "#12B84F"
    lime: "#7FBF12"
    on-green: "#FFFFFF"
    teal: "#1E9E90"
    cream: "#E4D9BC"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  track-title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  pill: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  sleeve-ratio: 22%
  sleeve-hero: 54px
  card-lg: 30px
  card: 26px
  mini-player: 22px
  quick-tile: 16px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 24px
  card-padding: 20px
  card-gap: 12px
  pill-gap: 10px
  section-gap: 26px
  pill-height: 52px
  cta-height: 54px
  chip-height: 36px
  dock-height: 62px
---

# Design System: Glade Sleeves (iOS)

All dimensions are iOS points (1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Fernway**, a fictional player that keeps streams, local files and mixes in one queue.

## 1. Visual Theme & Atmosphere

Glade Sleeves is a listening room at night with one lamp on. The canvas is a green-tinted near-black (`#050B09`); the only lighting is a single radial glow of forest green (`#0F3D2B`) placed behind whatever matters on the screen, with a faint black vignette at top and bottom.

The signature is **the sleeves**: square covers with a generous continuous radius, each tilted a few degrees and casting a deep soft shadow, scattered like records left on a table. They are the only colourful objects, so they read as jewels. Everything else is typographic and translucent: bold white headlines, sage-grey copy, capsules of 5% white with a half-point hairline.

Green is **the play signal**, not decoration. Saturated `#21D863` fills only what starts or indicates sound.

**Key Characteristics:**
- Canvas `#050B09` + one radial glow `#0F3D2B` (radius ≈ 52% of screen height) + vignette
- Tilted squircle sleeves (−13° … +12°), radius 22% of side, shadow `black 45% / r 14% / y 9%`, 0.5pt white-12% rim
- Painterly procedural cover art drawn in Canvas — no photos, no remote images
- Bold SF Pro headlines (700, tight tracking); centred on the cover, left-aligned elsewhere
- Glass capsules and cards: white 5.5% + 0.5pt white 10–16% hairline
- One green for play/active, always with dark ink `#04170D` on top

## 2. Color Palette & Roles

### Canvas & light
- **Canvas** `#050B09` — the only background; never pure black or grey.
- **Glow** `#0F3D2B` — radial 95% → 35% → clear, one per screen (y ≈ 0.16 lists, 0.30 player, 0.40 cover).
- **Glass** white 5.5% — cards, quick tiles, secondary pills, chips.
- **Well** `#1D2D27` — inactive chart bars. Floating chrome uses `#13211C` / `#0C1512` at 94–97%.
- **Hairline** white 10% (0.5pt); white 16% on tappable outlined pills.

### Type
- **Ink** `#F5FAF7` headlines, row titles, figures · **Secondary** `#9DB0A8` subtitles, artists, units · **Tertiary** `#61736C` durations, captions, unselected tabs.

### Signal
- **Green** `#21D863` — CTA, pause disc, selected chip and tab, played waveform, now-playing title, positive delta; tinted wells at 14%.
- **Lime** `#B9F442` — gradient partner only (brand mark, today's bar, avatar) and second data series.

Contrast: Ink on Canvas 18.6:1; Secondary on Canvas 8.6:1; On-green on Green 9.4:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 31pt | 700 | −0.8 | Cover headline (2 lines), screen titles |
| Figure | 54pt | 700 | −2.0 | Hero listening time; units 22pt 600 secondary |
| Track Title | 26pt | 700 | −0.6 | Now-playing title |
| Section | 20pt | 700 | −0.4 | Group heads; trailing action 14pt 500 |
| Pill | 16.5pt | 600–700 | 0 | Capsule button labels |
| Row Title | 16pt | 600 | 0 | Track / artist rows, lyric lines |
| Body | 16pt | 400 | 0 | Cover subtitle, album line |
| Meta | 13–13.5pt | 400 | 0 | Artist, counts, notes |
| Caption / Tab | 12.5 / 10.5pt | 500 / 600 | 0 | Time codes, legends, dock labels |

All SF Pro. Weight does the work: 700 for anything you would say out loud, 400 for what explains. Sentence case only. Times and percentages use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Sleeve**: Canvas art clipped to a continuous rounded rect (22% radius; 54pt on the 252pt hero), white-12% rim, diagonal sheen. Tilt only when floating; list thumbnails (36–48pt) sit square, no shadow.
- **Sleeve scatter (cover)**: six sleeves, 68–96pt, two loose rows; the centre-top one is largest and nearly upright, outer ones tilt away.
- **Hero stack (player)**: 252pt sleeve at −2° with two 170pt neighbours at 55% opacity peeking ±92pt behind (−13° / +12°).
- **Auth pills**: 52pt capsules, icon pinned 22pt from the left, label centred. First is solid white with black ink; the rest are glass.
- **Primary CTA**: 54pt green capsule, on-green bold label, shadow `green 35% / r18 / y8`.
- **Glass cards**: 26–30pt radius, 18–20pt padding, no drop shadow — the glow is the depth.
- **Mini-player**: 22pt radius, 40pt tilted sleeve, 36pt green pause disc, 2pt progress line.
- **Dock**: floating 62pt capsule, 16pt side margins, hairline, shadow `black 50% / r20 / y10`; selected item green. Icons sit in a 24pt box so labels share one baseline; a canvas scrim behind the dock/mini-player turns opaque within ~24pt so list rows never bleed between them.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; floating chrome uses 16pt so it reads wider than content.
- Cover: scatter 228pt → mark → 20pt → headline → 10pt → subtitle → flexible gap → three pills at 10pt gaps → text link → hairline divider with centred caption → CTA.
- Lists: 20–26pt between sections, 14pt from head to sleeve shelf, 10–12pt between tiles and cards.
- Rows: 48pt thumbnail, 14pt gap, 10pt vertical padding; separators start at the text edge.

## 6. Data, Media & Interactive States

- **Week bars**: 24pt capsules up to 96pt tall; inactive in Well, today in lime→green with its value above in green.
- **Genre strip**: 12pt capsule segments, 3pt gaps, ordered green, lime, teal, cream, muted; legend lists the top three as equal columns (15pt bold percentage over dot + 12.5pt name) so it never exceeds the card width.
- **Waveform scrubber**: 56 capsule bars, 40pt tall; played green, remainder white 16%.
- **Transport**: 74pt green pause disc with glow; skip glyphs 26pt Ink; shuffle/repeat green when on.
- **Now playing in lists**: title turns green, duration becomes a waveform glyph; offline tracks get a green download dot.
- **Pressed**: scale 0.97, fill +4% white. Disabled: 40% opacity.

## 7. Do's & Don'ts

**Do**
- Keep one glow per screen and aim it at the focal element.
- Let sleeves carry all the colour; tilt them when they float, square them in lists.
- Use green only for play, progress and selection, with dark ink on top.

**Don't**
- Don't use pure black, neutral grey cards or opaque tinted panels.
- Don't put white text on green or use green for body copy.
- Don't tilt list thumbnails or stack more than three sleeves in a hero.
- Don't add shadows to glass cards, a second accent hue, photos, system `List` styles or all-caps labels.
