---
version: alpha
name: Warm Folio
description: "A light, publication-grade iOS style for documents worth keeping: warm paper canvas, cream page cards floating on a flat backdrop tone pulled from each document's cover, and a serif voice with one italic accent word per headline. Signature anchors are the stacked cover page with ribbon bookmark and drop cap, and accent-ink bold phrases inside running prose. One ink accent per document, drawn from its backdrop; the rest is paper and warm grey."
colors:
  primary: "#23251D"
  accent: "#2F5D46"
  light:
    canvas: "#F5EFE1"
    page: "#FBF6EC"
    mist: "#F0F3FB"
    well: "#EDE5D3"
    hairline: "#E5DDC5"
    ink: "#23251D"
    secondary: "#5E5A52"
    tertiary: "#9A9488"
    accent: "#2F5D46"
    accent-soft: "#D7E3D2"
    bar-muted: "#AFC0A9"
    chip: "#EEE7D6"
    backdrop-moss: "#537165"
    backdrop-ochre: "#DC7C29"
    backdrop-navy: "#27407E"
    accent-ochre: "#C8641E"
    accent-indigo: "#3A4FA0"
    flag: "#E5484D"
  dark:
    canvas: "#150E07"
    page: "#2B2316"
    well: "#362C1D"
    hairline: "#3C3322"
    ink: "#F2EDE8"
    secondary: "#C5BCB0"
    tertiary: "#8A7F70"
    accent: "#8FBF9F"
    accent-soft: "#2C3D31"
    bar-muted: "#4F5E4E"
    chip: "#3A3021"
    backdrop-moss: "#2C3D35"
    backdrop-ochre: "#5A3414"
    backdrop-navy: "#18244A"
    flag: "#F06A6E"
typography:
  cover-title: { fontFamily: New York, fontSize: 32px, fontWeight: 400, lineHeight: 1.12, letterSpacing: -0.6px }
  display: { fontFamily: New York, fontSize: 30px, fontWeight: 400, lineHeight: 1.15, letterSpacing: -0.5px }
  statement: { fontFamily: New York, fontSize: 21px, fontWeight: 400, lineHeight: 1.33, letterSpacing: -0.2px }
  section-serif: { fontFamily: New York, fontSize: 19px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.1px }
  row-title: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 1.22, letterSpacing: -0.1px }
  body-serif: { fontFamily: New York, fontSize: 16px, fontWeight: 400, lineHeight: 1.5, letterSpacing: 0px }
  row-meta: { fontFamily: New York, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  section-sans: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.4px }
  chip: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.2px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  chip: 9999px
  thumb: 8px
  cover-image: 12px
  stat-card: 20px
  page: 22px
  button: 9999px
spacing:
  margin: 20px
  page-padding: 20px
  row-height: 80px
  thumb: 60px
  section-gap: 28px
  stack-offset: 8px
  button-height: 48px
  tab-height: 56px
---

# Design System: Warm Folio (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A document you want to keep. Warm paper canvas (`#F5EFE1`); every long-form page sits on it as a cream page card (`#FBF6EC`) that looks printed. A cover-led page tints the whole screen with a **flat backdrop tone from its cover** (moss `#537165`, ochre `#DC7C29`, navy `#27407E`); the page floats over it on a soft wide shadow, two ghost sheets peeking beneath.

The voice is New York serif. Each headline has **one italic word in accent ink** ("Kitchen *journal*"). Prose is serif 16/24 with an accent drop cap on covers; key phrases go **bold in accent**, optionally on a pale highlighter wash. Light is the primary mode; dark (espresso) is its counterpart.

**Key Characteristics:**
- Paper canvas; page cards 22pt radius, shadow `black 8% / blur 24 / y 8`
- Cover page stacked over 2 ghost sheets (8pt offset each) on a full-bleed backdrop tone
- Serif for everything read; SF Pro only for chrome, chips, tabs, CTA
- One italic accent word per headline (Latin only)
- ALL-CAPS tracked accent eyebrows with ` · `: `AUTUMN BAKING · RECIPE NO. 12`
- 3-line accent drop cap; bold accent phrases inside body text
- Accent ribbon bookmark on cover image and kept rows
- Floating pale tab capsule, 3 items, selected in a tinted inner pill

## 2. Color Palette & Roles

### Ink
- **Ink** `#23251D` — titles, prose, figures, tab glyphs (14.6:1).
- **Secondary** `#5E5A52` — italic meta, quantities, chip labels (6.4:1).
- **Tertiary** `#9A9488` — date suffixes, axis labels, checked ingredients. Metadata only.

### Surfaces
- **Canvas** `#F5EFE1` feed/stats; **Page** `#FBF6EC` cards, sheet, tab capsule, wells.
- **Well** `#EDE5D3` segmented/stepper track. **Mist** `#F0F3FB` only for cool utility screens, never beside paper.
- **Backdrops** moss / ochre / navy: flat full-bleed, never gradients.

### Accent discipline
- One accent per document, from its backdrop: moss → `#2F5D46`, ochre → `#C8641E`, navy/mist → `#3A4FA0`. Inks italic words, eyebrows, drop cap, bold phrases, ribbons, checks, current bar, the solid CTA.
- **Accent-soft** `#D7E3D2` highlighter wash and selected tab pill; **Bar-muted** `#AFC0A9` inactive bars.
- **Chip** `#EEE7D6` + secondary label for category meta — never accent.
- **Flag** `#E5484D` small task flags only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Cover Title | New York | 32 | 400 | Cover, last word italic accent |
| Display | New York | 30 | 400 | Screen title |
| Statement | New York | 21 | 400 | Stat sentence, bold accent spelled-out numbers |
| Section Serif | New York | 19 | 600 | "Ingredients", "Method", accent |
| Row Title | New York | 17 | 400 | List rows, detail title |
| Body Serif | New York | 16/24 | 400 | Prose, steps, ingredients; italic 16 nav title |
| Row Meta | New York Italic | 12.5 | 400 | "1 hr 25 min · serves six" |
| Section Sans | SF Pro | 14 | 600 | "This week" + tertiary regular suffix |
| Eyebrow | SF Pro | 11 | 500 | ALL CAPS, +1.4, accent |
| Chip / Tab / CTA | SF Pro | 11 / 10.5 / 17 | 500/600/500 | Meta chips, tabs, button |

Old-style numerals in prose; lining tabular, right-aligned in quantities and stats; spell small numbers in prose. **Chinese:** Songti SC only if bundled, else PingFang SC — Regular large titles, Light captions; italic accent for Latin words only (CJK gets colour, no italic); CJK eyebrow tracking +0.5.

## 4. Component & Surface Craft

- **Cover page**: page card inset 16pt on the backdrop; ghost sheets offset 8/16pt down, inset 4/8pt. Image 12pt inset, 12pt radius, ~4:3. Ribbon 22×40pt, V-notch, overhangs image top 8pt, 24pt from right. Then eyebrow, title, hairline, 3-col spec row, hairline, drop-cap prose.
- **Top chrome**: no large nav bar. 40pt circular Page wells, 18pt thin outline ink glyphs; centred italic serif title.
- **Segmented**: Well capsule 36pt, SF 14 secondary; selected = Page capsule inset 3pt, ink semibold.
- **Feed row**: 80pt; 60pt thumb (8pt radius, flat tone + illustration), 14pt gap, 2-line row title + italic meta; right column ribbon 14×22pt top, chip bottom. 0.5pt hairline between rows.
- **Meta chip**: 20pt capsule, 8pt h-pad, Chip fill.
- **Stat card**: Page, 20pt radius, 20pt padding, shadow `black 6% / blur 20 / y 6`; statement, hairline, 3 figure columns (serif 19 over SF 11 tertiary).
- **Ingredient row**: 36pt; 20pt checkbox (1.25pt tertiary ring / accent fill + Page check); serif label, optional chip, right lining quantity. Checked → tertiary label, no strikethrough. Stepper: 32pt Well capsule, selected Page.
- **Primary CTA**: 48pt accent capsule, 16pt side inset, Page SF 17 label, leading outline glyph. One per screen, pinned.
- **Tab bar**: floating capsule 56×~245pt, Page 92% + blur, page shadow; 22pt filled ink glyph + SF 10.5 label; selected inner capsule 4pt inset in accent-soft (white 25% on backdrops).

## 5. Layout, Spacing & Rhythm

- Margin 20pt on canvas, 16pt around page cards on backdrops; page padding 20pt.
- Eyebrow → display 8pt; display → segmented 16pt; section gap 28pt; head → first row 10pt.
- Multiples of 4; lists sit on canvas between hairlines.
- Bottom inset ≥ 100pt for tab bar; detail reserves 80pt for the CTA.
- Prose measure ≤ 34 chars cover, ≤ 42 detail.

## 6. Data, Media & Interactive States

- **Bars**: 14pt wide, 6pt gap, 2pt top radius, Bar-muted; current bar accent with SF 12 semibold value above. Y labels 0/3/6 right, SF 10 tertiary; dashed 0.5pt gridlines.
- **Ranked list**: italic accent serif rank 19pt, 44pt thumb, right SF 12 secondary count.
- **Highlight**: bold accent on Accent-soft, 2pt overhang, 3pt radius; one per section.
- **Pressed**: rows → Well; capsules 0.97 scale; 120ms.
- **Empty**: one page card, serif line + secondary italic line.

## 7. Do's & Don'ts

**Do**
- Let the cover set the backdrop tone and the single accent below it.
- Float page cards on a soft wide shadow; stack ghost sheets behind covers.
- Keep one solid accent CTA per screen.
- One italic accent word per headline.

**Don't**
- Never serif on bright white with grey cards.
- Never fake paper texture or torn edges.
- Never gradient covers when no image exists — use a flat backdrop tone.
- Never more than one accent per page.
- Never sans-serif document titles.
- Don't box text blocks or use grouped `List`/`Form` cards.
- Don't use red except for small task flags.
