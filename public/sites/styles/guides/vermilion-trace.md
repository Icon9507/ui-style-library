---
version: alpha
name: Vermilion Trace
description: "An urgent-but-calm iOS style for hazard monitoring: a warm paper-white canvas with almost no chrome, black SF Pro that reads like a system setting, and one saturated signal red that does all the talking. Red appears as a full-gradient hero card with tone-on-tone illustration, as a thin seismograph trace, and as every tappable value. Magnitudes are set in heavy compressed numerals."
colors:
  primary: "#F2100C"
  accent: "#FF5A1F"
  light:
    canvas: "#FDFCFA"
    surface: "#FFFFFF"
    well: "#EEECE9"
    hairline: "#E7E4E0"
    ink: "#0B0B0C"
    secondary: "#6B6966"
    tertiary: "#A8A5A1"
    red: "#F2100C"
    red-bright: "#FF2A1F"
    red-deep: "#B50808"
    red-shade: "#8E0505"
    red-tint: "#FCE3E0"
    ember: "#FF5A1F"
    amber: "#F59B23"
  dark:
    canvas: "#0E0D0C"
    surface: "#1A1918"
    well: "#262422"
    hairline: "#33302D"
    ink: "#F6F4F1"
    secondary: "#A19D98"
    tertiary: "#6E6A66"
    red: "#FF3B30"
    red-bright: "#FF5247"
    red-deep: "#C2140F"
    red-shade: "#7A0A07"
    red-tint: "#3A1513"
    ember: "#FF7A45"
    amber: "#F7B04D"
typography:
  magnitude-hero: { fontFamily: SF Pro Compressed, fontSize: 104px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  figure: { fontFamily: SF Pro Compressed, fontSize: 68px, fontWeight: 800, lineHeight: 1.0 }
  display: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  row-value: { fontFamily: SF Pro, fontSize: 17.5px, fontWeight: 400, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  section: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.3px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  segment: 9px
  segment-thumb: 7px
  badge: 14px
  button: 15px
  tile: 16px
  card: 20px
  hero: 26px
  pill: 9999px
spacing:
  margin: 16px
  row-height: 52px
  quake-row-padding: 11px
  badge-size: 50px
  section-gap: 24px
  hero-padding: 20px
  button-height: 54px
  tab-height: 58px
---

# Design System: Vermilion Trace (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Vermilion Trace looks like a stock iOS settings screen that has learned to raise its voice exactly once. The canvas is a warm paper white (`#FDFCFA`) that runs unbroken behind the navigation, the content and the tab bar. Text is near-black SF Pro at system sizes. There are no grouped cards and no grey panels; rows sit directly on the canvas, divided by 0.5pt hairlines.

Against that quiet, **signal red** (`#F2100C`) is the single voice. It shows up in three forms and nowhere else:

1. **The red hero card**: a diagonal gradient from `#FF2A1F` through `#F2100C` to `#B50808`, 22–26pt continuous corners, white type, and a tone-on-tone illustration in darker reds (leaning towers, cracked ground, radiating rings). One per screen at most.
2. **The trace**: a 1.5pt seismograph line with a sharp onset and long decay. White on the hero card, red on white cards. It is the brand mark, the chart and the decoration.
3. **Tappable values**: every picker value, link, selected tab and switch is red, so the interface teaches that red means "you can act here" or "this is happening now".

Magnitudes are the only expressive type: heavy, **compressed-width** SF numerals at 54–104pt, tall and narrow like a gauge reading.

**Key Characteristics:**
- Warm paper canvas `#FDFCFA` shared by content, nav and tab bar; no elevated bars
- One saturated red `#F2100C`; gradient only inside hero surfaces
- Tone-on-tone red illustration drawn in Canvas (`#8E0505` shapes over the gradient, `#4E0202` cracks)
- iOS segmented control: `#EEECE9` track, white thumb, 9pt / 7pt radii
- Borderless rows with 0.5pt `#E7E4E0` separators that start at the text edge
- Red values followed by an up-down chevron (`chevron.up.chevron.down`) for inline pickers
- Flat tab bar: 22pt semibold glyphs, red selected, `#A8A5A1` idle

## 2. Color Palette & Roles

### Signal
- **Red** `#F2100C`: primary buttons, selected tab, picker values, switches, peak bar, trace on white, epicentre dot.
- **Red Bright** `#FF2A1F` / **Red Deep** `#B50808`: start and end of the hero gradient (top-leading to bottom-trailing).
- **Red Shade** `#8E0505`: illustration masses inside the hero; never used on the canvas.
- **Red Tint** `#FCE3E0`: icon chips on the cover, non-peak bars, delta capsule.

### Magnitude ramp (badge fills only)
- 6.0+ `#F2100C` · 5.0–5.9 `#FF5A1F` · 4.0–4.9 `#F59B23` · below 4.0 `#EEECE9` with `#6B6966` numerals.
- The ramp appears on the 50pt list badge and the distribution bars. It never colours text.

### Neutrals
- **Ink** `#0B0B0C`: titles, row labels, icons, white-button labels.
- **Secondary** `#6B6966`: section labels, row subtitles, units.
- **Tertiary** `#A8A5A1`: timestamps, distances, idle tabs, axis labels.
- **Well** `#EEECE9`: segmented track, bar tracks, secondary square button.
- **Hairline** `#E7E4E0`: separators, tile and card borders.

Contrast: Ink on Canvas 19.3:1; white on Red 4.6:1 (semibold 15pt and larger only); Secondary on Canvas 5.3:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Magnitude Hero | SF Pro Compressed | 104pt | Heavy | −1 | Cover hero reading |
| Figure | SF Pro Compressed | 68pt | Heavy | 0 | Weekly total |
| Display | SF Pro | 33pt | Bold | −0.8 | Cover headline, 2 lines |
| Title | SF Pro | 22pt | Bold | −0.4 | Event place name |
| Row Title | SF Pro | 17pt | Semibold | −0.2 | Event rows |
| Setting Row | SF Pro | 17.5pt | Medium | 0 | Label; value Regular in red |
| Section | SF Pro | 13.5pt | Regular | +0.3 | Uppercase group labels |
| Eyebrow | SF Pro | 12pt | Bold | +0.7 | Uppercase status on red |
| Tab | SF Pro | 10.5pt | Semibold | 0 | Tab labels |

Principles: compressed width is reserved for numbers. Words stay in standard-width SF Pro. All data numerals use `.monospacedDigit()`. Uppercase is allowed only for section labels and eyebrows.

## 4. Component & Surface Craft

- **Hero card**: gradient fill, 26pt radius on the cover (296pt tall), 22pt in the feed (196pt). Shadow `red 20% / r18 / y10`. Content padding 18–20pt. A left-to-right red scrim keeps the text side clean while the illustration or trace occupies the right.
- **Primary button**: Red fill, 15pt radius, 54pt tall, white 17.5pt semibold. On the cover it carries a `red 28% / r14 / y8` glow.
- **Magnitude badge**: 50pt rounded square, 14pt radius, ramp fill, white compressed bold numeral at 22pt. The detail screen scales it to 92pt with the hero gradient.
- **Event row**: badge, then title and one meta line, then a right column of age over distance. 11pt vertical padding; separator inset 64pt.
- **Setting row**: 52pt tall; 22pt icon column, medium label, red value, red up-down chevron. Separator inset 36pt.
- **Segmented control**: 34pt tall overall, 2pt inset, white thumb with `black 10% / r3 / y1.5`.
- **Trace card**: white, 20pt radius, hairline plus `black 4% / r14 / y6`; header line, 70pt trace on a hairline baseline, three time stamps beneath.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; text blocks on the cover indent a further 4pt.
- Section label sits 24pt below the previous block and 4–6pt above its rows.
- Detail opens with a 318pt full-bleed map that fades into the canvas over its last 22%; floating 40pt white circle buttons sit over it.
- One hero surface per screen; everything else is canvas, hairline and text.

## 6. Data, Media & Interactive States

- **Seismograph trace**: sum of three sines under an asymmetric envelope (fast Gaussian attack, exponential decay) with low-level noise; sampled every 1.25pt; round joins.
- **Week bars**: 6pt top radius, flat base, 12pt gaps; non-peak `#FCE3E0`, peak `#F2100C` with its value in red bold above; four hairline gridlines.
- **Epicentre map**: Canvas only. Five concentric red discs (5–30% alpha) with 0.8pt rings, a 12pt red dot in a white halo, a dashed red trench line, hollow city markers.
- **Delta**: red-tint capsule with an up-right arrow and bold red percentage. Seismic counts are not good or bad, so there is no green.

## 7. Do's & Don'ts

**Do**
- Keep red for live state, magnitude 6+ and things the user can change.
- Set every magnitude in heavy compressed numerals with its unit beside it.
- Draw illustrations tone-on-tone inside the red card.

**Don't**
- Don't put more than one red hero surface on a screen.
- Don't use grouped inset `List`/`Form` backgrounds or grey page fills.
- Don't use green for "safe" or blue for links; the palette is red, warm neutrals and the two-step amber ramp.
- Don't bold the uppercase section labels or use compressed width for words.
