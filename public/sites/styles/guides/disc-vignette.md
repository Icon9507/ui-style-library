---
version: alpha
name: Disc Vignette
description: "A light routine-runner: a white page with barely-there warm-grey polka dots, borderless white cards on wide soft shadows, and every item drawn as a flat vignette on a ground stripe inside a muted colour disc. Colour lives on the discs only — type, buttons and chrome stay near-black, white and warm grey; data is counted out as dots in disc hues."
colors:
  primary: "#17161C"
  accent: "#4E8E8C"
  light:
    page: "#FFFFFF"
    dot: "#F6F5F2"
    surface: "#FFFFFF"
    well: "#F2F1ED"
    ink: "#17161C"
    text: "#55545A"
    label: "#77756F"
    neutral-dot: "#A39C92"
    action: "#17161C"
    on-action: "#FFFFFF"
    disc-teal: "#4E8E8C"
    disc-terracotta: "#C96A3B"
    disc-sky: "#9DC3E6"
    disc-orchid: "#9B6BC9"
    disc-forest: "#2F5D50"
    disc-blush: "#F3C9C0"
    disc-sage: "#B8D2C0"
    hero-navy: "#2E4967"
    hero-indigo: "#2A2D6E"
    hero-stripe: "#EF6A7B"
  dark:
    page: "#141416"
    dot: "#1B1B1E"
    surface: "#222226"
    well: "#2C2C31"
    ink: "#F4F3F0"
    text: "#B9B7B2"
    label: "#8F8D88"
    neutral-dot: "#8A847B"
    action: "#F4F3F0"
    on-action: "#17161C"
    disc-teal: "#4E8E8C"
    disc-terracotta: "#C96A3B"
    disc-sky: "#9DC3E6"
    disc-orchid: "#9B6BC9"
    disc-forest: "#3A6F60"
    disc-blush: "#F3C9C0"
    disc-sage: "#B8D2C0"
    hero-navy: "#2E4967"
    hero-indigo: "#2A2D6E"
    hero-stripe: "#EF6A7B"
typography:
  display-light: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 400, lineHeight: 36px, letterSpacing: -0.3px }
  display-black: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 900, lineHeight: 36px, letterSpacing: -0.3px }
  timer: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 58px, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 36px, letterSpacing: -0.3px }
  detail-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 900, lineHeight: 32px, letterSpacing: 0.4px }
  card-title: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 26px, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 22px, letterSpacing: 0px }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 25px, letterSpacing: 0px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 22px, letterSpacing: 0px }
  label: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 15px, letterSpacing: 1px }
  axis: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 15px, letterSpacing: 0.5px }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 600, lineHeight: 12px, letterSpacing: 0px }
rounded:
  tick: 9999px
  bar: 9999px
  inner-card: 20px
  card: 24px
  sheet: 38px
  key: 9999px
  capsule: 9999px
  disc: 9999px
spacing:
  margin: 18px
  card-padding: 18px
  card-gap: 14px
  section-gap: 28px
  disc-row: 46px
  key: 44px
  action-height: 58px
  tab-height: 60px
---

# Design System: Disc Vignette (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A picture book for short daily routines. The page is pure white (`#FFFFFF`) under a faint, staggered field of warm-grey polka dots (`#F6F5F2`, 46–66pt). Borderless white cards float on soft shadow.

The anchor is **the disc vignette**: a flat, outline-free 2–3-tone object standing on one ground stripe inside a muted colour circle. Discs are 46–56pt in grids and rows; once per flow a hero disc grows to 250pt+ (navy/indigo, coral `#EF6A7B` stripe). On a detail sheet it wears a 7pt white ring and straddles the sheet's top edge.

Discs hold all hue; chrome stays near-black, white, warm grey.

**Key Characteristics:**
- White page + staggered `#F6F5F2` polka dots, 46–66pt
- Borderless white cards, r24, shadow `black 10%/blur 18/y 10` + `black 5%/blur 2/y 1`
- Ground stripe two shades darker than its disc
- One hero disc per flow
- Uppercase headline pair: Regular 32 + Black 32, inline or stacked
- 12pt Semibold uppercase grey labels, +1pt tracking
- Near-black 58pt capsule = only primary action; white 44pt round keys
- Floating white tab capsule, selected item in a `#F2F1ED` well
- Dots as data: counts are stacks of 16pt dots in disc hues

## 2. Color Palette & Roles

Primary mode: **light**; dark is a mirror.

### Ink
- **Ink** `#17161C`: headlines, titles, figures, timer, tab glyphs. 17.6:1 on white.
- **Text** `#55545A`: paragraphs. 7.4:1.
- **Label** `#77756F`: caps labels, axis, idle tabs. 4.6:1 — metadata only.
- **Neutral dot** `#A39C92`: the one grey mark (wordmark bullet).

### Surfaces
- **Page** `#FFFFFF` with **dot** `#F6F5F2` pattern.
- **Surface** `#FFFFFF`: cards, sheets, round keys, tab capsule.
- **Well** `#F2F1ED`: tracks, empty ticks, selected tab.
- **Scrim**: page dims 7–12% black behind a sheet; no blur.
- **Action** `#17161C` capsule with white label. Dark inverts.

### Accent discipline
- Disc hues, one per item: teal `#4E8E8C`, terracotta `#C96A3B`, sky `#9DC3E6`, orchid `#9B6BC9`, forest `#2F5D50`, blush `#F3C9C0`, sage `#B8D2C0`. Hero: navy `#2E4967` or indigo `#2A2D6E`, coral stripe `#EF6A7B`.
- Charts, bars and dots borrow their item's hue; default `accent` is teal.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display Light | SF Pro | 32pt | 400 | −0.3 | Headline pair, first half |
| Display Black | SF Pro | 32pt | 900 | −0.3 | Headline pair, second half |
| Timer | SF Pro | 54pt | 700 | −0.5 | Countdown, tabular |
| Figure | SF Pro | 32pt | 700 | −0.3 | Stat tiles, tabular |
| Detail Title | SF Pro | 28pt | 900 | +0.4 | Name under hero disc |
| Card Title | SF Pro | 21pt | 700 | −0.2 | Grid card names |
| Row Title | SF Pro | 17pt | 500 | 0 | List rows, notes value |
| Body | SF Pro | 17pt | 400 | 0 | Instructions |
| Button | SF Pro | 17pt | 600 | 0 | Capsule labels |
| Label | SF Pro | 12pt | 600 | +1.0 | Uppercase grey labels |
| Axis | SF Pro | 12pt | 500 | +0.5 | Weekdays, counts |
| Tab | SF Pro | 10pt | 600 | 0 | Tab capsule labels |

Principles: one plain grotesk. Headlines are uppercase light + black pairs,. Labels always uppercase; buttons and titles title case. Meta joins with ` · `. **Chinese**: PingFang SC Regular against Heavy for the headline pair, Semibold for card titles, Regular 17/26 for body; labels stay 12pt Semibold, tracking +0.5.

## 4. Component & Surface Craft

- **Item card (grid)**: 2 across, ~166×118pt, r24 continuous, padding 18. Disc 46 top-left; 14; Card Title; 4; Label duration.
- **Disc**: item hue; vignette ~62% of diameter on a full-chord ground stripe at 68% height, 2 shades darker (hero: coral).
- **Section head**: Label, 28 above, 12 below.
- **Round key**: 44pt white circle, card shadow, 18pt ink glyph. In-card (timer ±): 36pt.
- **Primary action**: full width within margins, 58pt `#17161C` capsule, white Button label, optional 14pt glyph; 16pt above home indicator.
- **Stat tile**: 2 across, r24, padding 16; disc 36; 12; Figure; 4; Label.
- **List row (in card)**: 52pt; disc 36, 14 gap, Row Title left, 17 Bold count right; 6pt bar under title to right edge. No dividers.
- **Detail sheet**: top corners r38, starts ~240pt down; hero disc 210pt, 7pt white ring, centred on the sheet edge. Header: close, title, more.
- **Sheet inner cards**: r20, padding 16, shadow 70%.
- **Tab capsule**: floating, centred, ~220×60pt, r30, card shadow; 3 items, 22pt ink glyph + Tab label; selected sits in a 64×50 `#F2F1ED` capsule.
- **Wordmark (cover)**: 14pt `#A39C92` dot + 19pt Semibold word, centred.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; card padding 18pt; card gap 14pt; section gap 28pt.
- Headline 24pt below status bar, left aligned (cover: centred); trailing key aligns to line 1.
- Stats stack chart → tiles → list at 14pt gaps.
- Bottom inset ≥ 100pt; tab capsule floats 8pt above home indicator.
- Cover: headline ~22% height, hero ~55%.
- 4pt grid; generous white.

## 6. Data, Media & Interactive States

- **Dot column chart**: 7 columns of 16pt dots, 6pt gap, bottom-aligned, colour = item logged; count above, weekday letters below in Label.
- **Progress bar**: 6pt, track `#F2F1ED`, fill item hue.
- **Dot progress row** (timer): 8pt dots, 6pt gap; elapsed item hue, remaining well.
- **Timer**: centred, −/+ keys 16pt inside edges.
- **Figures**: units in the Label beneath.
- **Empty state**: 120pt sage vignette + one Body line + capsule.
- **Pressed**: scale 0.97, shadow to y4; capsule `#000000`. **Selected**: well fill, never a hue tint.
- **Transition**: grid disc morphs to hero, 0.42 s spring.

## 7. Do's & Don'ts

**Do**
- Give every item one disc hue; reuse it in its charts and dots.
- Pair Regular + Black lines in every headline.
- Let shadow alone lift cards.
- Count things as dots before numbers or lines.

**Don't**
- Never put photos or gradients inside a disc; never use outlined or shaded illustration.
- Never colour a card, button or headline — colour lives only on discs and data.
- Never show a disc without its ground stripe, or two hero discs on one screen.
- Never add borders or dividers to cards.
- Never let dense dots fight the content — pattern stays `#F6F5F2`, ≥46pt, sparse.
- Never use lowercase labels; caps labels only, tracked +1pt.
- Don't use grouped `List`/`Form` styles or large nav bars.
