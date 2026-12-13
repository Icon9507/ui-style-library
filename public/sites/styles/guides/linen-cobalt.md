---
version: alpha
name: Linen Cobalt
description: "A calm, native iOS productivity style: warm linen paper edge to edge, soft sand grouped cards with warm hairlines, deep charcoal ink, and one disciplined cobalt blue reserved for everything you can touch. Bold section heads ride on a hairline rule with a quiet count pill at the trailing edge."
colors:
  primary: "#2E5AD8"
  primary-soft: "#2E5AD81A"
  bar-rest: "#2E5AD838"
  light:
    paper: "#FBF4EC"
    card: "#F1E7DE"
    well: "#E9DFD5"
    hairline: "#E2D7CB"
    ink: "#1E1C19"
    text: "#3A3631"
    secondary: "#78726A"
    tertiary: "#A59D93"
  dark:
    paper: "#1A1815"
    card: "#26231F"
    well: "#312D28"
    hairline: "#3A352F"
    ink: "#F3EDE4"
    text: "#DDD6CC"
    secondary: "#A39C92"
    tertiary: "#6F6961"
    primary: "#5A80F0"
typography:
  large-title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0.4px }
  hero-figure: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  stat-figure: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section-head: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  field: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 400, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.25 }
  row-label: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.25 }
  option-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.45 }
  action: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  option-desc: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  row-sub: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  count-pill: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.3px }
  chart-label: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  bar: 5px
  field: 11px
  card: 16px
  full: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  row-height: 62px
  row-height-compact: 50px
  icon-slot: 28px
  section-gap: 30px
  head-to-card: 14px
---

# Design System: Linen Cobalt (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro (402pt wide). The example app is *Hearthlist*, a personal projects & home-upkeep notebook; the style transfers to any calm list-driven productivity product.

## 1. Visual Theme & Atmosphere

Linen Cobalt is a warm paper notebook rendered in pure iOS-native grammar. The whole screen is one soft linen tone (`#FBF4EC`) — slightly peach, never yellow, never white. Content lives in **sand grouped cards** (`#F1E7DE`, 16pt continuous radius) that sit flush on the paper with no shadow and no border; the card tone is only a step darker than the paper, so the page reads as one warm material with gentle pressed-in panels.

Ink is deep warm charcoal (`#1E1C19`) for titles and rows, a warm grey (`#78726A`) for supporting lines, a pale grey (`#A59D93`) for counts and timestamps. Then there is **cobalt** (`#2E5AD8`): every interactive glyph, the leading icon of every row, the checkboxes, text actions ("Sort", "Done"), the active tab and the current chart bar. Cobalt is never used for body text or decorative fills — if it's blue, you can tap it (or it's "the one that matters now").

The signature move is the **ruled section head**: a 23pt bold title, a quiet sand count pill on the trailing edge, then a full-width 1pt warm hairline 10pt below — and only then the card. It gives each shelf of content a printed, catalogued feel. The second signature is the **option card**: grouped rows with a cobalt icon, a semibold title, a two-line grey description and a cobalt checkmark at the trailing edge for the selected one.

**Key Characteristics:**
- One linen paper (`#FBF4EC`) edge to edge; sand cards (`#F1E7DE`) with 16pt continuous corners; no shadows, no gradients
- Cobalt `#2E5AD8` = interactive only: row icons, checkboxes, text actions, active tab, current bar
- Ruled section heads: bold title + count pill + full-width hairline
- Inset hairlines inside cards start at the text edge, never under the icon
- Uppercase 13pt grey captions above form cards (settings-style), bold ruled heads above content cards
- Native iOS 26 chrome: large titles, glass toolbar buttons, floating glass tab bar

## 2. Color Palette & Roles

### Accent
- **Cobalt** (`#2E5AD8`, dark `#5A80F0`): interactive glyphs, checkbox strokes (55% when empty, solid fill when done), text actions, prominent "Done" capsule, selected filter chip fill, active tab, current chart bar.
- **Cobalt Soft** (`#2E5AD8` @ 10%): background of an urgent due pill.
- **Cobalt Rest** (`#2E5AD8` @ 22%): non-current chart bars.

### Surfaces (Light / Dark)
- **Paper** `#FBF4EC` / `#1A1815` — page background behind everything.
- **Card** `#F1E7DE` / `#26231F` — grouped cards, summary strip, chart card, idle filter chips.
- **Well** `#E9DFD5` / `#312D28` — input fields inside a card, count pills, neutral due pills.
- **Hairline** `#E2D7CB` / `#3A352F` — section rules, inset row separators, stat dividers.

### Text
- **Ink** `#1E1C19` / `#F3EDE4` — titles, row labels, figures.
- **Text** `#3A3631` / `#DDD6CC` — notes prose.
- **Secondary** `#78726A` / `#A39C92` — row subtitles, descriptions, captions, units.
- **Tertiary** `#A59D93` / `#6F6961` — trailing counts, chevrons, timestamps, chart labels, placeholder text.

### Semantic
- **Done**: filled cobalt circle with white check; the label turns Tertiary with a strikethrough (feed) or Secondary (checklist).
- **Urgent / soon**: cobalt text on Cobalt Soft pill. No red, no green, no orange.

## 3. Typography Rules

One family: **SF Pro** (system). Tabular digits for counts and chart values.

| Role | Size | Weight | Colour | Notes |
|------|------|--------|--------|-------|
| Large Title | 34 | 700 | Ink | Native navigation large title |
| Hero Figure | 40 | 700 | Ink | −1 tracking; unit 16pt Secondary on baseline |
| Stat Figure | 26 | 700 | Ink | Summary strip, centred over 13pt caption |
| Section Head | 23 | 700 | Ink | −0.3 tracking; followed by hairline rule |
| Field | 19 | 400 | Ink | Name field in detail card |
| Card Title | 18 | 600 | Ink | Featured card title |
| Row Label | 17 | 400 | Ink | Every list row |
| Option Title | 17 | 600 | Ink | Selector rows |
| Body | 16 | 400 | Text | Notes, +4pt line spacing |
| Text Action | 16–17 | 600 | Cobalt | "Sort", "Done" |
| Option Desc | 14.5 | 400 | Secondary | Wraps to 2 lines |
| Row Sub | 13.5 | 400 | Secondary | One line, truncate |
| Count Pill | 14 | 600 | Secondary | Tabular digits |
| Caption | 13 | 400 | Secondary | UPPERCASE, +0.3 tracking, form sections only |
| Chart Label | 12.5 | 400 | Tertiary | Current: 700 Ink |

Principles: bold for heads and titles, regular for rows; size before colour; title case for heads, sentence case for rows and descriptions.

## 4. Component Stylings

**Ruled Section Head** — HStack(title, Spacer, CountPill) + 1pt Hairline, 10pt gap, 20pt margins; 30pt above, 14pt to the card.

**Count Pill** — capsule, Well fill, 10×4pt padding, 14pt semibold Secondary. Can hold a short range ("Nov 22–28").

**Grouped Sand Card** — Card fill, 16pt continuous radius, 20pt screen margins, rows 62pt (two-line) or 50–52pt (single). Inset hairline starts at the text column (≈56–58pt).

**List Row** — 28pt cobalt outline SF Symbol slot · 14pt gap · label (17 Ink) + sub (13.5 Secondary) · Spacer · tertiary count · 13pt semibold tertiary chevron.

**Featured Capture Card** — Card fill, 16pt padding; header row with cobalt tray icon, 18pt semibold title, Secondary sub and trailing cobalt text action; below, a 44pt Well input (11pt radius) with filled cobalt plus, tertiary placeholder and secondary mic glyph.

**Checkbox** — 23pt circle, 1.6pt cobalt stroke at 55%; done = solid cobalt + 11pt bold white check.

**Due Pill** — 13pt medium, 9×4pt padding; neutral = Well + Secondary; urgent = Cobalt Soft + Cobalt.

**Filter Chips** — 32pt capsules, horizontally scrolling; selected = cobalt fill + white semibold; idle = Card fill + Text.

**Option Selector Card** — rows with 22pt cobalt icon, semibold title, 2-line description, trailing 18pt semibold cobalt checkmark on the selected row only.

**Summary Strip** — one Card with 3 equal columns separated by 1×44pt hairlines; figure over caption.

**Bar Chart Card** — Card, 18pt padding; hero figure row with trailing cobalt trend label; 7 bars with 5pt radius, Cobalt Rest, current bar solid Cobalt with bold Ink value and day letter.

**Buttons** — toolbar uses native iOS 26 glass buttons tinted cobalt; the primary confirm ("Done") is a `.borderedProminent` cobalt capsule; secondary actions are cobalt text.

## 5. Layout Principles

- 20pt screen margins; card internal padding 16pt; all text in a card aligns to one column right of the 28pt icon slot.
- Vertical rhythm: 30pt between sections, 14pt from rule to card, 26pt between form groups (caption + card).
- Content scrolls under the floating glass tab bar; no custom headers or banners.

## 6. Depth & Elevation

Flat. Surfaces are differentiated only by tone (Paper → Card → Well). The only elevation is the system's own glass (toolbar buttons, tab bar).

## 7. Do's and Don'ts

- Do keep cobalt for touchable things and the "current" datum.
- Do rule every content section head with a hairline and a count pill.
- Don't add shadows, borders or gradients to cards.
- Don't use cobalt for paragraphs, or other hues for status.
- Don't put colored header bands or hero banners above content.

## 8. Responsive Behavior

Large titles collapse to inline on scroll; filter chips scroll horizontally; descriptions wrap, row subtitles truncate to one line. Minimum hit area 44pt; Dynamic Type scales rows vertically (cards grow, never clip).

## 9. Agent Prompt Guide

"Warm linen `#FBF4EC` page, sand `#F1E7DE` 16pt grouped cards with warm `#E2D7CB` hairlines, charcoal `#1E1C19` ink, warm grey `#78726A` secondary, cobalt `#2E5AD8` only for interactive icons/checkboxes/actions/active tab. Section heads: 23pt bold + trailing sand count pill + full-width hairline. Native iOS 26 large titles and glass tab bar. No shadows, no gradients."
