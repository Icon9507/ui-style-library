---
version: alpha
name: Aubergine Pebble
description: "A playful, flat-illustrated iOS style for daily micro-learning: a pale lavender canvas, deep aubergine ink and one aubergine capsule button with tracked uppercase labels, rounded bold type throughout, white pill chips with line icons, lilac-outlined white cards, and a butter-yellow pebble mascot drawn with an offset ink outline. Mint, sun and blush circles float behind the content like paper cut-outs."
colors:
  primary: "#40235F"
  accent: "#FFD93B"
  light:
    canvas: "#F6F2FC"
    cream: "#FDFBEA"
    surface: "#FFFFFF"
    ink: "#2A1548"
    plum: "#40235F"
    secondary: "#6F5F8A"
    tertiary: "#A79BBD"
    lilac: "#DCCFF2"
    lilac-soft: "#EBE3F8"
    sun: "#FFD93B"
    sun-soft: "#FFEFA6"
    mint: "#A6E3D6"
    teal: "#2FA79B"
    coral: "#E2553C"
    blush: "#FBCDC6"
    leaf: "#C4EFB4"
  dark:
    canvas: "#1A1028"
    cream: "#2A2418"
    surface: "#251838"
    ink: "#F4EEFC"
    plum: "#CDB6F0"
    secondary: "#B3A5CC"
    tertiary: "#7C6E96"
    lilac: "#44305F"
    lilac-soft: "#33234A"
    sun: "#FFD93B"
    sun-soft: "#5C4E14"
    mint: "#2F6E64"
    teal: "#5FD0C2"
    coral: "#F07A63"
    blush: "#6B3A36"
    leaf: "#3C6A30"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 52px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.4, letterSpacing: 0px }
  button: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.8px }
rounded:
  tile: 20px
  quiz-tile: 22px
  card: 26px
  hero: 30px
  chip: 9999px
  button: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 24px
  chip-height: 40px
  chip-gap: 10px
  button-height: 58px
  tab-height: 64px
  outline-offset: 5px
---

# Design System: Aubergine Pebble (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is **Pondo**, a fictional app that serves one nine-minute audio "bite" a day plus a short quiz.

## 1. Visual Theme & Atmosphere

Aubergine Pebble looks like a children's picture book that grew up: friendly, flat, and confident. The canvas is a pale lavender (`#F6F2FC`) that never goes white; everything dark on it is a single deep aubergine (`#2A1548` for ink, `#40235F` for solid fills). There are no gradients, no glass and almost no shadows — depth comes from **paper cut-out layering**: pastel circles in mint, sun and blush sit behind content, and line drawings in lilac (`#DCCFF2`) wander across the background like pencil roads.

The signature move is the **offset outline**. Illustrations are a flat colour fill plus a 3.5–4pt aubergine stroke that is deliberately misregistered by about 5pt up and to the left, like a two-colour risograph print. The mascot — a butter-yellow pebble with a two-leaf mint sprout, dot eyes and blush cheeks — is drawn this way, and so are the cathedral arches in the hero art.

**Key Characteristics:**
- Lavender canvas `#F6F2FC`; white cards with a 1.5pt lilac `#DCCFF2` outline and no shadow
- One aubergine `#40235F` capsule button per screen, 58pt tall, white heavy uppercase label tracked +1.8
- White pill chips, 40pt tall, line SF Symbol + rounded semibold label, arranged in two bleeding rows
- Butter-yellow `#FFD93B` pebble mascot with an offset ink outline and mint sprout
- Quiz tiles with a thick teal or coral border and a round badge hanging off the top-right corner
- Floating white tab capsule; the selected tab expands into an aubergine pill with its label

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#2A1548`: all headlines, body titles, icon strokes, illustration outlines.
- **Plum** `#40235F`: solid button fill, the hero card's text panel, selected chip, selected tab, bars that met the daily goal.
- **Secondary** `#6F5F8A`: descriptions, metadata, units.

### Surfaces
- **Canvas** `#F6F2FC` — every screen background.
- **Surface** `#FFFFFF` — cards, chips, circular icon buttons, tab capsule.
- **Cream** `#FDFBEA` with a sun-soft outline — the one "treat" card per screen (quiz invitation).
- **Lilac** `#DCCFF2` — outlines and background line art. **Lilac soft** `#EBE3F8` — tracks, wells, illustration backdrops, separators.

### Accents
- **Sun** `#FFD93B`: mascot, play button on the hero, "today" bar, the currently playing chapter dot. One sun element should dominate each screen.
- **Teal** `#2FA79B`: highlighted headline word, topic eyebrows, progress fill, correct answers, text links.
- **Mint** `#A6E3D6`: decorative circles, sprout leaves, completed-chapter dots.
- **Coral** `#E2553C`: wrong answer border and the streak flame only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 32pt | 700 | 0 | Cover headline, centred, 2 lines |
| Title | SF Pro Rounded | 30pt | 700 | 0 | Screen greeting / page title |
| Figure | SF Pro Rounded | 52pt | 800 | 0 | Weekly minutes; small cards use 34pt |
| Card Title | SF Pro Rounded | 23–28pt | 700 | 0 | Hero bite title, detail title |
| Section | SF Pro Rounded | 21pt | 700 | 0 | "Up next for you", "In this bite" |
| Body | SF Pro Rounded | 15.5pt | 500 | 0 | Descriptions in secondary, line spacing +3 |
| Button | SF Pro Rounded | 15pt | 800 | +1.8 | Uppercase capsule labels and text links |
| Eyebrow | SF Pro Rounded | 11pt | 800 | +1.2 | Uppercase topic tags |

Principles: one family, two voices — sentence-case bold for content, tracked uppercase heavy for anything tappable or categorical. Never use weights below medium; thin type breaks the friendly tone.

## 4. Component & Surface Craft

- **Primary capsule**: full width minus 24pt margins, 58pt tall, plum fill, white label. No shadow, no icon unless it is a play glyph. A secondary action below it is a bare uppercase text link in plum.
- **Topic chip**: white capsule, 16pt horizontal padding, 14pt line symbol + label with 8pt gap. Selected chip inverts to plum with white content. On the cover, two rows of five chips overflow both screen edges and the second row is shifted 34pt.
- **Card**: white, 26pt continuous radius, 1.5pt lilac outline, 12–20pt padding. No drop shadow.
- **Hero bite card**: 30pt radius, split in two — a 168pt illustration on lilac-soft above, a plum panel below holding a sun eyebrow pill, white title and a 56pt sun play button.
- **Mascot**: drawn in Canvas on a 200-unit grid; yellow ellipse body, ink ellipse outline offset −6/−6, white shoes, round hands, mint sprout, a lilac ground ellipse beneath.
- **Quiz tile**: white, 22pt radius, pastel image well on top and bold label below. Correct = 3.5pt teal border + teal check badge; wrong = 3.5pt coral border + coral cross badge. Badges are 28pt circles with a canvas-coloured ring, offset 8pt out of the corner.
- **Tab capsule**: floating, 28pt side margins, 8pt inner padding; selected item stretches to fill and shows icon + label on plum, the others are 58pt icon-only in tertiary. This is the only shadowed element (`plum 12% / r22 / y10`).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt for the cover's capsule); card gap 12–14pt; section gap 24–26pt.
- Cover is a centred vertical stack: wordmark, headline, mascot (236pt), chip rows, promise line, capsule, text link. Spacers flex above and below the mascot only.
- Bottom content inset 120pt so the tab capsule never covers a card.

## 6. Data, Media & Interactive States

- **Week bars**: 22pt wide, fully rounded (11pt radius). Goal met = plum, below goal = lilac, today = sun. Value sits above each bar in 12pt heavy; a dashed tertiary line marks the 10-minute goal on the same scale as the bars (it touches the top of a 10-minute bar), value labels knock the line out where they cross it, and the "10 min goal" key (short dash sample + 11pt bold tertiary label) sits top-right in the card header, never inside the plot.
- **Waveform**: 36 capsule bars with 3pt gaps; played portion plum, remainder lilac. Elapsed time in ink, total in tertiary.
- **Chapter states**: done = mint dot with check, playing = sun dot with waveform glyph and teal "Playing now", upcoming = lilac-soft dot with its number.

## 7. Do's & Don'ts

**Do**
- Keep the offset outline on every illustration; it is what makes the style recognisable.
- Tint exactly one word per headline in teal.
- Use sun for the single most inviting thing on screen: mascot, play button or today's bar.

**Don't**
- Don't add gradients, blur, glass or card shadows — surfaces are flat paper.
- Don't use pure black or neutral grey; every dark tone is aubergine-tinted.
- Don't put coral on anything except wrong answers and the streak flame.
- Don't set more than one plum capsule button on a screen.
