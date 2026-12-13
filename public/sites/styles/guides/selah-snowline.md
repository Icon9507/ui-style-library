---
version: alpha
name: Selah Snowline
description: "A bright, gentle devotional iOS style: pure white canvas, a painted alpine snowfield hero that is square on three corners and swoops into one huge bottom-right curve, geometric Avenir Next bold headlines, soft slate circular icon buttons, and a single pink-to-violet aurora gradient reserved for the primary pill, progress and the selected tab. A pink music button sits in the centre of a white, top-rounded tab bar."
colors:
  primary: "#B06BE6"
  accent: "#F57FA6"
  light:
    canvas: "#FFFFFF"
    wash: "#F6F5FA"
    wash-deep: "#ECEAF3"
    ink: "#15141A"
    text: "#3A3942"
    secondary: "#7C7B87"
    tertiary: "#ABAAB4"
    slate: "#9C9CA3"
    slate-on-photo: "#3C4658"
    pink: "#F57FA6"
    rose: "#EE5E97"
    violet: "#B06BE6"
    lilac: "#E9DCFA"
    blush: "#FDE6EE"
    sky-top: "#2F6FC0"
    sky-bottom: "#CFE3F6"
    snow-shade: "#8FB2E3"
  dark:
    canvas: "#121118"
    wash: "#1C1B24"
    wash-deep: "#282631"
    ink: "#F6F5FA"
    text: "#DDDBE6"
    secondary: "#9A98A6"
    tertiary: "#6A6876"
    slate: "#4A4A55"
    slate-on-photo: "#1F2531"
    pink: "#F78FB1"
    rose: "#F0709F"
    violet: "#BE84EE"
    lilac: "#3A2C52"
    blush: "#4A2636"
    sky-top: "#1B3F78"
    sky-bottom: "#7E9CC6"
    snow-shade: "#5F7FB4"
typography:
  hero: { fontFamily: Avenir Next, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  display: { fontFamily: Avenir Next, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  figure: { fontFamily: Avenir Next, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  verse: { fontFamily: Avenir Next, fontSize: 22px, fontWeight: 600, lineHeight: 1.38, letterSpacing: 0px }
  section: { fontFamily: Avenir Next, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 700, lineHeight: 1.25 }
  pill: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: Avenir Next, fontSize: 15px, fontWeight: 500, lineHeight: 1.45 }
  meta: { fontFamily: Avenir Next, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: Avenir Next, fontSize: 12px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.6px }
  tab: { fontFamily: Avenir Next, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  swoop: 66px
  swoop-card: 58px
  swoop-thumb: 28px
  card: 24px
  tile: 18px
  thumb: 14px
  sheet: 30px
  pill: 9999px
  button: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  card-gap: 14px
  row-gap: 16px
  section-gap: 24px
  hero-height: 366px
  pill-height: 44px
  icon-button: 40px
  tab-fab: 46px
---

# Design System: Selah Snowline (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the showcase mode.

## 1. Visual Theme & Atmosphere

Selah Snowline feels like stepping outside on a cold, very clear morning. The canvas is **pure white** — not cream, not grey — and almost everything on it is quiet: black geometric headlines, pale grey helper copy, round slate buttons. The colour comes from two places only: a **painted alpine snowfield** and a **pink-to-violet aurora gradient**.

The signature move is **the swoop**. The hero picture runs full-bleed under the status bar with square corners, then its bottom-right corner rounds off in one enormous 66pt curve, as if the white page were folding up underneath it. Every piece of imagery repeats that silhouette at its own scale: the featured plan card (22pt corners, 58pt swoop), the streak card (24 / 60), and each 66pt plan thumbnail (14 / 28). A dark translucent chevron button always nests inside the curve.

Scenery is drawn, not photographed: blue sky, a hazy far ridge, one faceted white peak and wind-carved drifts fading from white to periwinkle. The same scene is re-tinted per plan — dawn pink, dusk violet, glacier teal.

**Key Characteristics:**
- Pure white canvas `#FFFFFF`; grouped content sits on borderless lavender-grey wash `#F6F5FA`, 24pt radius, no shadow
- Full-bleed painted snow hero, 366pt tall, single 66pt bottom-right swoop
- Avenir Next throughout — bold for titles, demi/medium for copy; white bold title centred on the hero with a soft blue shadow
- One aurora gradient `#F57FA6 → #B06BE6` for the primary pill, progress lines, ring, peak bar and section eyebrow text
- Slate circular icon buttons (40pt, `#9C9CA3`, white glyph); on imagery they become `#3C4658` at 72–86%

## 2. Color Palette & Roles

### Neutrals
- **Ink** `#15141A`: section titles, row titles, verse text, large numerals.
- **Secondary** `#7C7B87`: meta lines, reflection paragraph.
- **Tertiary** `#ABAAB4`: trailing actions (“+ Add Plans”), unselected tabs, axis labels, future days.
- **Slate** `#9C9CA3`: every utility icon button and the Mute tile.
- **Wash** `#F6F5FA` / **Wash-deep** `#ECEAF3`: cards and chips / tracks and empty day dots.

### Aurora
- **Pink** `#F57FA6` → **Violet** `#B06BE6`, left to right. Diagonal three-stop variant (`#F88DAA → #E66FB8 → #B06BE6`) for filled circles and the streak card.
- **Rose** `#EE5E97`: bottom stop of the music button (`#F9A0B8 → #EE5E97`, vertical), flame glyph.
- **Blush** `#FDE6EE` + **Lilac** `#E9DCFA`: the soft selected state — tab glyph plate, selected filter chip, resting chart bars.

### Scenery
- Alpine: sky `#2F6FC0 → #CFE3F6`, facets `#6F97CF`, drift shade `#8FB2E3`.
- Dawn: `#F48FB0 → #FFE3D2`. Dusk: `#6A4FC4 → #E7C6F3`. Glacier: `#2E9AA8 → #D6F1EC`.

Contrast: Ink on white 18.2:1; Secondary on Wash 4.0:1 (meta only, ≥13pt medium); white on Violet 3.4:1, so gradient fills only carry bold ≥14pt labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | Avenir Next | 31pt | Bold | 0 | White title on the snow hero |
| Display | Avenir Next | 30pt | Bold | 0 | Screen title (“Your Journey”) |
| Figure | Avenir Next | 54 / 44pt | Bold | 0 | Streak count, tile numerals |
| Verse | Avenir Next | 22pt | DemiBold | 0 | Scripture, +4pt line spacing |
| Section | Avenir Next | 21pt | Bold | 0 | “Current Plans”, “Loved this week” |
| Row title | Avenir Next | 16pt | Bold | 0 | Plan names, one line |
| Body | Avenir Next | 15pt | Medium | 0 | Reflection copy |
| Meta | Avenir Next | 13 / 12pt | Medium–Demi | 0 | Durations, readers, captions |
| Eyebrow | Avenir Next | 11–12pt | Bold | +1.4–1.6 | Dates, scripture reference (gradient) |

Principles: one family, weight does the work. Title case for headlines and buttons; all-caps only for the tiny tracked eyebrow. Text on imagery is white with a `#163D7A` 55% / r10 / y2 shadow rather than a scrim.

## 4. Component & Surface Craft

- **Snow hero**: Canvas scene, horizon at 70% so the peak sits low; the centred text block (eyebrow, title, quoted line, translucent white reference capsule 26pt) lives entirely in the blue sky above the peak, never over white snow. Chevron button 42pt inset 22pt from the swoop corner.
- **Aurora pill**: capsule, 44pt tall, 26pt horizontal padding, white bold label, shadow `violet 28% / r12 / y6`. One per screen.
- **Slate button**: 40pt circle, white SF Symbol at 42% of diameter, semibold. No border, no shadow.
- **Plan card**: wash, 24pt radius, 12pt padding; 68pt swoop thumbnail, bold title, meta line, 6pt gradient progress line with a violet “Day 5 of 14” caption.
- **Tab bar**: white, 30pt top corners, shadow `#2A2440 10% / r18 / y−4`; four items plus centre music button. Selected item = 34×28 blush→lilac plate behind a violet glyph and bold violet label.
- **Music sheet**: white, 30pt top corners, 38×5 grabber, gradient title flanked by two 36pt slate buttons, three equal 112pt-tall tiles with 13pt gaps. Each track tile stacks its number and single-line name top-left, with the play badge bottom-right. Playing tile gets a 2.5pt gradient ring and a pink pause badge.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (22pt for long reading text). Section gap 24pt; card gap 14pt; list row gap 16pt.
- Hero occupies the top ~42% of Home; the detail hero shrinks to 262pt so the verse starts above the fold, with its eyebrow and title centred between the two slate buttons.
- Tab bar content ends 38pt above the bottom edge; scrolling content keeps ≥110pt bottom inset.
- White space is the main separator — no hairlines, no dividers anywhere.

## 6. Data, Media & Interactive States

- **Week strip**: 28pt dots; done = diagonal aurora with white check, today = white with 2pt gradient ring and violet date, upcoming = wash-deep with tertiary date.
- **Bars**: 26pt wide, 9pt radius, value above and weekday below; resting bars blush→lilac, the week’s best bar pink→violet with a violet value label. Today’s weekday letter turns Ink bold.
- **Ring**: 8pt round-cap aurora stroke on wash-deep track, bold percentage centred.
- **Streak card**: diagonal aurora with a ghosted white mountain, white numerals, white 42pt flame badge inside the swoop.
- **Pressed**: scale 0.97 and 90% opacity; never a darker gradient. **Disabled** pills fall back to wash-deep with tertiary label.

## 7. Do's & Don'ts

**Do**
- Keep exactly one oversized corner on every image; the other three stay small or square.
- Let the white canvas breathe — one hero, one section, a few rows.
- Reserve the aurora gradient for the single most important action and for progress.

**Don't**
- Don't tint the canvas or add borders and hairlines to cards.
- Don't put the gradient on body text, icons in lists, or more than one button per screen.
- Don't round all four hero corners or float the hero as an inset card.
- Don't use saturated success/error colours — states are violet, lilac or grey.
