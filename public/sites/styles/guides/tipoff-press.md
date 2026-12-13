---
version: alpha
name: Tipoff Press
description: "A sports-desk iOS style set like a tabloid front page: cool newsprint-grey canvas, flat white slabs with almost-square corners, and a compressed black grotesque that shouts every headline, clock and score in capitals. Colour is rationed to three signals — a red story ring and LIVE tag, a yellow tab underline, one royal-blue action — while giant ghost words sit behind the content like a watermark."
colors:
  primary: "#0B0B0C"
  accent: "#1668F2"
  light:
    canvas: "#F1F3F3"
    surface: "#FFFFFF"
    chrome: "#F7F8F8"
    ghost: "#E3E6E7"
    well: "#E4E7E8"
    hairline: "#DFE2E3"
    ink: "#0B0B0C"
    secondary: "#5C6266"
    tertiary: "#9BA1A5"
    live-red: "#D6142D"
    action-blue: "#1668F2"
    tab-yellow: "#F5C52E"
    ember: "#FF6A1A"
    charcoal: "#2A2D30"
  dark:
    canvas: "#0E0F10"
    surface: "#191B1C"
    chrome: "#141516"
    ghost: "#1D1F21"
    well: "#26292B"
    hairline: "#2C2F31"
    ink: "#F4F5F5"
    secondary: "#A3A8AC"
    tertiary: "#6B7074"
    live-red: "#EB2A43"
    action-blue: "#3D84FF"
    tab-yellow: "#F5C52E"
    ember: "#FF7A33"
    charcoal: "#3A3D40"
typography:
  ghost: { fontFamily: SF Pro Compressed, fontSize: 230px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  score: { fontFamily: SF Pro Compressed, fontSize: 76px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  headline: { fontFamily: SF Pro Compressed, fontSize: 36px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  clock: { fontFamily: SF Pro Compressed, fontSize: 40px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  card-title: { fontFamily: SF Pro Compressed, fontSize: 22px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 0px }
  tab: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  row: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
rounded:
  slab: 6px
  button: 4px
  tag: 4px
  story: 9999px
  float-pill: 9999px
spacing:
  slab-margin: 8px
  slab-gap: 8px
  slab-padding: 14px
  text-margin: 30px
  story-size: 76px
  story-gap: 8px
  row-height: 50px
  button-height: 50px
  tabbar-height: 62px
---

# Design System: Tipoff Press (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the canonical rendering.

## 1. Visual Theme & Atmosphere

Tipoff Press looks like the back page of a morning paper that learned to update itself. The canvas is a cool newsprint grey (`#F1F3F3`); on it lie flat white **slabs** that run almost edge to edge with only 8pt of grey showing around them. There are no shadows in the feed and corners are barely eased (6pt) — the slabs read as cut paper, not floating cards.

The signature move is the **poster voice**: SF Pro at compressed width and black weight, always in capitals. It sets headlines, tip-off times, scores, ranks and card titles, so a clock (`7:30 PM`) carries the same weight as a headline. Everything that merely explains — team names, records, broadcaster notes — drops to plain regular-weight SF Pro in ink or mid-grey. The contrast between a towering condensed numeral and a quiet 12pt caption is the whole hierarchy.

Colour is signal only: **red** means live or new (story rings, LIVE tag, the play-in line), **yellow** means "you are here" (the 3pt tab underline, the current quarter cell, the pass coin), **blue** means "do this" (one button or floating pill per screen). Team crests are the only other saturated things on the page.

**Key Characteristics:**
- Cool grey canvas `#F1F3F3`; flat white slabs, 6pt radius, 8pt margins and 8pt gaps, no shadow
- Compressed black all-caps grotesque for headlines, clocks, scores, ranks and card titles
- Ghost watermark word at 200–300pt in `#E3E6E7`, bleeding off the edge behind the header
- Story rail: 76pt circles with a 2.5pt red ring, 3pt white gap, two-line bold caption beneath
- Matchup slab: crest · huge centred clock or score · crest, hairline, yellow-coin broadcaster footer

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0B0B0C`: all poster type, primary row text, icons, selected tab-bar item, leading data bars.
- **Secondary** `#5C6266`: records, dates, column heads, the trailing team's score.
- **Tertiary** `#9BA1A5`: unselected tab-bar items, separators like `·` and `–`, ranks below first.
- **Canvas** `#F1F3F3` / **Surface** `#FFFFFF` / **Chrome** `#F7F8F8` (tab bar).
- **Ghost** `#E3E6E7`: watermark words only. **Well** `#E4E7E8`: bar tracks, loss ticks.
- **Hairline** `#DFE2E3` at 0.5pt: slab footers, table rows, tab-rail baseline.

### Signals
- **Live Red** `#D6142D`: story rings, LIVE tags, the latest point on a chart, the dashed play-in line. Never a button.
- **Tab Yellow** `#F5C52E`: selected-tab underline, pass coin, current-period highlight at 28% opacity. Never text.
- **Action Blue** `#1668F2`: the single primary button / floating pill, inline links, win-streak labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Ghost | SF Pro Compressed | 200–300pt | 900 | Watermark word, one per screen |
| Score | SF Pro Compressed | 76–92pt | 900 | Live score, lead stat |
| Headline | SF Pro Compressed | 36–38pt | 900 | Story and onboarding headlines, 2 lines |
| Clock | SF Pro Compressed | 40pt | 900 | Tip-off time or score inside a matchup slab |
| Card title | SF Pro Compressed | 22–26pt | 900 | Screen titles, slab titles, ranks, stat numerals |
| Tab | SF Pro | 17pt | 600 / 400 | Text tabs under the masthead |
| Body | SF Pro | 15pt | 400 | Story decks, onboarding copy, in Ink |

Principles: compressed type is always uppercase and always black weight; regular-width type is always sentence case and never heavier than semibold except in 11pt labels. All numerals use `.monospacedDigit()`. No letter-spacing on poster type — the compression is the style.

## 4. Component & Surface Craft

- **Story circle**: 76pt, red 2.5pt ring, 5.5pt inset fill (ink or team colour) with a white glyph; an optional LIVE tag overlaps the bottom edge; 11.5pt semibold two-line caption.
- **Matchup slab**: 92pt side columns (44pt crest, name, record), centre stack of date or LIVE tag over the 40pt clock; 0.5pt hairline; 42pt footer with the yellow coin + bold label centred and an ink ellipsis right.
- **Hero slab**: full-bleed (no margin, no radius) 232pt spotlight art, LIVE tag bottom-left, 38pt ink mute circle bottom-right; then headline, deck and a share glyph on white with 16pt padding.
- **Primary button**: full width, 50pt tall, 4pt radius, Action Blue, white 17pt semibold label.
- **Floating pill**: 44pt capsule, Action Blue, bold 15pt caps label, blue-tinted shadow `35% / r14 / y6` — the only shadow in the system besides the cover card.

## 5. Layout, Spacing & Rhythm

- Slabs: 8pt from the screen edge, 8pt apart, 14pt internal padding. Hero slabs go full bleed.
- The ghost word sits behind the header zone, offset so 20–40% of it runs off the trailing edge.

## 6. Data, Media & Interactive States

- **Standings table**: rank in poster 22 (first place ink, others tertiary), crest, name with a tiny streak label (blue for wins, grey for losses), W / L / PCT / GB in monospaced digits, PCT semibold.
- **Last-10 strip**: ten 5pt bars — wins 18pt ink, losses 9pt well — bottom aligned; reads as a form line without colour.
- **Lead tracker**: stepped area around an ink zero line; above fills with the away colour, below with the home colour; dashed hairline quarter guides; the live point is a red dot with a white halo; the chart stops where the game clock is.
- **Live state**: red tag replaces the date; the trailing team's score drops to secondary grey.

## 7. Do's & Don'ts

**Do**
- Set every headline, clock and score in compressed black capitals; let numbers be the largest thing on screen.
- Keep slabs flat, white and nearly square; let the 8pt grey gutters do the separating.
- Use one ghost word per screen and let it bleed off an edge.
- Reserve red for live/new, yellow for "current", blue for the one action.

**Don't**
- Don't round slabs beyond 6pt or add drop shadows to feed content.
- Don't use the compressed face in lowercase or below 20pt.
- Don't show more than one blue action, or use red as a button fill.
- Don't use real league names, club marks or player likenesses — crests are abstract shapes with an initial.
