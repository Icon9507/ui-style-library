---
version: alpha
name: Iris Rungs
description: "A bright, confident spaced-repetition study style: warm paper canvas, white hairline cards with very large radii, SF Rounded numerals and headlines, one saturated iris-blue hero surface, and an acid-lime accent reserved for 'now'. Memory strength is always drawn the same way — five ascending rungs that fill as a word climbs from New to Mastered. Grading uses four soft-tinted keys with the next interval printed on each."
colors:
  primary: "#5546FF"
  accent: "#D4F53C"
  light:
    canvas: "#F5F4EF"
    surface: "#FFFFFF"
    well: "#ECEAE3"
    hairline: "#E4E2DA"
    ink: "#16171D"
    secondary: "#5E606B"
    tertiary: "#9A9CA6"
    iris: "#5546FF"
    iris-deep: "#3A2BD9"
    iris-soft: "#E9E7FF"
    lime: "#D4F53C"
    lime-ink: "#2B3A00"
    again: "#FFE7E2"
    again-ink: "#B8301D"
    hard: "#FDF0D3"
    hard-ink: "#855600"
    easy: "#DDF5EA"
    easy-ink: "#0B7A52"
    amber: "#F2A31B"
  dark:
    canvas: "#101116"
    surface: "#1B1C23"
    well: "#262730"
    hairline: "#30313B"
    ink: "#F4F3EE"
    secondary: "#A9ABB6"
    tertiary: "#6E707B"
    iris: "#7A6EFF"
    iris-deep: "#5546FF"
    iris-soft: "#25224D"
    lime: "#D4F53C"
    lime-ink: "#2B3A00"
    again: "#43201B"
    again-ink: "#FF9C8D"
    hard: "#3D3013"
    hard-ink: "#F6C767"
    easy: "#143527"
    easy-ink: "#6FDDB0"
    amber: "#F2A31B"
typography:
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 88px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -3px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 68px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2px }
  tile-figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  term: { fontFamily: SF Pro / Hiragino Sans, fontSize: 74px, fontWeight: 800, lineHeight: 1.05 }
  reading: { fontFamily: Hiragino Sans, fontSize: 19px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 5px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.1 }
  answer: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 700, lineHeight: 1.15 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.6px }
rounded:
  rung: 2px
  tile-glyph: 16px
  inset: 20px
  row: 24px
  tile: 26px
  card: 30px
  hero: 34px
  flashcard: 36px
  pill: 9999px
spacing:
  margin: 18px
  card-padding: 20px
  hero-padding: 22px
  card-gap: 12px
  row-gap: 10px
  section-gap: 26px
  button-height: 58px
  grade-height: 70px
  tab-height: 62px
---

# Design System: Iris Rungs (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed default.

## 1. Visual Theme & Atmosphere

Iris Rungs is a daily study app that feels like a well-lit desk rather than a game. The canvas is a warm paper off-white (`#F5F4EF`); on it sit soft white cards with a 1pt hairline and very generous continuous corners (24–36pt). Almost everything is quiet — until the one thing you came to do. That thing is always **iris blue** (`#5546FF`): the "Due today" hero, the Good key, the progress line. And whatever is happening *right now* — today, the current rung, the streak, the start button — is **acid lime** (`#D4F53C`) with dark olive ink.

The signature mark is **the rungs**: five small bars of ascending height, filled left to right as a word moves New → Learning → Young → Mature → Mastered. It appears at 12pt next to a deck, at 16pt on a flashcard, as row icons in the memory ladder, and blown up into a six-step staircase on the word page where each step carries its interval (1d, 3d, 7d, 16d, 35d, 90d). Spaced repetition stops being an invisible algorithm and becomes a staircase you can see yourself climbing.

Type is friendly but disciplined: **SF Pro Rounded, bold to heavy**, for numbers, titles and buttons; plain **SF Pro** for explanation; the target language is set huge and heavy in the system CJK face with its reading in iris above it.

**Key Characteristics:**
- Warm paper canvas `#F5F4EF`; white cards, 1pt `#E4E2DA` hairline, no shadow except hero and flashcard
- One iris gradient hero per screen at most (`#5546FF → #3A2BD9`), with a ghost 230pt glyph at 7% white
- Lime `#D4F53C` + `#2B3A00` ink means "now": start CTA, streak, today, current rung
- Five-rung memory mark everywhere a card's strength is mentioned
- Huge rounded numerals (44–88pt, weight 800, tight tracking) carry each card
- Four grade keys with soft tints; the recommended one is solid iris
- Floating white tab capsule; the selected tab expands into an ink pill with its label
- Solid ink (`#16171D`) is the secondary "strong" surface: done-day dots, known-words tile, progress fill

## 2. Color Palette & Roles

### Ink & surfaces
- **Ink** `#16171D`: titles, numerals, the term, selected tab pill, completed-day dots, primary button on detail.
- **Secondary** `#5E606B`: explanations, translations, chip labels.
- **Tertiary** `#9A9CA6`: dates, axis labels, units, unselected tabs. Never interactive text.
- **Canvas** `#F5F4EF`: page background; also inset wells inside white cards (example sentence, due badge, bar tracks).
- **Surface** `#FFFFFF`: cards, circular icon buttons, tab capsule.
- **Well** `#ECEAE3`: neutral chips, empty rungs, progress track.

### Brand pair
- **Iris** `#5546FF` / deep `#3A2BD9` / soft `#E9E7FF`: the action and the data colour. Soft iris backs stage chips and future bars.
- **Lime** `#D4F53C` with **Lime Ink** `#2B3A00`: only for present-tense elements. Never used for text on white.

### Grade semantics (session only, plus matching chips)
- Again `#FFE7E2` / `#B8301D` · Hard `#FDF0D3` / `#855600` · Good = solid Iris / white · Easy `#DDF5EA` / `#0B7A52`.
- Amber `#F2A31B` marks a single peak bar in forecasts.

Contrast: Ink on Canvas 16.4:1; Secondary on Surface 6.3:1; white on Iris 5.6:1; Lime Ink on Lime 10.9:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero figure | SF Rounded | 88pt | 800 | −3 | Cards due today |
| Figure | SF Rounded | 68pt | 800 | −2 | Recall rate |
| Tile figure | SF Rounded | 44pt | 800 | −1 | Streak, words known |
| Term | System CJK | 74 / 62pt | 800 | 0 | The word on a card / word page |
| Reading | System CJK | 19 / 17pt | 600 | +5 | Kana above the term, iris |
| Title | SF Rounded | 30pt | 700 | 0 | Screen title, greeting |
| Answer | SF Rounded | 26 / 22pt | 700 | 0 | Meaning |
| Card title | SF Rounded | 19pt | 700 | 0 | Card headings |
| Button | SF Rounded | 18pt | 700 | 0 | Capsule CTAs, grade labels 17pt |
| Body | SF Pro | 14.5pt | 400 | 0 | Translations, descriptions |
| Meta | SF Pro | 13.5pt | 500 | 0 | Subtitles, dates |
| Chip | SF Pro | 12.5pt | 600 | 0 | Capsule tags |
| Eyebrow | SF Pro | 10.5pt | 700 | +1.6 | Only the "ANSWER" divider |

Principles: rounded for anything you count or tap, plain sans for anything you read. Units sit beside figures at roughly a quarter of the figure size. Sentence case throughout; the single all-caps eyebrow is the answer divider.

## 4. Component & Surface Craft

- **Due hero**: iris gradient, 34pt radius, 22pt padding, shadow `iris 28% / r24 / y14`. Label row, 88pt count with "cards / about 9 min", an 8pt three-part mix bar (white review · lime learning · 32% white new) with dot legend, then a 58pt lime capsule CTA plus a 58pt translucent circular options button.
- **Flashcard**: white, 36pt radius, 20pt padding, shadow `ink 6% / r20 / y10`. Two ghost cards behind (inset 15/30pt, offset 11/22pt, 80%/55% white). Header: rungs + stage text, iris-soft speaker button. Centre: reading, term, syllables. Dotted divider with eyebrow, then the answer, chips, and an example sentence in a canvas inset (20pt radius) with the term tinted iris.
- **Grade keys**: four equal keys, 70pt tall, 24pt radius, 8pt gap; label 17pt bold over next interval 13pt at 72% opacity. Good is solid iris with a soft iris glow.
- **Deck row**: white, 24pt radius, 14pt padding; 52pt tinted glyph tile (16pt radius), title, 12pt rungs + subtitle, and a 46×50 canvas badge with due count.
- **Week strip**: seven 34pt dots — ink with white check (done), iris-soft with snowflake (freeze), lime with an ink outer ring (today).
- **Circle buttons**: 44pt white circles with hairline; 56pt solid iris for primary audio.
- **Chips**: 26pt capsules, well fill by default; tinted pairs for stage and topic.
- **Tab capsule**: floating, 28pt side margins, 6pt inner padding, 50pt items; selected item is an ink pill with icon + label, others icon-only in tertiary. Shadow `ink 10% / r24 / y10`. It sits on a canvas fade (transparent → canvas over the 30pt above the capsule, solid down through the home-indicator area) so scrolled content dissolves instead of peeking out around the capsule.
- **Sticky action bar** (detail): 58pt ink capsule + 58pt white circular secondary, over a canvas fade.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; text that sits directly on canvas is inset a further 4pt to align with card corners optically.
- Card padding 20pt (hero 22pt, rows 14–16pt); cards stack with a 12pt gap; a new section heading gets 26pt above and 12pt below.
- One hero per screen, always first under the header; supporting tiles come in pairs of equal width (132pt tall).
- The session screen has no tab bar and no scroll: chrome, card, grade keys fill the viewport, with the card taking all spare height.
- Scrolling screens keep ≥120pt bottom inset for the floating tab capsule.

## 6. Data, Media & Interactive States

- **Rungs**: 5 bars, width 3–4pt, gap 60% of width, heights 36% → 100% of the mark; filled iris, empty well. On dark surfaces: white / 20% white.
- **Interval ladder** (word page): six columns rising 17pt per step from 36pt, 13pt radius. Passed = iris with white check; current = lime with an ink dot; future = 1.5pt dashed tertiary outline. Interval label below in rounded 14pt heavy, date in 10.5pt tertiary.
- **Forecast bars**: 14 columns, 7pt radius, 6pt gap; today solid iris, the peak amber, others iris-soft; weekday initials beneath, today's in ink heavy.
- **Sparkline**: 3pt iris stroke, round joins, 18% → 0% iris fill, last point a white dot with 3.5pt iris ring.
- **Stage bars**: 10pt capsules on canvas tracks; iris opacity steps up 18% per stage.
- **Heatmap**: 16×7 squares, 5pt radius, 4pt gap; canvas → iris at 20/45/75/100%.
- **Deltas**: green-ink text in an easy-tint capsule with an up-right arrow; no red for declines — use amber.
- **Pressed**: scale 0.97 and 8% darker; grade keys flash their ink colour at 12%.
- **Progress**: 6pt ink capsule on well track, with "14 of 42" above in rounded.

## 7. Do's & Don'ts

**Do**
- Show the rungs wherever a word or deck's strength is implied — it is the product's vocabulary.
- Print the next interval on every grade key; the user should always see the consequence of a tap.
- Keep lime for the present moment and iris for the action; let everything else stay paper, white and ink.
- Let one enormous rounded numeral lead each card.

**Don't**
- Don't use more than one iris-filled surface per screen, or lime as a text colour on white.
- Don't use mascots, confetti, XP gems or cartoon illustration — warmth comes from colour, radius and type.
- Don't use red for anything except the Again key.
- Don't drop below 24pt radius on cards or add heavy shadows; hairlines carry the structure.
- Don't use system `List`/`Form` styling or a standard navigation bar.
