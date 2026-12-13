---
version: alpha
name: Lemon Primer
description: "A Bauhaus-primary iOS style: crisp white paper, one huge lemon-yellow organic blob flooding the top of the screen behind a heavy black greeting, partial royal-blue and red circles cropped by the screen edges, and bold black list titles led by small solid primary blobs that colour-code ownership. No borders, no shadows, no cards — shape and colour only."
colors:
  lemon: "#FFE500"
  royal: "#1F4FD8"
  signal-red: "#E2231A"
  light:
    paper: "#FFFFFF"
    mist: "#F1F1F1"
    hairline: "#E6E6E6"
    ink: "#111111"
    text: "#1C1C1C"
    secondary: "#7C7C7C"
    tertiary: "#ABABAB"
  dark:
    paper: "#0E0E0E"
    mist: "#1C1C1C"
    hairline: "#2A2A2A"
    ink: "#FAFAFA"
    text: "#EDEDED"
    secondary: "#9A9A9A"
    tertiary: "#5E5E5E"
typography:
  hero-greeting: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 800, lineHeight: 1.04, letterSpacing: -1.2px }
  hero-figure: { fontFamily: SF Pro, fontSize: 96px, fontWeight: 900, lineHeight: 0.95, letterSpacing: -4px }
  detail-title: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1px }
  section-head: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.4px }
  day-head: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.3px }
  item-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  item-meta: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.3 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.45 }
  pill: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
rounded:
  none: 0px
  bar: 4px
  pill: 9999px
  full: 9999px
spacing:
  margin: 28px
  dot-column: 34px
  row-gap: 22px
  section-gap: 36px
  hero-top: 72px
---

# Design System: Lemon Primer (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Everything describes the *style*; example screens are illustrations.

## 1. Visual Theme & Atmosphere

Lemon Primer is a primer sheet from an art-school foundation course: white paper, three primaries, black type. The screen is pure white (`#FFFFFF`). Across the top, a single enormous **lemon blob** (`#FFE500`) floods in from behind the status bar — an organic, egg-like shape whose lower edge curves down to roughly 40–45% of the screen height on a hero screen and whose right side is cut by the frame. A heavy black greeting sits *on* the yellow, left-aligned at the 28pt margin.

Further down, partial **royal-blue** (`#1F4FD8`) and **signal-red** (`#E2231A`) circles bleed off the left or right edges — only a third to a half of each shape is visible. They are never decoration in the middle of content; they live in the margins, cropped by the glass of the phone, making the whole screen feel like a window onto a larger poster.

Content is a simple list: a small solid primary blob (14–16pt), then a bold black title and a grey meta line beneath it. The blob's colour says *whose* item it is. There are no cards, no borders, no shadows, no gradients and no translucent materials — only flat shape and flat colour.

**Key Characteristics:**
- Pure white paper; one huge lemon blob flooding the top of hero screens, cropped by the top and one side edge
- Heavy (800–900) black SF Pro display type: tight, confident, with a full stop at the end of greetings ("Good morning, Ana.")
- Partial blue / red circles cropped off the screen edges — oversized shapes cut by the frame is THE signature
- Small solid organic dots (not perfect circles) lead every list item and encode ownership
- Grey secondary text (`#7C7C7C`); red meta text only for "due soon"
- Circular avatars with a thin white ring, sitting on the yellow
- Zero borders, zero shadows, zero cards, zero blur

## 2. Color Palette & Roles

### Primaries (shape colours — owners, blobs, chart caps)
- **Lemon** (`#FFE500`): the hero flood. Big shapes only, plus one owner colour. Never text, never thin lines (fails contrast on white).
- **Royal** (`#1F4FD8`): an owner colour; cropped edge circles; detail-screen flood when the item belongs to the blue owner.
- **Signal Red** (`#E2231A`): an owner colour; the primary floating "+" circle; the urgency colour for meta text ("Friday, 2pm" when due within 48h).

### Paper & Ink (Light)
- **Paper** `#FFFFFF` — the only background.
- **Mist** `#F1F1F1` — very rare neutral shape (unfilled bar track, empty dot in a streak). It is a shape, never a card.
- **Hairline** `#E6E6E6` — strike-through companion rules and chart baselines only.
- **Ink** `#111111` — titles, greeting, figures, pill fill, chart bars.
- **Secondary** `#7C7C7C` — meta lines, units, labels. **Tertiary** `#ABABAB` — done items, axis letters.

### Dark
Paper `#0E0E0E`, Ink `#FAFAFA`, Secondary `#9A9A9A`. The primaries keep their exact values; the pill inverts to white with black text.

### Accent discipline
- At most **three** big shapes per screen (one flood + up to two edge crops).
- A colour on a small dot means *owner*, never *status*. Status is expressed by strike-through and grey.
- Text on lemon is always Ink; text on royal or red is always white.

## 3. Typography & Hierarchy

One family: **SF Pro** (default design), leaning on its heaviest weights to mimic a geometric poster sans. No serif, no rounded, no mono.

| Role | Size | Weight | Colour | Tracking | Notes |
|------|------|--------|--------|----------|-------|
| Hero Greeting | 44pt | 800 Heavy | Ink | −1.2 | 2 lines, ends with a full stop, sits on the lemon blob |
| Hero Figure | 96pt | 900 Black | Ink | −4 | One per screen; "23" with a 22pt bold unit "done" |
| Detail Title | 40pt | 800 | Ink / White on blue | −1 | Item name on a flood |
| Section Head | 26pt | 800 | Ink | −0.4 | "Scheduled", "This week" |
| Day Head | 22pt | 800 | Ink | −0.3 | Feed day groups; trailing count 15pt 600 Tertiary |
| Item Title | 20pt | 700 | Ink | −0.2 | List rows |
| Item Meta | 16pt | 400 | Secondary (Red if urgent) | 0 | Under the title, 3pt gap |
| Body | 17pt | 400 | Text | 0 | Notes; line spacing +6 |
| Pill Label | 18pt | 700 | White on Ink | 0 | "Mark done" |
| Caption | 13pt | 600 | Secondary | +0.2 | Chart letters, legend |

Principles: sentence case; two voices only (heavy-black vs regular-grey); hierarchy by size and weight, never by colour; left-aligned everything except trailing counts.

## 4. Component & Surface Craft

- **Lemon Flood**: a custom closed curve (egg/teardrop), filled `#FFE500`, extending above the safe area and past one side edge. Its bottom curve must pass under the greeting with ≥ 24pt of yellow below the last text line.
- **Edge Crop Circle**: diameter 180–320pt, positioned so 30–55% is visible, always touching a screen edge. Never overlapping text — rows move in from the margin or the crop sits in a gap.
- **Owner Dot**: 15pt organic blob (a circle squashed ~8% with a slightly flattened side), solid primary, in a 34pt leading column, vertically centred on the title line.
- **Avatar**: 56pt circle, 3pt white ring, flat illustrated initials or face shape — on the flood top-right.
- **Pill Button**: Ink capsule, 58pt tall, white 18pt bold label, optional SF Symbol. One per screen. No shadow.
- **Floating Add**: a red circle ~112pt cropped by the bottom-right corner with a white 30pt bold "+" placed inside the visible quarter.
- **Tabs**: a floating Ink capsule (~58pt tall, 52pt per slot) holding four white SF Symbols (19pt semibold); inactive glyphs at 42% white, the current one full white with a 5pt lemon dot beneath. No blur, no shadow. It may sit off-centre to dodge an edge crop, and it may overlap a cropped shape — never text.
- **Done state**: title in Tertiary with a 2pt Ink-at-35% strike-through; dot becomes an outline ring of the same colour.

## 5. Layout, Spacing & Rhythm

- Screen margin **28pt** on both sides; list text starts at 62pt (28 + 34pt dot column).
- Hero top: greeting baseline ~150pt from top on cover; section head sits 36pt below the blob's lowest point.
- Rows: 22pt between items (title + meta), no dividers.
- Section gap 36pt; day groups 30pt.
- The poster rule: leave generous white — at least one area of 120pt+ pure white per screen, often where an edge crop lives.

## 6. Data, Media & Interactive States

- **Bubble cluster**: owner circles sized by task count (area-proportional), touching or slightly overlapping, cropped by an edge where it helps the composition. White heavy numeral inside each.
- **Bar chart**: black bars, 18pt wide, 4pt top radius, each capped with a 18pt primary circle sitting on top (cap colour = whoever did most that day). Day letters 13pt 600 Secondary beneath; baseline is a 1pt Hairline.
- **Streak row**: 14 dots, 12pt; filled Ink for done days, Mist for missed, today in Red.
- **Checklist**: dot bullets in owner colour; done rows grey with strike-through.
- **Empty state**: a single huge cropped lemon circle with one heavy line "All clear." and a grey sentence.
- **Pressed**: 0.6 opacity; selected chip = Ink capsule with white text.

## 7. Do's & Don'ts

**Do**
- Crop big shapes with the screen edges; let them run off-frame.
- Keep text black on yellow, white on blue/red.
- Use heavy weights for everything that matters and regular grey for the rest.
- End greetings and short headlines with a full stop.
- Keep dots slightly organic and solid.

**Don't**
- Don't add borders, shadows, cards, blur, glass, or gradients.
- Don't use the lemon for text or thin lines.
- Don't place a full, uncropped circle in the middle of the screen as decoration.
- Don't introduce any fourth hue (no green for success, no purple).
- Don't stack more than three large shapes on one screen.
- Don't centre-align lists or headings.
