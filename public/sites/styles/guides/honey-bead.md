---
version: alpha
name: Honey Bead
description: "A sunny, confident iOS music style: every screen opens under a honey-yellow glow that melts into a quiet off-white canvas. Heavy, slightly widened black type does the talking, actions are solid black rounded-rectangle buttons, genres are grey tiles with a saturated colour stripe down the left edge, and playback progress is a honey bead with a tiny sparkle riding a thin line. One ember-orange accent marks what is live or loved."
colors:
  primary: "#141414"
  accent: "#F0541E"
  light:
    canvas: "#F7F7F5"
    surface: "#FFFFFF"
    honey: "#FFC83A"
    honey-deep: "#FFB81F"
    honey-soft: "#FFE08C"
    cream: "#FFF4D6"
    tile: "#EEEDEA"
    hairline: "#E4E2DC"
    ink: "#141414"
    text: "#2B2A28"
    secondary: "#77746D"
    tertiary: "#A9A69F"
    ember: "#F0541E"
    stripe-green: "#1FA33B"
    stripe-cyan: "#4FE3E8"
    stripe-blue: "#2F7BF0"
    stripe-violet: "#7B3FD1"
    stripe-pink: "#F56FD0"
    art-navy: "#1D2440"
    art-plum: "#5B4BD6"
  dark:
    canvas: "#141310"
    surface: "#211F1A"
    honey: "#E0A51F"
    honey-deep: "#C98E10"
    honey-soft: "#4A3A12"
    cream: "#2E2815"
    tile: "#2A2823"
    hairline: "#38352E"
    ink: "#F6F4EE"
    text: "#E4E1D9"
    secondary: "#A09C92"
    tertiary: "#6E6A62"
    ember: "#FF6A35"
    stripe-green: "#35C456"
    stripe-cyan: "#5CE9EE"
    stripe-blue: "#5594FF"
    stripe-violet: "#9A68F0"
    stripe-pink: "#FF86DC"
    art-navy: "#2A3358"
    art-plum: "#7466EA"
typography:
  display: { fontFamily: SF Pro (width +0.08), fontSize: 30px, fontWeight: 800, lineHeight: 1.1, letterSpacing: 0px }
  figure: { fontFamily: SF Pro (width +0.08), fontSize: 42px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: SF Pro (width +0.08), fontSize: 23px, fontWeight: 800, lineHeight: 1.12 }
  section: { fontFamily: SF Pro (width +0.08), fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro (width +0.08), fontSize: 16px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.25 }
  tile: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.2 }
  eyebrow: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  genre-tile: 7px
  button: 10px
  art: 10px
  search: 10px
  quick-tile: 14px
  card: 18px
  player: 24px
  bead: 9999px
spacing:
  margin: 20px
  column-gap: 12px
  tile-gap: 10px
  card-padding: 12px
  section-gap: 22px
  button-height: 50px
  compact-button-height: 34px
  genre-tile-height: 50px
  stripe-width: 6px
---

# Design System: Honey Bead (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark column is a derived mapping.

## 1. Visual Theme & Atmosphere

Honey Bead feels like late-afternoon sun coming through a kitchen window onto a record shelf. The top 400–440pt of every screen is a **honey glow** — `#FFB81F` at the status bar, `#FFC83A` behind the title, thinning through `#FFE08C` until it dissolves into the off-white canvas `#F7F7F5`. Two very large, very faint white circles (12–16% white) float inside the glow like lens bokeh. There is no navigation bar and no separator: the title simply sits in the light.

Against that warmth, everything functional is **black and blunt**. Titles are heavy, slightly widened SF Pro in `#141414`. Buttons are solid black rounded rectangles with a 10pt radius — never capsules, never tinted. The contrast of soft yellow and hard black is the whole personality: cheerful, but decisive.

Three small devices make it recognisable. **Stripe tiles**: grey `#EEEDEA` genre tiles with a 6pt saturated stripe on the left edge, each genre its own colour. **Glass quick tiles**: 34% white panes with bubbles in the glow, a white label slab docked at the bottom. And the **bead**: progress is a honey dot with a black pupil and a tiny sparkle, sliding along a 3pt line.

**Key Characteristics:**
- Honey gradient header `#FFB81F → #FFC83A → #FFE08C → #F7F7F5`, with two faint white bokeh circles
- Heavy widened SF Pro titles in near-black; body in neutral SF Pro
- Solid black `#141414` rounded-rectangle buttons (10–12pt radius), white label
- Grey stripe tiles: `#EEEDEA`, 7pt radius, 6pt colour stripe on the leading edge
- Frosted quick tiles: white 34% pane + white label slab, 14pt radius
- Honey bead progress line with sparkle; ember `#F0541E` for live/loved only
- Circular artist avatars and square 10pt-radius cover art, all drawn as flat geometric posters
- Flat off-white tab bar; the active icon gets a small honey dot

## 2. Color Palette & Roles

### Warmth
- **Honey Deep** `#FFB81F`: gradient top, bead fill, progress fill, active-tab dot.
- **Honey** `#FFC83A`: gradient body, chart bars, poster accents.
- **Honey Soft** `#FFE08C`: gradient tail, icon wells, delta capsule.
- **Cream** `#FFF4D6`: poster highlights only.

### Ink & neutrals
- **Ink** `#141414`: titles, every primary button, today's bar, icons.
- **Text** `#2B2A28`: tile labels. **Secondary** `#77746D`: listeners, durations, captions. **Tertiary** `#A9A69F`: track numbers, inactive tabs.
- **Canvas** `#F7F7F5`, **Surface** `#FFFFFF` (cards, banners, player), **Tile** `#EEEDEA`, **Hairline** `#E4E2DC` (tab bar top edge only).

### Accent discipline
- **Ember** `#F0541E`: the record dot top-right, the playing waveform, a filled heart, one eyebrow per screen, today's chart marker. Never a button fill.
- **Stripe colours** (green, cyan, blue, violet, pink, ember): only as the 6pt tile stripe or inside drawn cover art. They never colour text.

Contrast: Ink on Honey 11.6:1; Ink on Canvas 17.2:1; Secondary on Surface 4.7:1. White text only ever sits on Ink.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro, width +0.08 | 30pt | 800 | Screen title in the glow |
| Figure | SF Pro, width +0.08 | 42pt | 800 | Hero stat numerals; units in SF 17 bold secondary |
| Title | SF Pro, width +0.08 | 18–23pt | 800 | Playlist and mix names, 2 lines max |
| Section | SF Pro, width +0.08 | 19pt | 700 | "Top artists", "Moods & genres" |
| Button | SF Pro, width +0.08 | 14–16pt | 700 | Black button labels |
| Row Title | SF Pro | 15pt | 700 | Artist, track and tile-slab names |
| Tile | SF Pro | 14.5pt | 500 | Genre tile label |
| Eyebrow | SF Pro | 13pt | 600 | Line above the display title, Ink 62% |
| Meta | SF Pro | 12–13pt | 400 | Listeners, counts, durations |
| Tab | SF Pro | 11pt | 700 / 500 | Tab labels |

Principles: weight, not colour, creates hierarchy — 800 for names, 700 for sections, 400 for facts. Sentence case throughout; the only capitals are the tiny badges on chart posters. Durations and counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Header**: eyebrow + display title left, a 28pt ink ring with a 9pt ember dot right. No bar, no blur.
- **Search field**: 46pt, white 52% over the glow, 10pt radius, bold ink magnifier, no border.
- **Quick tile**: three across, 12pt gaps. Glass pane with one 64pt and one 16pt bubble; 64pt icon zone (26pt bold SF Symbol); white slab with name + count.
- **Feature card**: white, 18pt radius, 12pt padding, shadow `black 5% / r14 / y6`. 124pt poster left; ember eyebrow, heavy two-line title, meta, then a 34pt black Play button and a grey square shuffle button.
- **Stripe tile**: 50pt tall, two columns, 12pt column gap, 10pt row gap. Stripe is flush to the edge and clipped by the 7pt radius.
- **Import banner**: 58pt white row, 12pt radius: 30pt ember circle with a link glyph, bold label, compact black button.
- **Track row**: 52pt; number (or ember waveform), bold title over secondary artist, duration, ellipsis. The playing row sits on a white 12pt-radius slab with a faint shadow.
- **Player panel**: white, 24pt radius, shadow `black 10% / r22 / y8`; bead line, timestamps, and a 68×46pt black rounded-rectangle pause key between ink transport glyphs.
- **Tab bar**: flat canvas with a 0.5pt hairline on top; 21pt glyphs; active = Ink glyph + 10pt honey dot at bottom-right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; two-column grids use a 12pt gutter.
- Title block → first module 14–18pt; module → section title 22–24pt; section title → content 12pt.
- Horizontal shelves bleed to the screen edge and start at the 20pt margin; art is 112–118pt square.
- The honey glow must end above the second module so lower content rests on plain canvas.
- Bottom chrome (mini player 12pt inset, tab bar) is docked; scroll content gets a 24pt tail.

## 6. Data, Media & Interactive States

- **Week bars**: seven 24pt-wide bars, 7pt radius, honey fill; today is Ink with a 6pt ember dot above. No axes or gridlines — only single-letter day labels.
- **Genre share**: stripe tile, 54pt, with a 4pt white track and an Ink fill; percentage right-aligned in bold.
- **Delta**: honey-soft capsule, ink arrow + value. Never red or green.
- **Bead line**: 3pt track (Ink 10%), honey fill, 18pt bead with white 2pt ring, 5pt offset pupil, 9pt sparkle up-right.
- **Cover art**: flat three-colour posters drawn in Canvas — sun and horizon, rings, diagonals, overlapping discs, waves, dot grid. No photos, no gradients inside art.
- **Avatars**: 54pt circles, a two-tone head-and-shoulders silhouette on a saturated field.
- **Pressed**: black buttons dim to 80%; tiles darken to `#E4E3DF`. **Selected chip**: black fill, white label; others white.

## 7. Do's & Don'ts

**Do**
- Let the honey glow fade fully into the canvas; keep the lower half calm and neutral.
- Make every primary action a solid black rounded rectangle.
- Give each genre exactly one stripe colour and keep the tile itself grey.
- Use the bead wherever something progresses — playback, imports, onboarding steps.

**Don't**
- Don't use honey as a text colour or a button fill; it is light, not ink.
- Don't round buttons into capsules or add borders to cards.
- Don't put more than two ember elements on a screen besides the record dot.
- Don't use photos, gradients or glows inside cover art; posters stay flat.
- Don't add nav bars, separators or grouped-list chrome under the glow.
