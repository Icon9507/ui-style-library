---
version: alpha
name: Mint Tumble
description: "A joyful, tactile iOS productivity style: a warm paper-white canvas, fat white todo pills with chunky rounded checkboxes that are literally tossed across the screen at wild angles, two-tone headlines that start in black and finish in grey, one tilted mint-green bubble where a friend speaks, and a single near-black slab button. Calm palette, playful physics."
colors:
  primary: "#141414"
  accent: "#1E9E57"
  light:
    canvas: "#F7F7F5"
    surface: "#FFFFFF"
    well: "#EFEFEC"
    hairline: "#E6E6E2"
    ink: "#141414"
    secondary: "#7B7B77"
    tertiary: "#B1B1AC"
    checkbox: "#6F6F6B"
    mint: "#D5F5DE"
    mint-ink: "#1E9E57"
    mint-soft: "#7CCB9B"
    avatar-salmon: "#F7A9A0"
    avatar-butter: "#F8DE8C"
    avatar-sky: "#B5D4F6"
    avatar-lilac: "#D4C5F5"
  dark:
    canvas: "#121212"
    surface: "#1E1E1D"
    well: "#262625"
    hairline: "#30302E"
    ink: "#F5F5F2"
    secondary: "#9A9A95"
    tertiary: "#62625E"
    checkbox: "#8C8C87"
    mint: "#173A26"
    mint-ink: "#6FE0A0"
    mint-soft: "#3F9B68"
    avatar-salmon: "#B86A62"
    avatar-butter: "#B39A45"
    avatar-sky: "#5E86B5"
    avatar-lilac: "#8572B8"
typography:
  headline: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.5px }
  cover-headline: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 600, lineHeight: 1.16, letterSpacing: -0.3px }
  wordmark: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.6px }
  pill-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.2 }
  pill-time: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  bubble: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.25 }
  section: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  legal: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  checkbox: 7px
  button: 14px
  pill: 22px
  card: 26px
  day-cell: 13px
  bubble: 9999px
  dock: 9999px
spacing:
  margin: 20px
  cover-margin: 30px
  pill-padding-h: 17px
  pill-padding-v: 13px
  pill-gap: 9px
  card-padding: 18px
  section-gap: 24px
  button-height: 54px
  dock-height: 60px
---

# Design System: Mint Tumble (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The fictional product is called **Tumble**.

## 1. Visual Theme & Atmosphere

Mint Tumble looks like someone emptied a jar of todos onto a clean desk. The canvas is a warm paper white (`#F7F7F5`) and almost everything on it is the same object: a **fat white pill** holding a chunky rounded checkbox, a medium-weight title and a small grey time. On the cover those pills are thrown at every angle — upside down, vertical, overlapping, cropped by the screen edge — so the first impression is motion and abundance without a single illustration. Inside the app the same pills line up neatly; order is what the product gives you.

The second signature is the **mint bubble**: a full capsule in pale mint (`#D5F5DE`) with green text (`#1E9E57`) and a round emoji avatar on a salmon disc. It is always tilted a few degrees and always spoken by a person, never by the system. A hand-drawn green swoop arrow may point at it once.

Copy is set in **two-tone headlines**: the first short sentence in near-black, the rest of the paragraph in mid grey at the same size and weight. One near-black slab button anchors the bottom of the screen. No gradients, no borders on pills, no colour besides mint and the pastel avatar discs.

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#141414`: first sentence of headlines, pill titles, primary button, filled chart bars, today cell.
- **Secondary** `#7B7B77`: second sentence of headlines, wordmark, times, section labels.
- **Tertiary** `#B1B1AC`: completed titles, counters, legal copy, unselected dock glyphs.

### Surfaces
- **Canvas** `#F7F7F5` — the only page background.
- **Surface** `#FFFFFF` — pills, cards, chips, dock, circle buttons.
- **Well** `#EFEFEC` — chart tracks, selected dock item, the "pile" card, small add buttons.

### Accent discipline
- **Mint** `#D5F5DE` / **Mint ink** `#1E9E57` / **Mint soft** `#7CCB9B`: the friend bubble, the swoop arrow, done checkboxes, today's chart bar, positive delta chip, availability hints. Never a full-width button.
- **Avatar pastels**: salmon `#F7A9A0`, butter `#F8DE8C`, sky `#B5D4F6`, lilac `#D4C5F5` — discs behind emoji faces and 13–16pt list swatches only.
- No red. Overdue items are simply "still tumbling" and live in the Well-coloured pile card.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Headline | SF Pro | 29pt | 600 | −0.5 | Two-tone screen titles, 2–3 lines |
| Cover headline | SF Pro | 27pt | 600 | −0.3 | "Meet Tumble." + grey promise |
| Figure | SF Pro | 28pt | 600 | −0.6 | Stat tiles, pile count; unit 14pt Secondary |
| Pill title | SF Pro | 17pt | 500 | 0 | Todo titles, single line |
| Pill time | SF Pro | 13pt | 500 | 0 | Times, monospaced digits |
| Button | SF Pro | 17pt | 600 | 0 | Slab buttons with leading glyph |
| Bubble | SF Pro | 15pt | 500 / 600 | 0 | Lead line / key line |

Principles: one family, two weights (500 and 600) — nothing is light and nothing is heavy. Hierarchy comes from the black-to-grey switch, not from size jumps. Sentence case and full stops in headlines ("Today." "This week."). Digits are monospaced wherever they align in columns.

## 4. Component & Surface Craft

- **Todo pill**: white, 22pt continuous radius, padding 17h/13v, shadow `black 5% / r9 / y3`. Checkbox 23pt (radius ≈ 30% of size, 2pt stroke) · 13pt gap · title over time. Optional trailing stack of 30pt avatars overlapping by 9pt. In the tumbled pile the pill hugs its content (`fixedSize`) and the shadow rises to 7%.
- **Checkbox**: empty = 2pt `#6F6F6B` stroke; done = Mint-ink fill + bold white tick. Sizes 20 / 23 / 30pt (steps / rows / detail hero).
- **Mint bubble**: full capsule, padding 12 leading / 26 trailing / 11 vertical, avatar 30–42pt on salmon with a 2pt white ring, coloured shadow `mint-ink 16% / r14 / y6`. Always rotated 4–8° (either direction) and allowed to overlap the element it talks about — its pill edge, never its title or time.
- **Slab button**: 54pt tall, 14pt radius. Primary = Ink fill, white label + glyph. Secondary = white, 1pt hairline, Ink label; fixed 142pt wide when paired.
- **Dock**: white capsule with four 58×46 slots (selected slot = Well capsule, Ink glyph), shadow `black 10% / r18 / y8`; a detached 60pt Ink circle with white `plus` sits 12pt to its right.
- **Cards**: white, 26pt radius, 18pt padding, no shadow (they sit flat; only pills float).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; the cover text block uses 30pt so the headline feels inset under the pile.
- Cover: pile occupies the top ~60% and ignores the safe area, but no pill text sits beside the status-bar clock or battery; bubble centre at ~64% height, right of centre; text block bottom-aligned: wordmark → headline → 22pt → button → 10pt → legal.
- Week strip: 40pt day cells; the 4pt load dots (1–3) are centred under each cell.
- Lists: 9pt between pills, 24–26pt above a section label, 10pt below it.
- Bottom content inset ≥ 110pt to clear the dock or the action bar; the detail action bar fades into Canvas with a vertical gradient.

## 6. Data, Media & Interactive States

- **Day bars**: 32pt-wide rounded columns (12pt radius). Track in Well shows the day's planned count (scale 0–8 over 132pt); the fill rising from the bottom shows done items — Ink for past days, Mint ink for today. Count above in 13pt semibold, weekday letter below.
- **Pile card**: Well background, clipped 26pt radius; left = label, count, age line; right = three miniature pills (14pt titles) rotated −66°, +17°, −9° and cropped by the card edge — the cover motif reused as data.

## 7. Do's & Don'ts

**Do**
- Let pills overlap, flip upside down and run off the edges on the cover — the mess is the brand.
- Keep the in-app lists perfectly straight, with exactly one tilted "dropped in" moment.
- Write headlines as two sentences: black fact, grey colour commentary.
- Reserve mint for people and for done.

**Don't**
- Don't outline pills or add hairlines around cards; depth is shadow-only.
- Don't introduce a second accent colour, gradient fills or tinted buttons.
- Don't show overdue items in red — they go in the pile.
- Don't use system `List`, grouped `Form` or large navigation bars.
