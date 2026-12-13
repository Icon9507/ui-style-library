---
version: alpha
name: Pomelo Supper
description: "A bright, friendly recipe-keeper style for iOS: a pure white canvas, a geometric sans in near-black, white hairline cards with a feather-soft shadow, and one sunset gradient (coral to rose to orchid) reserved for the thing you should tap or the thing that is chosen. Food is drawn as round top-down plates on pastel tiles. Everything is a capsule or a generous rounded rectangle."
colors:
  primary: "#1D1D1F"
  accent: "#F2649A"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    well: "#F3F3F5"
    track: "#EBEBEE"
    hairline: "#E7E7EB"
    ink: "#1D1D1F"
    text: "#3A3A3D"
    secondary: "#76767C"
    tertiary: "#A9A9B0"
    sunset-start: "#FF5C5F"
    sunset-mid: "#F2649A"
    sunset-end: "#D97CE2"
    tint-blush: "#FFF0F1"
    tint-lilac: "#F8EEFB"
    tint-butter: "#FFF4DC"
    tint-mint: "#E9F5E6"
    tint-sky: "#E8F1FB"
    sun: "#FFB13B"
  dark:
    canvas: "#121214"
    surface: "#1C1C1F"
    well: "#26262A"
    track: "#2E2E33"
    hairline: "#34343A"
    ink: "#F5F5F7"
    text: "#DCDCE0"
    secondary: "#9A9AA1"
    tertiary: "#6A6A71"
    sunset-start: "#FF6B6E"
    sunset-mid: "#F472A4"
    sunset-end: "#DE8AE6"
    tint-blush: "#3A2226"
    tint-lilac: "#33263A"
    tint-butter: "#3A3220"
    tint-mint: "#22331F"
    tint-sky: "#1F2C3A"
    sun: "#FFC05C"
typography:
  display: { fontFamily: Avenir Next, fontSize: 30px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.4px }
  title: { fontFamily: Avenir Next, fontSize: 27px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.4px }
  figure: { fontFamily: Avenir Next, fontSize: 30px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.4px }
  section: { fontFamily: Avenir Next, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: Avenir Next, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: Avenir Next, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: Avenir Next, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: Avenir Next, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 18px
  card: 24px
  hero: 28px
  sheet: 34px
  pill: 9999px
  glyph: 9999px
spacing:
  margin: 22px
  card-padding: 20px
  card-gap: 12px
  section-gap: 26px
  cta-height: 58px
  tab-height: 66px
---

# Design System: Pomelo Supper (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Pomelo Supper is a recipe keeper that behaves like a cheerful friend who asks one simple question at a time. The canvas is **pure white** from edge to edge, with no tinted background and no grouped grey. Objects on it are almost weightless: white cards separated from the white page by a 1pt cool hairline (`#E7E7EB`) and a wide, faint shadow, so they read as paper resting on paper.

Against that quiet, a single **sunset gradient** runs coral `#FF5C5F` → rose `#F2649A` → orchid `#D97CE2`, always left to right (or top-left to bottom-right on large blocks). It appears only where a decision lives: the full-width capsule call to action, the option the user has chosen, the "tonight's idea" hero, today's bar in a chart. Because it is used so sparingly, it never needs an outline or a label to say "this one".

Type is one geometric sans (Avenir Next) in near-black `#1D1D1F`: demi-bold headlines with a calm grey sentence underneath. Shapes are all soft capsules, circles and 18–28pt rounded rectangles. Food is never photographed; each dish is a **top-down round plate** of flat circles on a pastel tile, so the gradient stays the loudest colour.

**Key Characteristics:**
- One sunset gradient `#FF5C5F → #F2649A → #D97CE2`, reserved for primary action and selected state
- Option cards 76pt tall, 22pt radius: icon disc left, title + detail, radio right; selected card fills with the gradient and its text turns white
- Round plate illustrations on pastel tiles (blush, butter, lilac, mint, sky)

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#1D1D1F`: headlines, row titles, progress fill, the selected filter chip, step numbers, non-highlight chart bars.
- **Secondary** `#76767C`: supporting sentences, sources, units.
- **Tertiary** `#A9A9B0`: footnotes, unselected tab items, axis labels, placeholder text.

### Surfaces
- **Canvas / Surface** `#FFFFFF`: page and cards share the same white; separation comes from hairline + shadow.
- **Well** `#F3F3F5`: search field, back button, segmented control track, meta tiles, bar tracks.
- **Hairline** `#E7E7EB`: 1pt card borders, radio rings, row separators.

### Sunset gradient
- Stops: `#FF5C5F` (0%) → `#F2649A` (50%) → `#D97CE2` (100%).
- Horizontal on capsules and option cards; diagonal on hero cards and icon fills; vertical (orchid on top) on the highlighted chart bar.
- Text on the gradient is always white; inner chips on it are `white 22%`; the action on it is a solid white capsule with ink text.

### Pastel tints (content only)
- Blush `#FFF0F1`, lilac `#F8EEFB`, butter `#FFF4DC`, mint `#E9F5E6`, sky `#E8F1FB`: backgrounds for 78pt dish tiles and icon discs. Tag text on blush uses coral `#FF5C5F`. Sun `#FFB13B` is for time-of-day glyphs and rating stars only.

Contrast: Ink on Canvas 16.8:1; Secondary on Canvas 4.6:1; white on the gradient's coral stop 3.1:1, so text on it is demi-bold and at least 12.5pt, with key labels at 17pt and above.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | Avenir Next | 27–30pt | 600 | −0.4 | Onboarding question (centred), screen and recipe titles |
| Figure | Avenir Next | 27–30pt | 600 | −0.4 | Stat numerals; unit at 14pt 500 secondary |
| Hero Title | Avenir Next | 23pt | 600 | −0.3 | White text on gradient cards |
| Section | Avenir Next | 20–21pt | 600 | 0 | "Saved lately", "Ingredients", "Method" |
| Row Title | Avenir Next | 16.5–17pt | 600 | 0 | Option and recipe rows |
| Button | Avenir Next | 17pt | 600 | 0 | Capsule CTA |
| Lead / Body | Avenir Next | 16.5 / 14.5pt | 400 | 0 | Sentence under a headline; method copy |
| Meta | Avenir Next | 13–14pt | 500 | 0 | Sources, captions |
| Chip / Tab | Avenir Next | 12.5 / 11pt | 600 | 0 | Tags, inline pills, tab labels |

Principles: sentence case everywhere, no all-caps eyebrows; 600 for anything named, 500 for anything describing. The wordmark is lowercase and gradient-filled.

## 4. Component & Surface Craft

- **Sunset CTA**: full-width capsule, 58pt tall, horizontal gradient, white 17pt 600 label, optional 15pt glyph, rose glow shadow. One per screen, pinned to the bottom.
- **Option card**: 76pt tall, 22pt continuous radius, 18pt horizontal padding. 44pt icon disc (butter; white when selected) → title 17pt 600 + detail 13.5pt 500 → 26pt radio. Selected: gradient fill, white text, white radio disc with a rose check.
- **Card**: white, 24–26pt radius, 1pt hairline, soft shadow, 16–20pt padding.
- **Hero card**: 246pt tall, 28pt radius, diagonal gradient, a 26pt `white 16%` ring as decoration, plate overflowing the right edge, white capsule action at the bottom-left.
- **Plate**: white disc with soft shadow → faint inner rim at 78% → food base at 58–64% → 6–8 flat circular toppings → short white arc highlight top-left.
- **Tab capsule**: floating, 22pt side margins, 66pt tall, white, hairline, shadow `black 10% / r22 / y10`, 4 items.
- **Detail sheet**: white panel with 34pt top corners overlapping a 400pt blush hero by 30pt; 40×5pt grabber.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; card gap 12–14pt; section gap 26pt.
- Bottom content inset ≥ 120pt behind the tab capsule; the detail CTA bar fades in with a 28pt white gradient.
- At most one gradient block plus one gradient control visible per screen.

## 6. Data, Media & Interactive States

- **Goal ring**: 11pt white stroke on a `white 26%` track, round cap, drawn on the gradient card; bold numeral with "of 5" beneath.
- **Bars**: 22pt-wide capsules on 112pt well-grey tracks; past days ink, today vertical gradient with its value in coral; empty days show track only.
- **Checklist**: owned items get a 26pt gradient check disc and secondary text; missing items get a hairline ring and ink text, so what still needs buying stands out.
- **Selected**: gradient for the primary choice; ink fill for filters, weekdays and steppers.

## 7. Do's & Don'ts

**Do**
- Keep the page white and let hairline + shadow separate the cards.
- Spend the gradient on one action and one selection per screen.
- Draw food as flat round plates on pastel tiles.

**Don't**
- Don't tint the canvas, add grouped-list grey, or use system `List`/`Form` chrome.
- Don't reverse or recolour the gradient, and don't put body-size regular text on it.
- Don't add a second accent hue; warmth beyond the gradient comes only from the small sun glyphs.
