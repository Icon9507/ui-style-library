---
version: alpha
name: Peach Cumulus
description: "A tender storybook-sky iOS style for health companions: a cobalt-to-peach sunrise sky melts into warm cream, soft cumulus clouds drift across it, type is heavy SF Rounded, content sits on pillowy white cards, and one clay-orange capsule carries the main action. Feelings are logged as weather."
colors:
  primary: "#D9603A"
  accent: "#5C9CEB"
  light:
    sky-deep: "#2C6BD6"
    sky: "#5C9CEB"
    sky-pale: "#A9CFF5"
    sky-wash: "#E6F1FC"
    peach: "#F9C9AC"
    blush: "#F4A99C"
    peach-wash: "#FDECE1"
    canvas: "#FBF8F4"
    surface: "#FFFFFF"
    clay: "#D9603A"
    clay-deep: "#B94A28"
    ink: "#1D2233"
    text: "#3A4054"
    secondary: "#767C90"
    tertiary: "#AAAFBF"
    hairline: "#ECE7E0"
    star: "#F8C43A"
    leaf: "#5FB58A"
    leaf-wash: "#E1F3E9"
    storm: "#6C6FA8"
  dark:
    sky-deep: "#0F1F4A"
    sky: "#274E96"
    sky-pale: "#4D6FA8"
    sky-wash: "#1E2A44"
    peach: "#B9796A"
    blush: "#A8625F"
    peach-wash: "#3A2620"
    canvas: "#12141C"
    surface: "#1C1F2A"
    clay: "#E87650"
    clay-deep: "#C95A36"
    ink: "#F4F1EC"
    text: "#D5D8E2"
    secondary: "#9499AB"
    tertiary: "#636879"
    hairline: "#2A2E3B"
    star: "#F8C43A"
    leaf: "#6FC79B"
    leaf-wash: "#1D3229"
    storm: "#9A9DD6"
typography:
  hero: { fontFamily: SF Pro Rounded, fontSize: 41px, fontWeight: 800, lineHeight: 1.08, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.7px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  card: 32px
  row-card: 26px
  mood-cell: 20px
  bar: 12px
  button: 9999px
  chip: 9999px
  tab: 9999px
spacing:
  margin: 20px
  cover-margin: 26px
  card-padding: 20px
  row-padding: 14px
  card-gap: 14px
  section-gap: 28px
  button-height: 62px
  tab-height: 64px
---

# Design System: Peach Cumulus (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is **Pip**, a gentle companion for people living with flare-prone chronic conditions.

## 1. Visual Theme & Atmosphere

Peach Cumulus looks like the first ten minutes after sunrise from a window seat. Every screen starts under a **cobalt sky** (`#2C6BD6`) that lightens through cornflower and powder blue, warms into **peach** (`#F9C9AC`) at the horizon, and dissolves into a cream canvas (`#FBF8F4`). There is no nav bar and no hard edge between header and content — the sky runs out and the cards begin.

Soft **cumulus clouds** (three ellipses on a rounded base, white-to-peach) drift at 30–75% opacity and never sit behind white titles or chips. On the cover a white cloud bank bleeds past both margins, its underside fading into the horizon glow, and the mascot peeks over it with clear air between the headline and its sprout: Pip, a glossy apricot "sun-bun" with a two-leaf sprout, rosy cheeks and small paws.

The emotional rule is **weather, not grades**: a hard day is "Stormy", a calendar is a "sky". Numbers exist, but always beside a soft word.

**Key Characteristics:**
- Five-stop vertical sky gradient cobalt → cornflower → powder → peach → cream, from the very top edge
- Heavy SF Rounded everywhere: white 36–41pt titles on the sky, navy ink on cream
- White cards, 26–32pt continuous radius, no border, blue-tinted shadow `#284A86 9% / r18 / y8`
- One clay-orange capsule (`#D9603A`, 62pt tall, clay glow) per screen for the main action
- Floating white tab capsule; the selected tab expands into a clay pill with its label

## 2. Color Palette & Roles

- **Sky Deep** `#2C6BD6` / **Sky** `#5C9CEB` / **Sky Pale** `#A9CFF5` — the gradient; Sky also colours energy segments and rest icons, Sky Pale the secondary chart series.
- **Sky Wash** `#E6F1FC` — tinted panels (companion note, sleep tile), empty segments.
- **Peach** `#F9C9AC`, **Blush** `#F4A99C` — horizon glow and cloud undersides. **Peach Wash** `#FDECE1` — flare bands, symptom chips.
- **Canvas** `#FBF8F4` — everything below the horizon, plus inset wells. **Surface** `#FFFFFF` — cards, tab capsule, chips on the sky.
- **Ink** `#1D2233` titles and figures; **Text** `#3A4054` body; **Secondary** `#767C90` captions; **Tertiary** `#AAAFBF` axes and timestamps; **Hairline** `#ECE7E0` inset separators and dashed gridlines.
- **Clay** `#D9603A` — primary capsule (gradient from `#E4714A`), selected tab and mood cell, pain line, flare days. It means "this is the thing" or "this hurt"; never decoration.
- **Leaf** `#5FB58A` on `#E1F3E9` — medication taken. **Storm** `#6C6FA8` on `#ECECF8` — pressure and environment heads-ups. **Star** `#F8C43A` — rating stars and sun glyphs only.

Contrast: white on Sky Deep 4.9:1; Ink on Canvas 15.2:1; white on Clay 3.9:1 (≥20pt bold labels only). White text never sits lower than the powder-blue band.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Hero | SF Pro Rounded | 41pt | 800 | Cover promise, 3 centred white lines |
| Title | SF Pro Rounded | 36–40pt | 800 | Greeting / entry name on the sky |
| Figure | SF Pro Rounded | 38–46pt | 800 | Severity, spoons left, proof count |
| Card Title | SF Pro Rounded | 19–20pt | 700 | Card and section heads |
| Button | SF Pro Rounded | 20pt | 700 | Clay capsule label |
| Body | SF Pro Rounded | 15.5pt | 500 | Companion notes, +3 line spacing |
| Meta | SF Pro Rounded | 12–14pt | 500–600 | Captions, dates, axes |

One rounded family, nothing lighter than 500; large sizes track −0.6 to −0.8. Insight headlines are plain findings ("Pain follows short nights"). Times use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Soft card**: white, 32pt radius (26pt for rows), 20pt padding (14pt rows), no stroke, shadow `#284A86 9% / r18 / y8`.
- **Clay capsule**: full width, 62pt, gradient `#E4714A` → `#D9603A`, white 20pt bold label, shadow `clay 35% / r14 / y8`. On detail it is pinned above a canvas fade.
- **Glass control**: 42pt circle or 30–36pt capsule, white 24% fill, 1pt white 40% ring, white glyph; sky only. The selected range chip is solid white with Sky Deep text.
- **Mood cell**: 54pt well, 20pt radius, Canvas fill, tinted weather glyph; selected = Clay fill, white glyph, clay caption.
- **Companion note**: Sky Wash panel, 28pt radius, no shadow; mascot badge, "Pip noticed" in Sky Deep, then body copy.
- **Tab capsule**: floating, 28pt side margins, white, shadow `#284A86 16% / r22 / y10`; four glyphs, selected is a 48pt Clay pill with icon + full label (never truncated); content fades into Canvas beneath the capsule.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (26pt on the cover); card gap 14pt; section gap 28pt.
- The sky fills the top 320–400pt on inner screens and ~66% of the cover. The first card must overlap the peach band so cards appear to rise out of the clouds.
- Scroll content reserves 120–130pt at the bottom for the tab capsule or pinned action.

## 6. Data, Media & Interactive States

- **Line chart**: pain is a 3.5pt Clay smooth curve with a Clay 26% → 0% area; sleep is a dotted Sky Pale line behind it; flare periods are a Peach Wash rounded band. Dashed Hairline grid; white-ringed Clay dots on the peak and today.
- **Month sky**: 7-column grid of 30pt circles — Sky Wash + sun (brighter), Sky Pale + white cloud (cloudy), solid Clay + white bolt (flare), dashed ring (not logged).
- **Severity slider**: 14pt track, Sky Pale → Peach → Clay; 30pt white thumb with a 12pt Clay core. End labels are words ("Barely there" / "Stops me").
- **States**: pressed capsules scale to 0.97; disabled Clay drops to 40% with no glow; empty views show one cloud, the badge and a line of secondary copy.

## 7. Do's & Don'ts

**Do**
- Start every screen under the sky and let it melt into cream.
- Keep type rounded and heavy; white on blue, navy on cream.
- Describe how a day felt with weather words and glyphs, number beside them.
- Reserve Clay for the one main action and for pain/flare data.

**Don't**
- Don't put white text on the peach band or on cream.
- Don't add borders or grey shadows to cards.
- Don't use red/green for good and bad: flare is Clay, calm is Sky, taken is Leaf.
- Don't use system `List`/`Form` styles, large nav bars, or thin weights.
