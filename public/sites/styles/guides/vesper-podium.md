---
version: alpha
name: Vesper Podium
description: "An evening-sky iOS style for a speaking-confidence coach: an indigo-to-violet dusk gradient with a plum bloom on the right edge, scattered four-point sparkles, bold white grotesque headlines where exactly one phrase turns peach, and tactile 'lipped' surfaces — every button and card sits on a 3–5pt darker bottom edge, like a key waiting to be pressed."
colors:
  primary: "#ECEAF7"
  accent: "#F9CF9C"
  dark:
    canvas-top: "#33316F"
    canvas-mid: "#443689"
    canvas-bottom: "#45318F"
    bloom-indigo: "#3D4A9C"
    bloom-plum: "#8C4A8F"
    corner-night: "#231D4F"
    glass: "#FFFFFF17"
    glass-stroke: "#FFFFFF24"
    glass-lip: "#1A144061"
    hero-start: "#5A55B8"
    hero-end: "#A2578F"
    hero-lip: "#2A1F5E"
    pearl: "#ECEAF7"
    pearl-lip: "#A7A1CB"
    ghost: "#6A5CB4"
    ghost-lip: "#8F84CF"
    tab-bar: "#2B2260"
    tab-lip: "#150F38"
    ink: "#17132E"
    text: "#FFFFFF"
    secondary: "#CDC7F0"
    tertiary: "#9D96CF"
    peach: "#F9CF9C"
    rose: "#F2A0B5"
    mint: "#A6E3CF"
typography:
  display: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1px }
  screen-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  card-title: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.7px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.1px }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 11px
  button: 16px
  card: 22px
  hero: 26px
  tab-bar: 22px
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 16px
  section-gap: 30px
  button-height: 56px
  lip-button: 4px
  lip-card: 3px
  lip-hero: 5px
  tab-height: 64px
---

# Design System: Vesper Podium (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Vesper Podium looks like the sky ten minutes after sunset. The whole screen is one continuous dusk gradient — blue-indigo glowing in the upper left, deep violet through the middle, a warm **plum bloom** leaking in from the right edge, and a pocket of night in the top-right corner.

Three things make it recognisable. First, **four-point sparkles**: thin white stars scattered sparsely over the sky, one or two of them with a soft halo. The same sparkle shape is reused as the wordmark glyph, as data points on the chart, and as the marker inside the "pause" on the lesson hero. Second, the **peach phrase**: headlines are bold white SF Pro with tight tracking, and exactly one word or line turns peach (`#F9CF9C`). Third, the **lip**: every pressable or raised surface sits on a darker (or paler) slab offset 3–5pt downward, giving a chunky, keycap-like tactility without any blurred drop shadow.

**Key Characteristics:**
- Full-bleed dusk gradient `#33316F → #443689 → #45318F` with indigo `#3D4A9C` and plum `#8C4A8F` radial blooms
- Four-point sparkles in white at 35–80% opacity; at most two haloed ones per screen, and never behind a headline or chart
- Bold white headlines, one peach `#F9CF9C` phrase per screen title
- Pearl primary button `#ECEAF7` on a 4pt `#A7A1CB` lip; ink `#17132E` label
- Translucent violet ghost button `#6A5CB4` on a lighter `#8F84CF` lip
- Glass cards: white 9% fill, white 14% 1pt border, 3pt night lip — no blur shadows
- Floating tab bar slab, 22pt radius, peach selected state in a white 10% well

## 2. Color Palette & Roles

### Sky
- **Canvas** `#33316F` → `#443689` → `#45318F` (top to bottom): the only background.
- **Indigo bloom** `#3D4A9C`: radial at (18%, 22%), radius ≈ 0.75 × width.
- **Plum bloom** `#8C4A8F`: radial at (98%, 46%), radius ≈ 0.85 × width.

### Surfaces
- **Glass** white 9% + **stroke** white 14%: list cards, tiles, circular icon buttons, streak pill.
- **Glass lip** `#1A1440` at 38%: the 3pt slab under glass.
- **Hero gradient** `#5A55B8 → #7A4E9E → #A2578F`: tonight's session card and the lesson illustration panel.

### Action & text
- **Pearl** `#ECEAF7` / lip `#A7A1CB`: the single primary action per screen, and numbered step discs.
- **Ink** `#17132E`: labels on pearl and on peach.
- **Text** `#FFFFFF`, **Secondary** `#CDC7F0` (body copy, sub-labels), **Tertiary** `#9D96CF` (meta, inactive tabs, axis labels).

### Accent discipline
- **Peach** `#F9CF9C`: highlighted headline phrase, eyebrows on hero surfaces, progress fill, the latest data point, selected tab, current-step tile. It is the "now" colour.
- **Rose** `#F2A0B5`: only as the start of the gauge gradient and one category tint.
- **Mint** `#A6E3CF`: completed checkmarks and one category tint. Never used for deltas or buttons.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 44pt | 700 | −1.2 | Cover headline, two centred lines |
| Title | SF Pro | 36pt | 700 | −1.0 | Lesson title on detail |
| Figure | SF Pro | 46pt | 700 | −1.5 | Gauge score; tiles use 32pt |
| Section | SF Pro | 20pt | 700 | −0.3 | Group heads with a tertiary trailing label |
| Button | SF Pro | 17pt | 600 | 0 | Pearl and ghost buttons |
| Row Title | SF Pro | 16pt | 600 | 0 | Plan rows, steps, tiles |
| Body | SF Pro | 16pt | 400 | 0 | Lesson description, line spacing +5 |
| Eyebrow | SF Pro | 11.5pt | 700 | +1.1 | All-caps context line, peach or tertiary |

Principles: one family, weight does the work — 700 for anything you'd read aloud, 500–600 for labels, 400 only for paragraphs. Numerals always `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Pearl button**: 56pt tall (52pt inside cards), 16pt continuous radius, pearl face, lip offset 4pt. Optional leading 14pt bold glyph. Pressed: face translates down 4pt onto the lip.
- **Ghost button**: same geometry; `#6A5CB4` 78% face, `#8F84CF` 75% lip; white label.
- **Glass card**: 22pt radius (26pt for wide stat cards), 20pt padding, 1pt inner stroke, 3pt lip. Rows inside are separated by white 8% 1pt lines starting at the text edge (62pt inset).
- **Hero card**: gradient face, white 20% stroke, 5pt `#2A1F5E` lip, a sparkle cluster in the top-right (one 34pt peach star with halo plus 3 small white stars).
- **Row tile**: 36pt rounded square, 11pt radius. Done = mint 18% + mint check; current = solid peach + ink glyph; upcoming = white 10% + secondary glyph.
- **Circular icon button**: 42pt glass circle with lip; 15pt bold white glyph.
- **Tab bar**: floating, 20pt side margins, 6pt inner padding, four 52pt cells; selected cell = white 10% 16pt-radius well with peach glyph and label.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 16pt; section gap 30pt; head-to-card gap 14pt.
- Cover is vertically airy: wordmark at ~150pt from the safe-area top, headline 58pt below, buttons pinned to the bottom with an 18pt gap (room for the lips).
- Because lips extend below a surface, vertical gaps are measured from the lip, never tighter than 12pt.
- Scroll content keeps ≥ 120pt bottom inset; the tab bar and the detail CTA both float over a canvas-coloured (`#45318F`) fade that starts ~34–44pt above them, so scrolled content dissolves instead of peeking out underneath.

## 6. Data, Media & Interactive States

- **Score gauge**: 270° arc, 12pt round-cap stroke; track white 14%; fill is a rose→peach gradient; 46pt score centred with a tertiary "of 100".
- **Constellation chart**: daily scores drawn as white sparkles (11pt) joined by a 1.5pt white 55% line, with a peach 22%→0% area fill and three dashed white 8% gridlines. The latest point is a 24pt peach sparkle with a halo; its weekday label is peach too.
- **Delta pill**: 26pt peach capsule with ink text and an up-right arrow — improvement is always warm, never green/red.
- **Waveform hero**: 5pt capsules, white 75% before the pause and peach after; the pause is a 78×84 dashed peach frame holding a sparkle and "2.0s".
- **States**: disabled pearl = 45% opacity with no lip; selected = peach content inside a white 10% well; completed rows dim their title to Secondary.

## 7. Do's & Don'ts

**Do**
- Let the dusk gradient run edge to edge behind everything, including the status bar and home indicator.
- Colour exactly one phrase per headline in peach.
- Give every raised surface a hard offset lip; make the lip darker under glass and paler under ghost buttons.
- Reuse the four-point sparkle as the system's bullet, data point and brand glyph.

**Don't**
- Don't use blurred drop shadows, neumorphism or heavy material blur; depth comes from the lip only.
- Don't use peach for more than one button-sized fill per screen, and never for body text.
- Don't introduce red/green semantic colours; progress is peach, completion is mint.
- Don't use serif or rounded type, system `List` styles, or large navigation bars.
