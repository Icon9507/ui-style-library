---
version: alpha
name: Vermilion Masthead
description: "A broadsheet translated to iOS: pure white newsprint, a heavy serif masthead in vermilion, full-bleed photographs with square corners, bold serif headlines over lighter serif deks, and neutral sans chrome. Structure comes from newspaper rules — a thick-over-thin double rule under the section tabs and a 4pt red tick in front of every section head. Red is the only colour the interface owns; everything else is ink on paper."
colors:
  primary: "#121212"
  accent: "#D6202A"
  light:
    canvas: "#FFFFFF"
    desk: "#E7E7E5"
    surface: "#FFFFFF"
    well: "#F3F3F1"
    hairline: "#DEDEDC"
    rule: "#3A3A3A"
    ink: "#121212"
    text: "#2C2C2C"
    secondary: "#5F5F5F"
    tertiary: "#9A9A9A"
    accent: "#D6202A"
    illo-coral: "#F0705A"
    illo-butter: "#F4C542"
    illo-sky: "#A9CCEA"
    illo-slate: "#33435F"
  dark:
    canvas: "#101010"
    desk: "#1A1A1A"
    surface: "#1E1E1E"
    well: "#2A2A2A"
    hairline: "#333333"
    rule: "#CFCFCF"
    ink: "#F5F5F3"
    text: "#E0E0DE"
    secondary: "#A4A4A2"
    tertiary: "#6E6E6C"
    accent: "#F0434B"
typography:
  masthead: { fontFamily: New York, fontSize: 21px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.4px }
  article-headline: { fontFamily: New York, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  lead-headline: { fontFamily: New York, fontSize: 25.5px, fontWeight: 700, lineHeight: 1.18, letterSpacing: -0.3px }
  row-headline: { fontFamily: New York, fontSize: 17px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.1px }
  figure: { fontFamily: New York, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  dek: { fontFamily: New York, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.35 }
  body: { fontFamily: New York, fontSize: 17.5px, fontWeight: 400, lineHeight: 1.5 }
  pull-quote: { fontFamily: New York, fontSize: 21px, fontWeight: 600, lineHeight: 1.3, letterSpacing: -0.2px }
  section: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.2px }
  tab: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.0 }
  byline: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.3px }
  kicker: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.8px }
  meta: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.3 }
  tab-bar: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  photo: 0px
  button: 3px
  card: 8px
  pill: 9999px
spacing:
  margin: 18px
  article-margin: 20px
  desk-margin: 16px
  card-padding: 18px
  card-gap: 14px
  tick-width: 4px
  tick-gap: 14px
  tab-gap: 28px
  top-bar: 48px
  tab-bar: 58px
---

# Design System: Vermilion Masthead (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: *The Northline Post*, a fictional national daily.

## 1. Visual Theme & Atmosphere

Vermilion Masthead is a morning paper folded into a phone. The page is **pure white** and nearly everything on it is ink: a heavy serif for what happened, a lighter serif for why it matters, a plain sans for the machinery around it. No shadows, no chrome gradients — photographs carry the colour, type carries the hierarchy.

The interface owns one colour, **vermilion** (`#D6202A`): the masthead, the active section, and the signature **4pt vertical tick** in front of section heads, kickers and pull quotes, like a proof-reader's stroke in the margin. Structure comes from **newspaper rules**, not boxes: a thick-over-thin double rule closes the tabs, hairlines separate stories, photos run **full bleed with square corners**. Only the leisure screens (stats, puzzles) change register, to a grey desk (`#E7E7E5`) with flat white cards and ink-outlined isometric illustration.

**Key Characteristics:**
- White canvas `#FFFFFF`, ink `#121212`, one accent `#D6202A`; no shadows anywhere
- Vermilion heavy-serif masthead with a 7pt lozenge at its shoulder
- Active tab: 3pt red underline sitting on a double rule (1.5pt + 0.5pt, 2pt apart)
- Full-bleed, square-cornered photos; bold serif headline → serif dek → caps sans byline
- 4pt red tick before every section head, kicker and pull quote
- Outlined controls only: capsule pills and one square 3pt-radius button
- Grey desk + flat white 8pt cards + outlined isometric illustration for stats and games

## 2. Color Palette & Roles

### Ink & paper
- **Ink** `#121212`: headlines, bylines, chart bars, button outlines and labels.
- **Text** `#2C2C2C`: deks, body copy, inactive tabs, toolbar and tab-bar glyphs.
- **Secondary** `#5F5F5F`: read time, datelines, captions, units.
- **Tertiary** `#9A9A9A`: overflow ellipsis, recommendation reasons, chart value labels.
- **Canvas / Surface** `#FFFFFF`: every reading screen and every card.
- **Desk** `#E7E7E5`: background of stats and puzzle screens only.
- **Well** `#F3F3F1`: bar tracks. **Hairline** `#DEDEDC` (0.5pt) between stories; **Rule** `#3A3A3A` for the double rule and chart baselines.

### Accent discipline
- **Vermilion** `#D6202A`: masthead, active tab underline, active tab-bar item, ticks, kickers, reading-progress line, and the single "today / top" datum in a chart.
- Never a button fill, never a background wash, never body text. At most one red data mark per chart.

### Illustration palette (desk screens only)
Coral `#F0705A`, butter `#F4C542`, sky `#A9CCEA`, slate `#33435F`, white, all outlined in 1.4pt ink with a solid ink cast shadow. These colours never leak into chrome.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Masthead | New York | 21pt | 800 | −0.4 | Product name, caps, vermilion |
| Article Headline | New York | 30pt | 700 | −0.6 | Detail screen, up to 4 lines |
| Lead Headline | New York | 25.5pt | 700 | −0.3 | Front-page lead |
| Row Headline | New York | 17pt | 700 | −0.1 | Compact text + thumbnail rows |
| Figure | New York | 50pt | 700 | −1.0 | Stat numerals; units in SF 17 medium |
| Dek / Body | New York | 16.5 / 17.5pt | 400 | 0 | Summary, article text (line height 1.5) |
| Section | SF Pro | 22pt (15pt in cards) | 600 | −0.2 | Tick headers |
| Byline | SF Pro | 13pt | 700 | +0.3 | Caps author name |
| Kicker | SF Pro | 11.5–12.5pt | 700 | +0.8–1.1 | Caps section label in red |
| Meta | SF Pro | 12–14.5pt | 400 | 0 | Read time, dateline, captions |

Principles: serif reports, sans operates. Caps only for mastheads, bylines, kickers and square buttons.

## 4. Component & Surface Craft

- **Top bar** (48pt): 44pt icon targets either side, masthead or serif title centred; no material, no large title.
- **Section tabs**: 0.5pt hairline above, 28pt gaps, first tab at 22pt; the row fades out over the last 16% of width instead of truncating. Active tab = semibold + 3pt red bar overhanging the label by 5pt each side. Closed by the **double rule**.
- **Lead story**: full-bleed photo (≈ 262pt), headline, dek (+9), byline (+10), meta row (+22: read time left, ellipsis right), hairline.
- **Compact row**: red kicker, 17pt bold serif headline, grey meta; a 104×78 square-cornered thumbnail on the right; 16pt vertical padding; hairline inset to the text edge.
- **Square button**: 42pt tall, 22pt side padding, 3pt radius, 1.2pt ink stroke, caps label. The only "primary" button in the system.
- **Desk card**: white, 8pt continuous radius, 18pt padding, no border, no shadow; 14pt gaps on a 16pt margin.
- **Tab bar**: white, 0.5pt hairline, five items; glyph 17pt semibold over a 12.5pt label; active item red and semibold.

## 5. Layout, Spacing & Rhythm

- Reading margins: 18pt on fronts and feeds, 20pt in articles; photos ignore the margin on fronts and articles, respect it inside the personal feed.
- Article order: kicker → headline (+12) → dek (+10) → byline row with listen pill (+18) → photo (+20) → caption (+9) → body (+20), paragraphs 18pt apart.

## 6. Data, Media & Interactive States

- **Bar chart**: 22pt-wide square-ended ink columns on a 1pt rule baseline, value above in 11pt tertiary, weekday initial below; today's column, value and label switch to red.
- **Figures**: large serif numerals with small sans units on the same baseline ("4 h 12 min"); comparison sentence in secondary beneath. No red/green deltas.
- **Selected**: red underline (tabs) or red tint (tab bar). **Pressed**: opacity 0.6. **Disabled** pills: stroke and label drop to tertiary.

## 7. Do's & Don'ts

**Do**
- Let photographs bleed edge to edge and keep their corners square.
- Put a red tick in front of every section head, kicker and pull quote — always 4pt wide.
- Close tab rows with the thick-over-thin double rule.
- Use outlined controls: capsule for utilities, square for the single call to action.

**Don't**
- Don't fill buttons with red or ink, and don't add drop shadows or blur materials.
- Don't round photographs or place text over them on reading screens.
- Don't use system grouped lists, large navigation titles or pill-shaped segmented controls.
