---
version: alpha
name: Skyscape Quilt
description: "A contemplative iOS style: warm cream canvas, a bold bookish serif that asks one gentle question per screen, and a two-column quilt of painted scenic tiles — sky, leaf, starfield, dusk ridges — each carrying a centred white label. Every scene lives inside a rounded tile; the canvas itself never takes a picture. One teal capsule is the only action colour, and a candle-amber is reserved for the evergreen cover."
colors:
  primary: "#129488"
  accent: "#F2B45A"
  light:
    canvas: "#FAF9F3"
    surface: "#FFFFFF"
    well: "#EFEDE3"
    hairline: "#E2DFD4"
    ink: "#1D2321"
    secondary: "#5E6662"
    tertiary: "#9A9F99"
    teal: "#129488"
    teal-deep: "#0B766D"
    teal-mist: "#D8ECE8"
    candle: "#F2B45A"
  dark:
    canvas: "#121715"
    surface: "#1B2220"
    well: "#252D2A"
    hairline: "#2F3835"
    ink: "#F3F2EC"
    secondary: "#A4ABA6"
    tertiary: "#6E7672"
    teal: "#2DB5A7"
    teal-deep: "#7FD9CE"
    teal-mist: "#17403B"
    candle: "#F2B45A"
typography:
  display: { fontFamily: New York, fontSize: 33px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  figure: { fontFamily: New York, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: New York, fontSize: 28px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  question: { fontFamily: New York, fontSize: 25px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  section: { fontFamily: New York, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  verse: { fontFamily: New York Italic, fontSize: 18px, fontWeight: 400, lineHeight: 1.45, letterSpacing: 0px }
  tile-label: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  thumb: 11px
  tile: 14px
  card: 18px
  hero: 24px
  cover: 30px
  bar: 7px
  pill: 9999px
spacing:
  margin: 20px
  tile-gap: 12px
  tile-height: 92px
  card-padding: 18px
  section-gap: 24px
  pill-height: 54px
  icon-button: 40px
  tab-height: 52px
---

# Design System: Skyscape Quilt (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Havenwell**, a fictional scripture-meditation app.

## 1. Visual Theme & Atmosphere

Skyscape Quilt feels like a prayer book with postcards tucked between its pages. The page is a warm cream (`#FAF9F3`) that is never interrupted by a photograph; instead, every image is cut into a **rounded scenic tile** and laid on the page like a patch in a quilt. The tiles are small painted landscapes — sky, leaf, starfield, dusk ridges, sunrise field — drawn procedurally so they read as photographs softened into paint.

The signature move is **the quilt**: a strict two-column grid of 92pt tiles with a 12pt gutter, each holding a centred white semibold label over a 12% black veil. It turns a list of abstract intentions ("Quiet Anxiety", "Sleep Deeply") into places you could walk into. Selected tiles gain a 3pt teal ring and a white check coin; nothing else changes.

Above the quilt, **a bold serif asks a question** and a grey sans line answers it; below, **one teal capsule** (`#129488`) carries the single action. The cover enlarges one tile to nearly the whole screen — a dark evergreen bough strung with out-of-focus warm lights — the only place the candle-amber accent appears.

**Key Characteristics:**
- Cream canvas `#FAF9F3` everywhere; scenes exist only inside rounded tiles (14 / 18 / 24 / 30pt radii by size)
- Two-column quilt: 92pt tiles, 12pt gutter, centred white SF Pro 17 semibold label with a soft text shadow
- Bold New York serif for questions, titles and big figures; SF Pro for labels, data and chrome
- Exactly one action colour: teal `#129488` capsule, 54pt tall, white label
- Selection = 3pt teal ring + 22pt white coin with teal checkmark, top-right
- Evergreen-and-bokeh cover tile with a white arch wordmark and bottom-anchored serif headline
- White hairline data cards, no shadows; teal-mist chips for streaks and deltas, never red or green

## 2. Color Palette & Roles

### Ink & chrome
- **Ink** `#1D2321`: serif headlines, row titles, transport glyphs.
- **Secondary** `#5E6662`: sub-headlines, row values, guide credentials.
- **Tertiary** `#9A9F99`: timestamps, axis letters, unselected tabs, verse attribution.

### Surfaces
- **Canvas** `#FAF9F3` — the only screen background.
- **Surface** `#FFFFFF` — data cards and circular icon buttons, always with a 1pt hairline.
- **Well** `#EFEDE3` — empty bar, progress track, avatar disc.
- **Hairline** `#E2DFD4` — card borders, row separators, unplayed waveform.

### Action
- **Teal** `#129488` — primary pill, play/pause disc, selected ring, today's bar, played waveform, selected tab.
- **Teal Deep** `#0B766D` — text on Teal Mist.
- **Teal Mist** `#D8ECE8` — streak chip and delta chip backgrounds.
- **Candle** `#F2B45A` — cover eyebrow only; echoes the bokeh lights.

### Vista pigments (content only)
Sky `#3C7CC2→#B5D3EC`, Leaf `#0E3526→#1B5438`, Night `#171B36→#5A4868`, Dusk `#4A4470→#F2BE94`, Sunrise `#8FA1A6→#D9A230`, Streak `#0C566E→#1C7F96`, Olive `#59682C→#76853F`, Lavender `#3A2A68→#F0B9A6`, Evergreen `#0B1714→#13261F` with bokeh `#F7C66C`. These never colour text, buttons or chart marks.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | New York | 33pt | 700 | Cover headline, white on the evergreen tile |
| Figure | New York | 40–50pt | 700 | Streak count, weekly minutes |
| Title | New York | 28–32pt | 700 | Screen title, meditation title on hero |
| Question | New York | 25pt | 700 | The one question at the top of the feed |
| Section | New York | 19pt | 700 | "Choose by intention", "Where you've rested" |
| Verse | New York Italic | 18pt | 400 | Scripture quotation, line spacing +5 |
| Tile Label | SF Pro | 17pt | 600 | Centred white label on a scenic tile |
| Pill | SF Pro | 17pt | 600 | Capsule button |
| Body | SF Pro | 16pt | 400 | Sub-headline in Secondary |
| Meta | SF Pro | 13–15pt | 500 | Dates, durations, credentials |
| Caption / Tab | SF Pro | 11–12.5pt | 500 | Axis letters, bar values, tab labels |

Principles: serif is always bold and always Ink or white — never teal. Title Case on tile labels, sentence case everywhere else; no all-caps eyebrows. Numerals in sans rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Scenic tile**: Canvas vista → 12% black veil → centred label. 14pt continuous radius, 92pt tall, fills its column. Two-line labels are allowed and centre-aligned.
- **Featured tile**: 156pt tall, 18pt radius, bottom gradient (black 0→45%); bottom-left stack of meta / serif 22 title / reference; bottom-right 46pt white disc with a teal play glyph.
- **Hero tile** (detail): 328pt, 24pt radius, chip top-left, serif 32 title bottom-left.
- **Cover tile**: fills to the action area, 30pt radius; arch wordmark top, headline block and pager bottom.
- **Teal pill**: 54pt capsule, full width inside margins. The secondary action is a 36pt outlined capsule (1pt Ink 55%) beside a plain sentence.
- **Data card**: white, 18pt radius, 1pt hairline, 18pt padding; internal hairline divides chart from a three-up stat row.
- **Icon button**: 40pt white circle, 1pt hairline, 16pt semibold glyph.
- **Tab bar**: flat cream strip with a 1pt top hairline, four glyph + label items; selected is teal, others Tertiary. No capsule, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; tile gutter 12pt both ways; section gap 24pt; card padding 18pt.
- The quilt shows whole rows only — never a half-row peeking above the tab bar.
- Text inside tiles keeps a 16–24pt inset from tile edges.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 7pt continuous radius, max 84pt. Past days Teal 34%; today solid Teal; zero days a 6pt Well stub with an en dash. Value above each bar in caption, weekday letter below; today's letter bold Ink.
- **Streak dots**: 22pt circles on the lavender tile; completed = white fill with a Teal Deep check, missed = 1.5pt white outline; every dot carries its fixed-width day letter (all seven, never truncated).
- **Progress rows**: 44pt vista thumbnail, title + minutes, 5pt Teal capsule on a Well track.
- **Waveform**: 52 capsules, 3.5pt wide, 5–32pt tall; played Teal, unplayed Hairline; elapsed and total time in Tertiary beneath.
- **Transport**: 68pt Teal disc with white pause/play, flanked by 15-second skips in Ink.
- **Vistas**: drawn locally with gradients, blurred ellipses, sine ridgelines and radial bokeh. No bitmaps, no network.
- **Pressed**: tiles and pills scale to 0.98; no colour change.

## 7. Do's & Don'ts

**Do**
- Put every picture inside a rounded tile and let cream show around it.
- Keep tile labels short (1–3 words), white, centred, semibold.
- Use exactly one teal capsule per screen as the primary action.
- Give each intention its own vista and reuse that vista as its thumbnail in stats.

**Don't**
- Don't let imagery bleed full-screen or sit under the status bar.
- Don't tint serif text or use teal for body copy.
- Don't add shadows or glass to cards; hairlines only.
- Don't use red/green for trends or more than one accent besides teal.
