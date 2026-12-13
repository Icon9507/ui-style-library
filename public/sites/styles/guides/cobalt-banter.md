---
version: alpha
name: Cobalt Banter
description: "A bright, encouraging iOS style for spoken-language practice: pure white canvas, a pale sky panel that drops from the top and ends in one oversized bottom-left curve, rounded geometric type with single cobalt-highlighted phrases, chunky cobalt buttons that sit on a darker 5pt ledge, candy-bordered scene cards fanned like a hand of postcards, and one magenta-to-cobalt gradient curve that carries all the pride."
colors:
  primary: "#3D7BF7"
  accent: "#F21FD8"
  light:
    canvas: "#FFFFFF"
    sky: "#E7EEFF"
    sky-deep: "#D3E0FF"
    sky-line: "#C4D3F7"
    surface: "#FFFFFF"
    hairline: "#E3E9F5"
    cobalt: "#3D7BF7"
    ledge: "#2A5BD0"
    ink: "#121A2E"
    secondary: "#7C879E"
    tertiary: "#A9B3C7"
    magenta: "#F21FD8"
    violet: "#8B5CF6"
    slate: "#8E9BC4"
    mint: "#19C28A"
    sun: "#FFC53D"
    coral: "#FF7A59"
    lime: "#9BE564"
  dark:
    canvas: "#0C1222"
    sky: "#16203A"
    sky-deep: "#22305A"
    sky-line: "#2E3E6E"
    surface: "#131B30"
    hairline: "#222C47"
    cobalt: "#5A90FF"
    ledge: "#2F5FD6"
    ink: "#F2F5FF"
    secondary: "#9AA5C0"
    tertiary: "#66718C"
    magenta: "#FF4DE3"
    violet: "#A583FF"
    slate: "#7785B3"
    mint: "#3BD9A2"
    sun: "#FFD15C"
    coral: "#FF8F72"
    lime: "#AEEB7E"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  headline: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 700, lineHeight: 1.2 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.0 }
  title: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.0 }
  lede: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 500, lineHeight: 1.35 }
  bubble: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 500, lineHeight: 1.35 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 700, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  panel-corner: 52px
  hero-card: 26px
  card: 22px
  bubble: 20px
  bubble-tail: 6px
  button: 18px
  callout: 12px
  tab-bar: 24px
  pill: 9999px
spacing:
  margin: 20px
  text-margin: 24px
  card-padding: 18px
  card-gap: 12px
  section-gap: 28px
  button-height: 58px
  ledge-depth: 5px
  scene-border: 5px
  tab-height: 64px
---

# Design System: Cobalt Banter (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark tokens are a derived night variant.

## 1. Visual Theme & Atmosphere

Cobalt Banter looks like a friendly classroom poster that learned restraint. The canvas is pure white. From the top of the screen hangs **the sky panel**: a flat pale periwinkle (`#E7EEFF`) field that bleeds under the status bar and ends in a single oversized 52pt curve at its **bottom-left corner only** — the other three corners stay square. Illustration, charts and scenario context live inside the sky; words and actions live on the white below it.

Everything is set in rounded geometric type (SF Pro Rounded, bold for anything that matters). Headlines are near-black navy ink, with exactly one phrase per headline recoloured cobalt — the phrase that carries the promise ("Real-Life", "38%", "3 to go"). Supporting copy is a cool blue-grey, and it too may end in a cobalt clause.

Actions are **ledge buttons**: a cobalt (`#3D7BF7`) rounded slab resting on a darker cobalt (`#2A5BD0`) copy of itself offset 5pt down, giving a toy-like, pressable thickness without any blur shadow. The same ledge idea repeats on the learner's chat bubble, the mic button and today's bar.

Colour beyond blue is rationed. **Magenta** (`#F21FD8`) appears as the top of one gradient progress curve and its callout tag; candy borders (blue, pink, amber, lime, butter) frame the scene cards. Nothing else is saturated.

**Key Characteristics:**
- White canvas + sky panel `#E7EEFF` with one 52pt bottom-left curve
- SF Pro Rounded everywhere; bold ink headlines with one cobalt-tinted phrase
- Ledge buttons: cobalt face, `#2A5BD0` base offset 5pt, 18pt radius, 58pt tall
- Scene cards: gradient illustration tiles with a 4–5pt candy-coloured border, fanned and overlapping
- Tilted cobalt caption tag (−3°) overlapping a card edge; dashed-outline white speech bubble (−5°)
- Progress curve: 10pt round-capped stroke, cobalt → violet → magenta, with haloed end node and pointer callout tag
- Dashed sky-line gridlines, never solid; hairline-bordered white tiles
- Floating white tab bar, 24pt radius, selected tab in a sky well

## 2. Color Palette & Roles

### Blue family (structure)
- **Cobalt** `#3D7BF7`: primary buttons, highlighted phrases, learner bubble, selected tab, progress fills, links.
- **Ledge** `#2A5BD0`: only ever the 4–5pt base under a cobalt shape.
- **Sky** `#E7EEFF`: the panel, partner bubbles, goal card, wells, progress tracks, hint chips.
- **Sky Deep** `#D3E0FF` / **Sky Line** `#C4D3F7`: inactive bars and page dots / dashed gridlines and axis.

### Ink
- **Ink** `#121A2E`: headlines, row titles, figures.
- **Secondary** `#7C879E`: ledes, meta, units.
- **Tertiary** `#A9B3C7`: dates, axis labels, unselected tabs, helper lines.
- **Hairline** `#E3E9F5`: 1pt borders on white tiles and the dock divider.

### Accent discipline
- **Magenta** `#F21FD8` + **Violet** `#8B5CF6`: the learner's growth curve, its tag, the goal dash line, the top skill bar, the coach-tip label. One magenta cluster per screen.
- **Slate** `#8E9BC4`: the comparison curve and its tag — deliberately dull.
- **Mint** `#19C28A`: positive deltas, completed goals, high scores. **Sun** `#FFC53D`: "in progress" and mid-score chips, words to retry. **Coral** `#FF7A59`: streak flame only.
- **Candy borders**: blue `#4E97FF`, pink `#E86BF0`, amber `#FFB45E`, lime `#9BE564`, butter `#FFE889` — scene card frames only.

Contrast: Ink on white 17.2:1; Secondary on white 3.7:1 (large/bold text only); white on Cobalt 3.9:1 (bold ≥16pt only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 30pt | 700 | Screen titles, cover headline |
| Headline | SF Pro Rounded | 26pt | 700 | Insight sentence under a chart |
| Figure | SF Pro Rounded | 24pt | 700 | Stat values, ring percent, "10 Mins/day" |
| Title | SF Pro Rounded | 22pt | 700 | Scenario title, chart annotation |
| Section | SF Pro Rounded | 20pt | 700 | Section heads |
| Button | SF Pro Rounded | 19pt | 700 | Ledge button label (16pt in compact) |
| Lede | SF Pro Rounded | 18pt | 500 | Sub-headline copy |
| Bubble | SF Pro Rounded | 16pt | 500 / 600 | Partner / learner chat text |
| Row Title | SF Pro Rounded | 16pt | 700 | List and card titles |
| Meta | SF Pro Rounded | 13–14pt | 600 | Level, duration, dates |
| Tag | SF Pro Rounded | 11–12pt | 700 | Chips, score badges |

Principles: sentence case, no all-caps, no tracking adjustments. Tint by phrase, not by word soup: at most one cobalt run per text block. Mixed colour is done with attributed strings so lines wrap naturally.

## 4. Component & Surface Craft

- **Sky panel**: `UnevenRoundedRectangle(bottomLeading: 52)`, flat `#E7EEFF`, extends under the status bar. On small cards (goal card, week card) the same asymmetry is echoed: 24–26pt corners with a 40–44pt bottom-left.
- **Ledge button**: 58pt tall, 18pt continuous radius, cobalt face, ledge base at y+5; reserve 5pt below. Compact variant 44pt / 14pt radius. No blur shadows.
- **Scene card**: gradient tile (two-stop vertical) with a soft white sun circle top-right, a white ground ellipse and one white SF Symbol at 36% of the short side; 4–5pt candy border; 20–26pt radius. In the fan, five cards overlap symmetrically (150×210, 190×276, 252×356 centre) and only the centre card casts a cobalt-tinted shadow.
- **Caption tag**: cobalt, 14pt radius, white bold 18pt, rotated −3°, overlapping the hero card's bottom-right edge. Tag and dashed bubble may overhang the fan's bounds; never clip them.
- **Dashed bubble**: white, 13pt radius, 1.5pt cobalt dashed outline (4/4), ink bold 15pt, rotated −5°.
- **Callout tag**: solid rounded label (12pt radius) with a 16×9pt pointer beneath; magenta for the learner, slate for the average. Leave ≥56pt of clear space above the chart so the learner tag never touches the range selector.
- **Chat bubbles**: partner = sky, 20pt radius with a 6pt bottom-left tail corner, avatar disc beside; learner = cobalt on a 4pt ledge, 6pt bottom-right tail corner, score badge pinned top-right with a 2pt white ring. Goal chips in the scene header use 2–3 word labels that fit on one row without truncation.
- **Coach card**: white, 20pt radius, 1.5pt cobalt dashed border, magenta label, corrected phrase with cobalt-tinted fixes.
- **Tiles & rows**: white, 22pt radius, 1pt hairline, no shadow.
- **Tab bar**: floating, 20pt side margins, white, 24pt radius, hairline + shadow `cobalt 14% / r22 / y10`; selected item in an 18pt-radius sky well with cobalt glyph and label.

## 5. Layout, Spacing & Rhythm

- Cards align to a 20pt margin; free text aligns to 24pt.
- Cover: sky panel takes the flexible upper area; headline 28pt below the curve, page dots 20pt below copy, ledge button 22pt below the dots.
- Section gap 26–28pt; card gap 12–14pt; card padding 14–22pt.
- Scrolling screens keep 120pt bottom inset for the floating tab bar.
- The detail screen pins a compact sky header on top and a white speak dock on the bottom; only the conversation scrolls.

## 6. Data, Media & Interactive States

- **Growth curve**: smooth cubic segments, 10pt round stroke, linear gradient cobalt → violet → magenta from bottom-left to top-right. Start node 16pt cobalt with white ring; end node 18pt white with 5pt magenta ring and a 38pt 25% halo.
- **Comparison curve**: 7pt slate stroke, 14pt hollow node with 30pt halo.
- **Gridlines**: four dashed sky-line rules (1pt, 4/5) plus a solid 1.5pt baseline; x labels tertiary, the current one secondary.
- **Bars**: 26pt wide, 9pt radius, sky-deep on a sky-line 3pt ledge; today is cobalt on the cobalt ledge; a dashed magenta goal line crosses at the daily target.
- **Ring**: 12pt stroke, white track on sky, gradient arc, round cap, figure centred.
- **Skill bars**: 8pt capsules on a sky track, each skill owning one hue (magenta, violet, cobalt, slate).
- **Scores**: mint ≥ 90, sun 70–89; words to retry are tinted sun inside the learner bubble.
- **Pressed**: face translates down 3pt onto its ledge; no opacity change. **Disabled**: face sky-deep, ledge sky-line, label white.

## 7. Do's & Don'ts

**Do**
- Round only the bottom-left of the sky panel, and make that corner big.
- Give every primary action a ledge; let the thickness replace shadows.
- Tint one phrase per headline cobalt and leave the rest ink.
- Keep magenta for the learner's own achievement curve and tag.
- Frame every scene illustration with a thick candy border.

**Don't**
- Don't tint the canvas or add gradients to the sky panel.
- Don't use blurred drop shadows on buttons, bubbles or tiles.
- Don't use solid gridlines, thin strokes or sharp-cornered charts.
- Don't mix default SF Pro or serif faces with the rounded family.
- Don't use red for mistakes — retry words are sun yellow, tips are dashed cobalt.
- Don't use network photos; scenes are drawn locally with gradients and SF Symbols.
