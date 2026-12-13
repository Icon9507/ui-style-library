---
version: alpha
name: Spruce Didone
description: "A collector's ledger on pure white: heavy thick-thin Didone headings stand alone above a plain grotesk, with soft grey cards and a whisper-mint field under every chart. At most once per screen, a full-width spruce floor turns the page dark for one centred serif statement. Spruce is the only strong ink; the rest is greys, a periwinkle trend band and small state pills."
colors:
  primary: "#023A15"
  accent: "#F7A889"
  light:
    canvas: "#FFFFFF"
    card: "#F8F8F7"
    media: "#ECEBE8"
    field: "#EBF5EA"
    floor: "#023A15"
    hairline: "#E4E5E5"
    rule: "#D6DCE1"
    ink: "#100F0D"
    secondary: "#6A6962"
    tertiary: "#A6A9AC"
    on-floor: "#FFFFFF"
    on-floor-secondary: "#C9D6CC"
    spruce: "#023A15"
    lime-rim: "#9ED67E"
    gain: "#1F8A3A"
    pill-active: "#C6EFB3"
    pill-active-ink: "#023A15"
    pill-closed: "#100F0D"
    pill-closed-ink: "#FFFFFF"
    pill-new: "#F7A889"
    pill-new-ink: "#5A1E08"
    trend: "#3B4FA8"
    trend-band: "#C9D3F0"
  dark:
    canvas: "#031F0C"
    card: "#0E2A17"
    media: "#14301D"
    field: "#0B2613"
    floor: "#023A15"
    floor-edge: "#4D6A57"
    hairline: "#1E3A27"
    rule: "#3A5543"
    ink: "#FFFFFF"
    secondary: "#C9D6CC"
    tertiary: "#7F9686"
    spruce: "#9ED67E"
    gain: "#7FCB8A"
    pill-active: "#24502F"
    pill-active-ink: "#C6EFB3"
    pill-closed: "#FFFFFF"
    pill-closed-ink: "#100F0D"
    trend: "#9AA8E8"
    trend-band: "#24305E"
typography:
  display: { fontFamily: Bodoni Moda, fontSize: 34px, fontWeight: 700, lineHeight: 36px, letterSpacing: -0.6px }
  floor-statement: { fontFamily: Bodoni Moda, fontSize: 32px, fontWeight: 700, lineHeight: 35px, letterSpacing: -0.5px }
  entry-title: { fontFamily: Bodoni Moda, fontSize: 28px, fontWeight: 700, lineHeight: 32px, letterSpacing: -0.4px }
  value: { fontFamily: SF Pro Text, fontSize: 22px, fontWeight: 600, lineHeight: 26px, letterSpacing: -0.2px }
  stat: { fontFamily: SF Pro Text, fontSize: 20px, fontWeight: 500, lineHeight: 24px, letterSpacing: -0.2px }
  section: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 500, lineHeight: 20px, letterSpacing: 0px }
  row-title: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 500, lineHeight: 20px, letterSpacing: -0.1px }
  body: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 21px, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 17px, letterSpacing: 0px }
  delta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 500, lineHeight: 16px, letterSpacing: 0px }
  pill: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 500, lineHeight: 14px, letterSpacing: 0px }
  tab: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0.1px }
rounded:
  thumb: 8px
  tile: 10px
  card: 16px
  media: 16px
  sheet-card: 18px
  search: 9999px
  pill: 9999px
  dot: 9999px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 12px
  row-height: 60px
  section-gap: 24px
  search-height: 44px
  thumb: 52px
  tab-height: 83px
---

# Design System: Spruce Didone (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

An auction catalogue on bright stock. The page is pure white `#FFFFFF`; headings are a **heavy thick-thin Didone** — hairline serifs, fat stems, tight leading — standing alone, left-aligned, two lines max. Below them everything is a plain grotesk. Content sits in grey cards and flat product illustration on a grey media well.

The signature move is **the spruce floor**: one full-bleed band of `#023A15` running down into the tab bar, carrying a single centred white serif statement, a grey sub-line and a 3-up stat row split by thin rules. At most one per screen, often none. On the cover a white card straddles photo and floor.

Charts and histories live on a **whisper-mint field**; trends are a periwinkle line in a pale band; points are spruce dots with a lime rim.

**Key Characteristics:**
- White canvas; grey cards `#F8F8F7` r16, shadow `#000000` 8% / blur 12 / y4
- Didone Bold 28–34pt for screen headings and entry names only
- Max one full-width spruce floor per screen, centred serif statement + 3 stats
- Mint field `#EBF5EA` behind every chart and history
- Trend `#3B4FA8` 2pt inside a `#C9D3F0` capsule band; dots spruce with `#9ED67E` rim
- Pills: mint `#C6EFB3`/spruce = active; black `#100F0D`/white = closed; salmon `#F7A889` = new
- Gains leaf `#1F8A3A`; losses stay grey — never red
- White 44pt search capsule, hairline + soft shadow, spruce glyph

## 2. Color Palette & Roles

**Primary mode: light.** Dark ("spruce night") is a counterpart, not the reference.

### Ink
- **Ink** `#100F0D` — headings, names, prices, row titles (19.6:1 on white).
- **Secondary** `#6A6962` — meta, units, negative deltas (5.6:1 on white, 5.3:1 on card).
- **Tertiary** `#A6A9AC` — axis ticks, timestamps, idle tab glyphs; never interactive labels.
- **On floor** `#FFFFFF` / `#C9D6CC` (white on spruce 13.4:1).

### Surfaces
- **Canvas** `#FFFFFF`; **Card** `#F8F8F7`; **Media** `#ECEBE8` (thumb tiles may tint toward the object, e.g. `#F2EAE2`).
- **Field** `#EBF5EA` — chart + history cards only, no shadow. **Floor** `#023A15`.
- **Hairline** `#E4E5E5` 0.5pt; **Rule** `#D6DCE1` 2pt timeline spine.

### Accent discipline
- **Spruce** is the only strong ink: floor, glyphs, back link, selected tab, dots.
- **Leaf** `#1F8A3A` — positive deltas only. **Salmon** — one count pill per screen. **Periwinkle** — trends only.
- Dark: canvas `#031F0C`, cards `#0E2A17`, floor + 1pt `#4D6A57` edge; on-floor tokens unchanged; spruce ink → lime `#9ED67E`.

## 3. Typography & Hierarchy

| Role | Font | Size/Line | Wt | Track | Use |
|---|---|---|---|---|---|
| Display | Didone | 34/36 | 700 | −0.6 | Screen heading |
| Floor statement | Didone | 32/35 | 700 | −0.5 | Centred on spruce |
| Entry title | Didone | 28/32 | 700 | −0.4 | Entry name, hero/detail |
| Value | SF Pro | 22/26 | 600 | −0.2 | Prices `€ 4,020` |
| Stat | SF Pro | 20/24 | 500 | −0.2 | Stat tiles, floor stats |
| Section / Row | SF Pro | 15/20 | 500 | 0 | Group heads, row titles |
| Body | SF Pro | 15/21 | 400 | 0 | Placeholder, sentences |
| Meta | SF Pro | 13/17 | 400 | 0 | Grey second lines, axis |
| Delta | SF Pro | 13/16 | 500 | 0 | `+1.8 %` / `−6.1 %` |
| Pill | SF Pro | 12/14 | 500 | 0 | State + count pills |
| Tab | SF Pro | 10/12 | 500/600 | +0.1 | Tab labels |

Numerals `.monospacedDigit()`; `€ 4,180`, `+3.5 %` with spaces; true minus `−`. Sentence case, no all-caps. **Chinese:** Songti SC Bold for headings if bundled, otherwise PingFang SC Semibold; reading text PingFang SC Regular, line height +10%.

## 4. Component & Surface Craft

- **Top chrome**: no nav bar. Cover: greeting + date meta, 44pt white round search button. Detail: spruce `chevron.left` + label; filled spruce bookmark.
- **Hero media**: `#ECEBE8` r16, 170–200pt tall, objects centred.
- **Overlap card**: white r18, shadow 8%/16/y6, 16pt pad, pulled ~110pt over media into the floor: title, meta, value + delta, 56pt sparkline band r10, dates.
- **Search capsule**: 44pt white, hairline + 6% shadow, spruce magnifier.
- **Saved search**: card r16, salmon pill top-right, 3 thumb tiles r10 ~62pt, 8pt gap.
- **Watch row**: card r16, 12pt pad/gap; 52pt thumb r8 · title/meta/pill · value over delta.
- **Plain row**: white 60pt, 40pt thumb, inset hairline.
- **Stat tiles**: 3-up, card r16, 14pt pad.
- **Floor**: full bleed to tab bar; 32pt pad, statement, sub-line, 3 stats split by 1pt white-25% rules.
- **Tab bar**: flat white, top hairline, 4 items, 24pt symbols; selected `.fill` + spruce semibold; others `#6A6962`; 83pt.

## 5. Layout, Spacing & Rhythm

- Margin 16pt; card padding 16pt (row cards 12); card gap 12pt; section gap 24pt.
- Display starts 20pt below status bar; search/meta 16pt below it.
- Section header: label left, meta right, 12pt above content.
- Bottom inset = tab height + 16pt; only the floor may touch the tab bar.
- 4pt grid; white space separates sections.

## 6. Data, Media & Interactive States

- **Chart card**: field r16, 16pt pad; title, value + delta; Y labels tertiary right, 0.5pt `#D6DCE1` grid.
- **Trend band**: 18–22pt `#C9D3F0` capsule, 2pt `#3B4FA8` line, round caps.
- **Dots**: 8pt spruce + 2pt lime rim. Sparkline 1.5pt; last point 7pt.
- **Pills**: 22pt capsule, 10pt h-pad. Active/Lowered/Reserved/Listed = mint; Sold = black; New = salmon.
- **Timeline**: field card; 2pt rule spine, dashed 4/4 when older; 8pt spruce dots; pill + date under each title; 14pt gaps.
- **Empty**: serif line + one grey sentence.
- **Pressed**: scale 0.98, card `#F1F1EF`. **Selected**: spruce glyph, no tint.

## 7. Do's & Don'ts

**Do**
- Let the serif heading stand alone above grotesk content.
- Use one spruce floor for one centred, full-width statement.
- Put charts and histories on mint; trends in periwinkle.
- Show state with the mint/black pill pair; one salmon count max.
- Keep shadows ≤ 8%.

**Don't**
- Never use serif in reading text, rows, meta or numbers.
- Never put spruce buttons on each row.
- Never use gradients.
- Never place two floors on one screen or shrink the floor into a panel.
- Never use saturated greens; leaf only for gains.
- Don't use red for losses, all-caps labels or grouped `List` styling.
