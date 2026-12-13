---
version: alpha
name: Dusk Sprint
description: "A cinematic, film-graded training-radio style for iOS: full-bleed teal-to-amber sky stills fading into a near-black green canvas, condensed uppercase headlines in white with exactly one ember-orange gradient phrase, expanded micro-caps for labels, frosted glass capsules for chrome, and a single solid white pill as the primary action."
colors:
  primary: "#FFFFFF"
  accent: "#FF7A26"
  dark:
    canvas: "#0A100F"
    surface: "#141C1A"
    raised: "#1C2624"
    hairline: "#FFFFFF1A"
    hairline-strong: "#FFFFFF38"
    ink: "#FFFFFF"
    secondary: "#B9C4BF"
    tertiary: "#7C8985"
    ember-start: "#FFA02E"
    ember-end: "#FF5A1F"
    ember-tint: "#FFA02E24"
    sky-teal: "#4F8C86"
    sky-sage: "#B9C9A0"
    sky-cream: "#F1E3B4"
    zone-easy: "#6FB5A8"
    zone-steady: "#E9D9A0"
    zone-tempo: "#FFA02E"
    zone-sprint: "#FF5A1F"
    silhouette: "#10302B"
    track-clay: "#B5532E"
typography:
  hero: { fontFamily: SF Pro Condensed, fontSize: 54px, fontWeight: 700, lineHeight: 0.92, letterSpacing: 0px }
  display: { fontFamily: SF Pro Condensed, fontSize: 46px, fontWeight: 700, lineHeight: 0.95, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 88px, fontWeight: 700, lineHeight: 0.9, letterSpacing: 0px }
  section: { fontFamily: SF Pro Condensed, fontSize: 22px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro Expanded, fontSize: 10px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 2.2px }
  pill: { fontFamily: SF Pro Expanded, fontSize: 15px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  thumb: 16px
  mini-player: 20px
  tile: 24px
  card: 26px
  hero-card: 28px
  bar: 9px
  pill: 9999px
  glass: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 28px
  row-padding: 12px
  pill-height: 52px
  field-height: 56px
  glass-button: 40px
  tab-height: 62px
---

# Design System: Dusk Sprint (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Dusk Sprint looks like a paused frame from a 16mm training film shot twenty minutes before sunset. The top of every key screen is a **film-still sky**: teal-green at the zenith (`#4F8C86`), sage in the middle (`#B9C9A0`), warm cream at the horizon (`#F1E3B4`), with soft blurred clouds, a dark tree line, floodlight masts and clay track lanes running to a vanishing point. The still never ends on a hard edge — it dissolves through a long gradient into the canvas, a near-black with a green cast (`#0A100F`), so type always lands on darkness.

Three voices: **condensed uppercase** (SF Pro Condensed bold) shouts headlines like a scoreboard; **expanded micro-caps** (8–10pt, wide tracking) whisper labels; plain SF Pro explains. Colour is rationed to white, cool grey-greens and **one ember gradient** (`#FFA02E → #FF5A1F`). The primary action is always a solid white pill.

**Key Characteristics:**
- Full-bleed graded sky still (teal → sage → cream) fading into `#0A100F`; never a flat coloured header
- Two-line condensed uppercase headline: line one 46pt bold, line two 36pt semibold, tight leading
- Exactly one ember-gradient phrase per headline; the rest is white
- Frosted glass capsules and 40pt circles with a 0.5pt white 14% stroke
- Stacked actions: glass field → outlined capsule → `OR` hairline divider → solid white pill
- Ember BPM badge (metronome glyph + condensed number) attached to every piece of music
- Floating glass tab capsule; selected item drawn in the ember gradient

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#0A100F` — the only page background; also the end stop of every photo fade.
- **Surface** `#141C1A` — stat cards, meta strip, tracklist containers.
- **Hairline** white 10% (0.5pt) for card borders and separators; white 22% for outlined icon rings; white 42% (1pt) for the outlined capsule.

### Type
- **Ink** `#FFFFFF`: headlines, figures, row titles, primary values.
- **Secondary** `#B9C4BF`: body copy, DJ names, units.
- **Tertiary** `#7C8985`: eyebrows, timestamps, axis labels, unselected tabs.

### Ember (the only accent)
- Gradient `#FFA02E → #FF5A1F`, top-leading to bottom-trailing. Used for: the highlighted headline phrase, the brand mark, filled BPM badges, today's bar, the cadence line, progress under the mini player, the selected tab.
- Flat `#FFA02E` at 14% is the tint behind outline BPM badges. Ember is never a large button fill — the main button stays white.

### Sky & data
- Tempo zones walk the same sky from cool to hot: Easy `#6FB5A8`, Steady `#E9D9A0`, Tempo `#FFA02E`, Sprint `#FF5A1F`. No other categorical colours exist.

Contrast: Ink on Canvas 19.1:1; Secondary on Surface 9.6:1; black on white pill 21:1; ember `#FFA02E` on Canvas 9.4:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | SF Pro Condensed | 54pt | 700 | 0 | Detail title, two stacked lines, −12pt overlap |
| Display | SF Pro Condensed | 46pt | 700 | 0 | Cover headline line one |
| Figure | SF Pro Condensed | 88pt | 700 | 0 | Weekly total; unit letters at 30pt secondary |
| Section | SF Pro Condensed | 22pt | 700 | 0 | Group headers in caps |
| Eyebrow | SF Pro Expanded | 10pt | 600 | +2.2 | Card labels, date line |
| Pill | SF Pro Expanded | 15pt | 700 | 0 | Button labels, title case |
| Body | SF Pro | 15pt | 400 | 0 | Supporting sentence |
| Meta | SF Pro | 12.5–13pt | 400 | 0 | DJ, genre, timestamps |

Principles: condensed is always uppercase; expanded is always small; regular-width SF is the only sentence-case voice. All numerals use `.monospacedDigit()`. Never mix two ember phrases in one headline.

## 4. Component & Surface Craft

- **Brand mark**: 22pt 240° dial arc with a rising diagonal tick, ember gradient stroke at 13% of the mark width, round caps.
- **Glass capsule / circle**: `.ultraThinMaterial`, 36pt tall capsule or 40pt circle, 0.5pt white 14% stroke, white 12pt expanded bold label.
- **White pill**: 52pt, `#FFFFFF`, black expanded bold label, optional 15pt leading glyph. One per screen.
- **Hero mix card**: 300pt tall sky still, 28pt radius, bottom scrim black 78%; glass "live" chip top-left, filled BPM badge top-right, two-line 38pt title (second line ember), 50pt white play circle.
- **Mix row**: 70pt still thumbnail (16pt radius) · caps title · meta line · outline BPM badge + minutes · 36pt ringed play button. Separator starts at 84pt.
- **BPM badge**: 24pt capsule; outline = ember 14% tint with ember text, filled = ember gradient with black text.
- **Mini player**: 60pt glass slab, 20pt radius, 40pt thumbnail, 2pt ember progress line along the bottom edge, white 36pt pause circle.
- **Tab capsule**: 62pt glass capsule, 20pt side margins, four items, 18pt glyph over 8.5pt expanded caps.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 18pt; card gap 12pt; section gap 28–30pt.
- Cover: the still fills the screen; content is bottom-anchored — lockup, headline, sentence, then the action stack with 12pt gaps.
- Detail: 430pt hero bleeds under the status bar; title block sits on the lower third of the fade.
- Scroll content keeps ≥110pt bottom inset (170pt with the mini player).

## 6. Data, Media & Interactive States

- **Film still**: Canvas-drawn; horizon at 56–64% of height; cloud layer blurred at ~3.5% of width; always overlaid with a top black 28% vignette and a bottom fade to canvas. Floodlight masts never cross type: on the cover both stand right of the headline (80% and 93% of width); the Effort header wash drops them.
- **Week bars**: 26pt wide, 9pt radius; past days cream→teal vertical gradient, today ember gradient, rest days a 6pt white 8% stub; dashed white 28% goal line; value in 13pt condensed above each bar.
- **Cadence chart**: 2.5pt ember gradient curve with ember 34% → 0% area fill, dashed white 45% stepped target line, white 7pt peak dot with ember halo.
- **Interval profile**: 63 rounded bars coloured by segment zone; played bars 100% opacity, upcoming 32%; 1.5pt white playhead with an 8pt cap; segment labels sit in five equal columns with an 8pt gutter. On Detail the bottom action sits on a 64pt canvas fade so the tracklist dissolves before reaching the pill.
- **Selected chip**: solid white capsule with black text; unselected white 7% with hairline.
- **Pressed**: scale 0.97. **Disabled**: 40% opacity.

## 7. Do's & Don'ts

**Do**
- Let the sky still breathe: keep the top 40% of the cover free of anything but one glass capsule.
- Fade every still into `#0A100F` before placing type on it.
- Spend ember on one phrase and on tempo data only.
- Keep the white pill as the single brightest element on each screen.

**Don't**
- Don't use lowercase condensed type or large expanded type.
- Don't fill primary buttons with ember, or add a second accent hue.
- Don't use drop shadows on cards.
- Don't use system `List`, grouped forms, or a standard navigation bar.
