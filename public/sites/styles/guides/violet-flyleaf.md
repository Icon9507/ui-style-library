---
version: alpha
name: Violet Flyleaf
description: "A bright, print-shop iOS style for photo books: pure white canvas, borderless warm-cream cards, deep plum ink, and one periwinkle-violet capsule per screen. Memories are listed as 'date-tile rows' — a small white day tile beside a white strip that ends in a photo, grouped under bold month labels. A heavy bookish serif sets titles and figures; a tight bold sans does everything else. Navigation floats in a smoked-glass capsule with a white selected pill, next to a violet-to-pink sparkle button."
colors:
  primary: "#1E0E3E"
  accent: "#7B6CF6"
  light:
    canvas: "#FFFFFF"
    cream: "#F6F4EE"
    cream-deep: "#ECE9E0"
    wash: "#F0EEFE"
    lilac: "#DCD7FB"
    hairline: "#E4E1EA"
    ink: "#1E0E3E"
    text: "#2C2440"
    secondary: "#6F6A7D"
    tertiary: "#A5A1B0"
    violet: "#7B6CF6"
    violet-deep: "#4B2FC4"
    pink: "#F08BC4"
    glass: "#6E6D72"
    star: "#F59A2F"
    scrim: "#231A2E"
  dark:
    canvas: "#14101D"
    cream: "#201A2C"
    cream-deep: "#2A2338"
    wash: "#241D3D"
    lilac: "#3A3170"
    hairline: "#352E45"
    ink: "#F5F2FB"
    text: "#E3DEEE"
    secondary: "#A49EB5"
    tertiary: "#6F6982"
    violet: "#8F82FF"
    violet-deep: "#B9AEFF"
    pink: "#F39BCD"
    glass: "#4A4852"
    star: "#F7A94A"
    scrim: "#0D0A14"
typography:
  display: { fontFamily: New York, fontSize: 40px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.8px }
  title: { fontFamily: New York, fontSize: 34px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.7px }
  figure: { fontFamily: New York, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  section: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  promo: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  quote: { fontFamily: New York, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.3 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 6px
  cover: 5px
  card: 24px
  stage: 28px
  bar: 6px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-margin: 16px
  card-padding: 20px
  row-gap: 6px
  tile-gap: 5px
  section-gap: 30px
  pill-height: 54px
  tab-height: 58px
---

# Design System: Violet Flyleaf (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is **Flyleaf**, an app that sorts a camera roll into stories and prints them as books.

## 1. Visual Theme & Atmosphere

Violet Flyleaf looks like the counter of a good print shop: lots of clean white, a few sheets of warm cream paper, and one confident purple stamp. The canvas is pure white (`#FFFFFF`). On it sit **borderless cream cards** (`#F6F4EE`, 24pt radius) — no hairline, no shadow; the temperature shift alone separates them. Ink is a deep plum (`#1E0E3E`), never neutral black, so even plain text carries the brand.

The signature move is the **date-tile memory row**. Every memory is a 5pt-gapped pair: a small white tile holding the day number (or a stacked range, `19 – 22`), and a white strip with a bold title that ends in a square photo. Multi-day memories let the photo flood the whole strip and fade to white on the left. Rows stack under a bold month label, so a camera roll reads like a tidy desk diary.

**Key Characteristics:**
- White canvas; cream `#F6F4EE` cards without border or shadow
- Deep plum `#1E0E3E` ink for all headings and labels
- Date-tile rows: white day tile + white title strip + trailing photo, 6pt corners, 5pt gap
- One periwinkle capsule `#7B6CF6` with white bold label as the primary action
- Heavy serif (New York bold) for titles, figures and quotes; tight bold SF Pro for everything else
- Smoked-glass tab capsule `#6E6D72` at 86% with a white selected pill; white glyphs elsewhere
- 58pt violet→pink gradient sparkle button docked right of the tab capsule

## 2. Color Palette & Roles

### Ink
- **Plum Ink** `#1E0E3E`: titles, section heads, row titles, day numbers, selected tab.
- **Text** `#2C2440`: quotes and long copy.
- **Secondary** `#6F6A7D`: meta lines, specs, legends.
- **Tertiary** `#A5A1B0`: axis letters, range dash.

### Surfaces
- **Canvas** `#FFFFFF`: the only page background.
- **Cream** `#F6F4EE`: promo card, chart card, chapter list, review cards.
- **Cream Deep** `#ECE9E0`: avatar button, pressed cream.
- **Wash** `#F0EEFE`: detail stage, stat tiles.

### Accent discipline
- **Violet** `#7B6CF6`: the primary capsule, peak bar, progress fill, page indicator. One solid violet action per screen.
- **Violet Deep** `#4B2FC4`: text links, tag labels, tile glyphs.
- **Lilac** `#DCD7FB`: default bars, tag backgrounds, tracks.
- **Pink** `#F08BC4`: only as the far stop of the sparkle gradient and the "this month" bar.
- **Star** `#F59A2F`: rating stars only.

Contrast: Plum on Canvas 17.6:1; Plum on Cream 16.0:1; Secondary on Cream 4.7:1; white on Violet 3.6:1 (bold 17pt labels only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 40pt | 700 | −0.8 | Cover headline on scrim |
| Title | New York | 34–36pt | 700 | −0.7 | Screen and book titles |
| Figure | New York | 52 / 28 / 24pt | 700 | −1.2 | Hero stat, tiles, price |
| Section | SF Pro | 22pt | 700 | −0.4 | Section heads with a leading line glyph |
| Promo | SF Pro | 20pt | 700 | −0.4 | Headline inside the cream promo card |
| Pill | SF Pro | 17pt | 700 | 0 | All capsule labels |
| Quote | New York | 15.5pt | 500 | 0 | Review copy |
| Row Title | SF Pro | 31% of row height | 700 | 0 | Memory and chapter names |
| Body / Meta | SF Pro | 14 / 12.5pt | 500–600 | 0 | Specs, counts, statuses |
| Tab | SF Pro | 10.5pt | 600 | 0 | Tab labels |

Principles: serif for what you would print on the cover, sans for what the app says. Sentence case throughout; uppercase only for the tiny printed imprint on a book page.

## 4. Component & Surface Craft

- **Date-tile row**: tile width 26–46pt, strip fills the rest, both 6pt continuous corners and equal height (30–52pt). Title left at 10pt inset; photo thumb inset 4pt with 4pt corners. Wide variant: photo fills the strip under a white→clear gradient that stays solid to 50% and clears by 94%, so title and note never sit on the artwork.
- **Month label**: SF 700, plum, aligned 10pt in; 5pt above its first row.
- **Cream card**: 24pt radius, 20pt padding, no stroke; when it holds rows, padding drops to 8pt so rows nearly touch the edge.
- **Violet capsule**: 54pt (42pt compact), white label, optional 16pt leading glyph. Cover screen adds white capsules of the same height with a coloured glyph.
- **Book cover**: square, 5pt corners, spine gradient over the left 9%, bottom scrim, serif title + small sans subtitle, shadow `plum 22% / r12 / y8`.
- **Tab capsule**: 58pt tall, 4pt inner padding, four items; selected = white capsule with plum glyph and label. Sparkle button 58pt, 10pt to the right.
- **Order bar** (detail): white 70pt capsule, 0.5pt hairline, shadow `plum 14% / r20 / y10`; serif price left, violet capsule right.

## 5. Layout, Spacing & Rhythm

- Text margin 20pt; cards sit at 16pt so they read wider than the copy.
- Screen title starts 10pt below the safe area; first card 20–22pt below it.
- Section gap 30pt; head-to-content 14–16pt; rows 6pt apart.
- Scroll content keeps 120pt bottom inset under the floating navigation.

## 6. Data, Media & Interactive States

- **Monthly bars**: 12 columns, 7pt gap, 6pt corners, lilac fill. The peak is violet with a plum value capsule floating above; the current partial month is pink at 75%. Axis is single letters, tertiary; peak letter turns plum bold.
- **Delta tag**: 26pt lilac capsule, violet-deep bold text with an up-right arrow. No red or green.
- **Progress**: 4pt lilac track, violet fill; a finished book's status line turns violet-deep.
- **Photos**: demo imagery is drawn in Canvas (gradient sky, sun disc, two ridges) in eight palettes; in production, use real photos cropped square.
- **Pressed**: capsules scale to 0.97; rows dim to 92% opacity. **Selected**: white pill on glass, never a tint.

## 7. Do's & Don'ts

**Do**
- Group memories by month and always show the day in its own white tile.
- Keep cream cards borderless and shadowless; let photos carry all the depth.
- Use plum for text everywhere black would normally go.
- Limit each screen to one solid violet capsule.

**Don't**
- Don't put grey or tinted page backgrounds behind cream cards — canvas stays white.
- Don't outline tiles, rows or cards; the 5–6pt gaps are the separators.
- Don't use the violet→pink gradient anywhere except the sparkle button.
- Don't set titles in sans or labels in serif.
