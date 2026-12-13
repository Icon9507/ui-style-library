---
version: alpha
name: Poster Slate
description: "A dim lobby lined with posters: blue-grey slate (never black) where flat 2:3 cover art supplies the colour and the chrome stays white, grey and hairline-flat. Signature anchors are the boxed thin-numeral row gutter, full-bleed uppercase section bands and tiny status-dot rows where colour is the data. Three semantic paints only — green done, orange liked, sky queued — never larger than a glyph or a 44pt key."
colors:
  primary: "#FFFFFF"
  accent: "#00D45A"
  dark:
    canvas: "#181B20"
    bar: "#14171C"
    raised: "#242A31"
    band: "#2C3440"
    gutter: "#1F242A"
    divider: "#2C3440"
    keyline: "#FFFFFF1A"
    ink: "#FFFFFF"
    secondary: "#9AABB8"
    tertiary: "#667788"
    bar-chart: "#7C8B99"
    track: "#3A434E"
    done: "#00D45A"
    liked: "#FF8A1F"
    queued: "#40BCF4"
  light:
    canvas: "#F4F5F6"
    bar: "#FFFFFF"
    raised: "#FFFFFF"
    band: "#E6E9ED"
    gutter: "#ECEFF2"
    divider: "#DDE2E7"
    keyline: "#14181C1A"
    ink: "#14181C"
    secondary: "#556677"
    tertiary: "#99AABB"
    bar-chart: "#8796A5"
    track: "#D3D9DF"
    done: "#00B04B"
    liked: "#F07A10"
    queued: "#1FA6E0"
typography:
  display: { fontFamily: SF Pro Display, fontSize: 30px, fontWeight: 700, lineHeight: 36px, letterSpacing: -0.4px }
  figure-xl: { fontFamily: SF Pro Display, fontSize: 64px, fontWeight: 200, lineHeight: 64px, letterSpacing: -1.5px }
  figure-stat: { fontFamily: SF Pro Display, fontSize: 24px, fontWeight: 300, lineHeight: 28px, letterSpacing: -0.3px }
  gutter-numeral: { fontFamily: SF Pro Display, fontSize: 24px, fontWeight: 200, lineHeight: 26px, letterSpacing: -0.5px }
  hero-title: { fontFamily: SF Pro Display, fontSize: 20px, fontWeight: 600, lineHeight: 24px, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 600, lineHeight: 20px, letterSpacing: -0.1px }
  qualifier: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 400, lineHeight: 16px, letterSpacing: 0px }
  body: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 22px, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 17px, letterSpacing: 0px }
  section: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 600, lineHeight: 14px, letterSpacing: 1.1px }
  cover-type: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 20px, letterSpacing: 0px }
  tab: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0px }
rounded:
  cover: 3px
  thumb: 2px
  gutter: 3px
  tag: 3px
  progress: 1px
  icon-button: 9999px
  tab-selected: 9999px
  tab-capsule: 9999px
spacing:
  margin: 14px
  row-height: 70px
  gutter-box: 40px
  thumb-width: 36px
  band-height: 26px
  grid-gap: 10px
  section-gap: 20px
  tab-height: 56px
---

# Design System: Poster Slate (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A dim lobby lined with framed posters. The ground is blue-grey slate `#181B20`, cool and low, never black. Nearly all colour comes from **flat, screen-printed 2:3 cover art** with titles printed inside the art. The chrome is white type, blue-grey secondaries and hairlines.

Lists use **full-bleed section bands** (`#2C3440`, uppercase label left, count right), not cards. Each row starts with a **boxed gutter** holding a large thin numeral (date over weekday, rank over hours, part number).

Heroes bleed an illustration to the top edge and fade into slate through one vertical scrim. Under the hero title runs a **status-dot row**: green = done, open ring = current, grey = left.

**Key Characteristics:**
- Dark-first: canvas `#181B20`, bars `#14171C`, raised `#242A31`, bands `#2C3440`
- Covers 2:3, 3pt radius, 1pt keyline `#FFFFFF` @10%, never tinted
- Boxed gutter 40×52pt `#1F242A`, numeral 24pt weight 200 + 9pt uppercase sub-label
- Bands 26pt tall, 11pt uppercase label tracked +10%, count in tertiary
- Semibold white title + trailing Regular secondary qualifier 3pt smaller
- Three paints only: green `#00D45A`, orange `#FF8A1F`, sky `#40BCF4`
- Floating 4-item tab capsule, selected item in a lighter inner capsule

## 2. Color Palette & Roles

**Primary mode: dark**; light tokens mirror the roles.

### Ink
- **Ink** `#FFFFFF`: titles, figures, gutter numerals, selected tab, play fill.
- **Secondary** `#9AABB8` (7.6:1 on canvas): qualifiers, subtitles, body, band labels.
- **Tertiary** `#667788` (3.6:1): counts, axis, weekday labels, idle tabs. Metadata only.

### Surfaces
- **Canvas** `#181B20` page; **Bar** `#14171C` tab base; **Raised** `#242A31` icon buttons, year pill, pressed row.
- **Band** `#2C3440` section bands and 0.5pt dividers; **Gutter** `#1F242A` numeral boxes.

### Accent discipline
- Green = finished or done, plus progress dots. Orange = favourite. Sky = queued, saved or link.
- Use them only as a ≤14pt glyph, a 6pt dot or a 44pt key. No fills, no tints, no chart series.
- Charts stay neutral: bars `#7C8B99`, highlight `#FFFFFF`, tracks `#3A434E`.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Display | 30 | 700 | −0.4 | Screen title |
| Figure XL | SF Pro Display | 64 | 200 | −1.5 | Hero stat |
| Figure Stat | SF Pro Display | 24 | 300 | −0.3 | Stat strip; unit 13 secondary |
| Gutter | SF Pro Display | 24 | 200 | −0.5 | Date / rank / part |
| Hero Title | SF Pro Display | 20 | 600 | −0.2 | Continue / detail title |
| Row Title | SF Pro Text | 15 | 600 | −0.1 | One line, tail-truncate |
| Qualifier | SF Pro Text | 12 | 400 | 0 | Trailing duration, secondary |
| Body | SF Pro Text | 15 | 400 | 0 | 22pt leading, secondary |
| Meta | SF Pro Text | 13 | 400 | 0 | Subtitles, legends |
| Section | SF Pro Text | 11 | 600 | +1.1 | Uppercase bands, eyebrows |
| Tab | SF Pro Text | 10 | 500 | 0 | Tab labels |

Use one grotesk family. Set numerals in gutters and stat strips with `.monospacedDigit()`. Uppercase is only for bands, eyebrows and gutter sub-labels. **Chinese:** PingFang SC Semibold titles; Regular body at 1.6 line height; untracked 12pt Medium band labels; qualifiers stay smaller and lighter; numerals stay SF Pro.

## 4. Component & Surface Craft

- **Shelf grid**: 3 columns, 10pt gaps, covers ~118×177pt. Below: glyphs left, count right.
- **Hero**: art from y=0, ~230pt tall, with a 40pt scrim to `#181B20`. Wordmark 20pt semibold left; 22pt line icons right.
- **Continue block**: eyebrow, then title + qualifier, then the dot row (6pt dots, 4pt gap) + `18m left`. 40pt white play circle on the right.
- **Band legend**: glyph + label pairs (`Finished`, `Favorite`, `Queued`), 12pt apart.
- **Episode row**: 70pt tall: gutter, 10pt gap, 36×54 thumb (2pt radius, keyline), 10pt gap, title over subtitle, 14pt glyphs trailing. 0.5pt divider.
- **Text tabs**: 15pt. Selected: white 600 + 2pt×16pt underline. Others: secondary. Count right.
- **Stat strip**: 3 columns split by 28pt vertical hairlines; value above, Section label below.
- **Action keys**: 44pt circles in 3 hairline-split columns. Done: green 1.5pt ring. Liked: orange disc. Queued: sky disc. 12pt label below.
- **Icon buttons**: 40pt `#242A31` @85% circle, 0.5pt keyline, 20pt glyph. Year pill: 32pt capsule.
- **Tab capsule**: 56pt tall, 30pt side margins, `#14171C` @92%, keyline, 4 items. Selected sits in a 48pt `#3A434E` capsule. This is the only translucent surface.

## 5. Layout, Spacing & Rhythm

- Margin 14pt. Display title 16pt below the icon row, tabs 10pt below it, first band 12pt below the tabs.
- Bands bleed full width. Rows sit on the canvas with no container. 20pt between a group and the next band.
- Detail: the 96×144 cover overlaps the hero by 60pt; action row 16pt below; body follows a hairline.
- Rails: a 32×86 rank tile + 58×86 cover per item, bleeding off the trailing edge.
- Keep a bottom inset of ≥100pt. Use a 2pt grid. Rows never exceed 2 lines.

## 6. Data, Media & Interactive States

- **Weekly bars**: 4pt columns, 2pt gaps, `#7C8B99`. Selected bar is white with a 1pt guide to a 12pt callout. Right-side tertiary y labels, dashed band-coloured gridlines.
- **Topic bars**: label left, 130pt × 3pt track, `#9AABB8` fill, monospaced value right.
- **Progress**: dots are green (done), white ring (current) and `#4A5562` (left). Linear: 2pt track, white fill.
- **Glyphs**: 14pt discs with knocked-out icons, ordered done → liked → queued. Playing row: white pause glyph.
- **States**: pressed row `#242A31`; pressed key opacity 0.7; selected tab uses the inner capsule only.
- **Empty**: band + one centred meta line. **Loading**: `#242A31` 2:3 placeholder, 200ms fade.

## 7. Do's & Don'ts

**Do**
- Let cover art supply colour; chrome stays white, slate, hairline.
- Anchor every row with the boxed thin-numeral gutter.
- Structure long lists with full-bleed uppercase bands and right-aligned counts.
- Express status as tiny glyphs and dots, so colour itself is the data.
- Fade hero backdrops into slate with the single scrim.

**Don't**
- Never use pure black.
- Never stack rounded cards; use hairline dividers only.
- Never use accent-filled buttons with text labels.
- Never tint covers or break the 2:3 ratio.
- Never use any gradient except the scrim; no glass beyond the system tab capsule.
- Never add a fourth accent; never use violet.
