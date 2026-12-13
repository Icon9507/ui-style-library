---
version: alpha
name: Cobalt Footlight
description: "A theatrical dark iOS style for document tools: a pure black canvas, electric cobalt 'stage' panels lit from a radial hotspot and dissolving into black at the bottom, real white paper floating on the stage, and bold two-tone headlines where one phrase is gold and the rest is silver. The single primary action is always a white capsule with cobalt lettering."
colors:
  primary: "#1638F2"
  accent: "#E8BD4C"
  dark:
    canvas: "#000000"
    surface: "#0D0F1E"
    raised: "#171A30"
    stage-hot: "#2B55FF"
    stage: "#1638F2"
    stage-deep: "#0B1FA6"
    navy: "#060B3D"
    hairline: "#FFFFFF17"
    ink: "#F3F4F8"
    silver: "#D4D6DE"
    secondary: "#A6ABC2"
    tertiary: "#666B85"
    gold: "#E8BD4C"
    cobalt-tag-ink: "#9DB0FF"
    paper: "#FFFFFF"
    paper-ink: "#15161C"
    paper-rule: "#C9CCD6"
typography:
  display: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  screen-title: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  card-title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  section: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  paper: 3px
  row: 24px
  tile: 28px
  stage-card: 30px
  stage: 36px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 20px
  title-margin: 24px
  stage-margin: 24px
  card-padding: 20px
  row-gap: 10px
  tile-gap: 12px
  section-gap: 24px
  cta-height: 66px
  action-height: 58px
  dock-height: 66px
---

# Design System: Cobalt Footlight (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The sample product is a fictional scanner called **Quire**.

## 1. Visual Theme & Atmosphere

Cobalt Footlight treats every document like a performer. The room is dark — a true `#000000` canvas — and in it stands one **stage**: a large rounded panel of electric cobalt, brightest at a hotspot a third of the way down (`#2B55FF`), deepening to `#0B1FA6` at the rim, with barely-there radial rays. The stage does not end with an edge at the bottom; it **dissolves into black**, and that dark apron is where the headline is set. White paper floats on the lit part, crisp and unstyled, casting a long soft shadow.

Headlines are bold SF Pro at 36–40pt with tight tracking, always split in two tones: **one phrase in gold** (`#E8BD4C`), the rest in cool silver (`#D4D6DE`). Gold never becomes a button; it only points — at a word, a peak bar, the current page, the clause the assistant found.

The primary action is the opposite of the room: a **white capsule with cobalt lettering**, tall and wide, with the chevron parked at the far right. Behind it, cobalt light rises from the bottom of the canvas like footlights.

**Key Characteristics:**
- Pure black canvas `#000000`; the only large colour is the cobalt stage
- Stage: radial `#2B55FF → #1638F2 → #0B1FA6`, hotspot at (50%, 34%), 14 faint white rays at 3.5%, bottom fades to black
- Real white paper (`#FFFFFF`, 3pt radius) with legible micro-type, shadow `black 35% / r22 / y14`
- Two-tone bold headlines: gold phrase + silver remainder, centred on covers, left-aligned in app chrome
- White capsule CTA, cobalt label, 66pt tall; chevron pinned right
- Floating capsule dock with a raised white scan button glowing cobalt

## 2. Color Palette & Roles

### Stage
- **Stage Hot** `#2B55FF`: radial centre; also small floating chips and data glyphs.
- **Cobalt** `#1638F2`: stage body, CTA lettering, neutral data bars, glow.
- **Stage Deep** `#0B1FA6`: stage rim, signature ink on paper, ring gradient start.
- **Navy** `#060B3D`: footlight mid-stop, assistant chip fill, text on gold badges.

### Room
- **Canvas** `#000000` — the only background.
- **Surface** `#0D0F1E` — rows, tiles, summary card.
- **Raised** `#171A30` — circular icon buttons, dock, chart tracks, month picker.
- **Hairline** white 9%, 0.5pt — every dark card and control edge.

### Text
- **Ink** `#F3F4F8`: titles, values. **Silver** `#D4D6DE`: the non-gold half of a headline, summary prose.
- **Secondary** `#A6ABC2`: sublines, labels. **Tertiary** `#666B85`: timestamps, axes, inactive tabs.

### Accent discipline
- **Gold** `#E8BD4C`: one phrase per headline, the active page-dot dash, scan brackets, the peak bar, the selected thumbnail ring, the active tab, the highlighted clause wash (38% on paper), "special" tags on a 14% gold wash.
- Ordinary tags use `#9DB0FF` text on a 26% cobalt wash. No red, no green: status is carried by gold vs. cobalt only.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 40pt | 700 | −0.8 | Cover headline, two lines, two tones |
| Screen Title | SF Pro | 34–36pt | 700 | −0.8 | "Your library", "Paper, counted" |
| Figure | SF Pro | 60pt | 700 | −2.0 | Hero numeral on the stage, monospaced digits |
| Section | SF Pro | 20–22pt | 700 | 0 | "Recent", "By kind" |
| CTA | SF Pro | 22pt (18pt compact) | 600 | 0 | White pill label |
| Row Title | SF Pro | 15pt | 600 | 0 | Document names; one line, never truncated |
| Body | SF Pro | 15–15.5pt | 400 | 0 | Summary prose, sublines; line spacing +3 |
| Meta | SF Pro | 12.5–14pt | 400/500 | 0 | Pages, sizes, dates |
| Paper | SF Pro | 8.2 / 5.2pt | 700 / 400 | 0 | Document title and clauses on the sheet |

Principles: weight does the work, not caps — sentence case everywhere except the title printed on the paper itself. Every number uses `.monospacedDigit()`. A headline never has more than one gold phrase.

## 4. Component & Surface Craft

- **Stage panel**: 36pt continuous radius on covers (30–32pt as an in-app card). Layers bottom-up: radial cobalt, ray canvas, black fade (starts at 30–62% of height depending on content), content. No border, no shadow — the black around it is the frame.
- **Paper sheet**: white, 3pt radius, 16pt padding at unit scale; centred bold title, intro paragraph, numbered clauses with bold heads, two signature rules at the foot, one drawn in Stage Deep ink. A gold 38% wash marks the clause in focus.
- **Scan brackets**: four 26pt corner strokes, 8pt corner radius, 3pt gold, 14pt outside the sheet.
- **Floating chip**: capsule 34–42pt tall, Stage Hot or Navy fill, white 600 label, white-25% hairline, straddling the paper edge.
- **White pill**: full capsule, 66pt (58pt in action bars), label centred, chevron inset 24pt from the right. Pressed: scale 0.98, 92% opacity.
- **Document row**: 84pt tall, Surface, 24pt radius; a 44×58 mini-paper tilted −2°, title + two meta lines, trailing tag capsule.
- **Dock**: floating capsule, 66pt, Raised, hairline, 20pt side margins; four tabs (icons in a fixed 24pt slot so labels share one baseline) around a 62pt white scan button lifted 12pt with a cobalt glow (`r18 / y6`). Active tab is gold.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt for cards, 24pt for titles and the cover stage.
- In-app: title → 20pt → stage card → 22–24pt → section → 10pt row gap. Tiles sit 12pt apart.

## 6. Data, Media & Interactive States

- **Daily bars**: capsule bars on the stage, white 78%, 4pt gaps, full-month density (30 bars); the peak day alone is gold and is named in gold in the axis row.
- **Delta badge**: gold capsule, 26pt, navy text with an up-right arrow. Declines use a Raised capsule with Secondary text — never red.
- **Ring**: 9pt round-cap stroke, angular Stage Deep → Stage Hot gradient over a Raised track; bold numeral centred with a tertiary unit.
- **Page strip**: 34×44 mini-papers; current page full opacity with a 2pt gold ring and gold numeral, others 50%.

## 7. Do's & Don'ts

**Do**
- Let the stage fade to black and put the headline in that darkness.
- Keep paper truly white, truly rectangular, and legible — it is the hero image.
- Colour exactly one phrase gold in each headline, and one datum gold in each chart.
- Use the white pill once per screen for the action that matters.

**Don't**
- Don't tint the canvas or add a second saturated hue; cobalt and gold are the whole palette.
- Don't fill buttons with gold or cobalt — the primary is white, secondaries are Raised circles.
- Don't outline the stage or give it a drop shadow.
- Don't use red/green status colours, all-caps eyebrows, or system grouped lists.
