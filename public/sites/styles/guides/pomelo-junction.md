---
version: alpha
name: Pomelo Junction
description: "A bright, friendly nutrition style: pure white canvas, one pale grey disc that acts as a stage, white squircle tiles and small white pills floating on it and joined by thin grey elbow arrows that meet at a green check. Bold centred grotesque headlines over grey subtitles, giant centred numerals, a fat white slider thumb, 26pt outlined emoji rows, and exactly one rose-coral action."
colors:
  primary: "#EF4F68"
  accent: "#2FB65D"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    disc: "#F4F4F5"
    well: "#F5F5F6"
    track: "#ECECEE"
    hairline: "#E3E3E6"
    wire: "#D0D0D5"
    ink: "#17181C"
    secondary: "#8C8D93"
    tertiary: "#B8B9BE"
    coral: "#EF4F68"
    coral-soft: "#FDDCE1"
    green: "#2FB65D"
    amber: "#F5AC38"
    sky: "#4F9FEF"
  dark:
    canvas: "#121214"
    surface: "#1C1C1F"
    disc: "#1E1E22"
    well: "#202024"
    track: "#2C2C31"
    hairline: "#333338"
    wire: "#4A4A51"
    ink: "#F5F5F7"
    secondary: "#9A9BA2"
    tertiary: "#66676E"
    coral: "#F2607A"
    coral-soft: "#4A2029"
    green: "#3CC76C"
    amber: "#F7B955"
    sky: "#62ADF5"
typography:
  hero-figure: { fontFamily: SF Pro, fontSize: 62px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2px }
  figure: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  subtitle: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4 }
rounded:
  tile: 27px
  card: 26px
  cell: 22px
  button: 26px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  row-gap: 10px
  section-gap: 26px
  row-height: 68px
  button-height: 60px
  tab-height: 62px
---

# Design System: Pomelo Junction (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Pomelo Junction is a nutrition tracker that looks like a tidy white desk with one friendly diagram on it. The canvas is pure white (`#FFFFFF`) and stays empty on purpose. The only large shape is a **pale grey disc** (`#F4F4F5`) that works as a stage: on it float **white squircle tiles** and small **white pills**, and thin grey **elbow arrows** (1.5pt, 14pt rounded corner, open arrowhead) route from the tiles to a **green check** in the middle. That little wiring diagram is the signature — it says "your things are connected and it worked" without a single paragraph.

Everything else is quiet: bold centred headlines over one mid grey, huge centred numerals, outlined emoji rows, a borderless grey reassurance card. Exactly one loud thing per screen — a rose-coral (`#EF4F68`) action.

**Key Characteristics:**
- Pure white canvas; a single `#F4F4F5` disc is the only decorative shape
- White squircle tiles (radius = 27% of side, 0.75pt hairline, shadow `black 6% / r14 / y6`)
- Elbow arrows in `#D0D0D5`, 1.5pt, round caps, 14pt corner radius, 6pt open head
- Bold centred title + grey subtitle; hero numerals 50–62pt bold, tracking −1.5 to −2
- Outlined rows: 68pt tall, 26pt radius, 1pt `#E3E3E6`, emoji leading
- One coral action per screen, 26pt radius, shadow `coral 28% / r16 / y8`

## 2. Color Palette & Roles

### Ink
- **Ink** `#17181C`: titles, numerals, row titles, selected tab, goal line, the weight sparkline.
- **Secondary** `#8C8D93`: subtitles, row details, units, slider end labels.
- **Tertiary** `#B8B9BE`: unselected tabs, "/ 130 g" denominators, the `kcal` suffix in rows.

### Surfaces
- **Canvas / Surface** `#FFFFFF`: screen, tiles, pills, outlined rows, tab capsule, slider thumb.
- **Disc** `#F4F4F5`: the stage behind a diagram. One per screen, always a perfect circle.
- **Well** `#F5F5F6`: info cards, macro cells, segmented control trough.
- **Track** `#ECECEE`: slider and progress tracks, inactive mini bars.
- **Hairline** `#E3E3E6`: row and tile outlines. **Wire** `#D0D0D5`: elbow arrows only.

### Accent discipline
- **Coral** `#EF4F68`: the primary button, the plus button, slider/progress fill, today's bar, the latest sparkline point. Never body text, never a card fill.
- **Coral soft** `#FDDCE1`: past bars in a chart, the tint behind a small add glyph.
- **Green** `#2FB65D`: confirmation only — check badges and a favourable delta.
- **Amber** `#F5AC38` and **Sky** `#4F9FEF`: macro dots and 4pt macro bars (carbs, fat). Protein uses coral, fibre uses green. They never appear larger than a dot or a hairline bar.

Contrast: Ink on Canvas 17.6:1; white on Coral is used for 17pt semibold labels only; Secondary is supporting copy only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Pro | 62pt | 700 | −2.0 | The day's remaining kcal |
| Figure | SF Pro | 50–54pt | 700 | −1.5 | Meal kcal, weekly average |
| Title | SF Pro | 25pt | 700 | −0.5 | Screen title, centred, 2 lines max |
| Section | SF Pro | 19pt | 700 | −0.3 | "Meals" style list headers |
| Button | SF Pro | 17pt | 600 | 0 | Coral button label |
| Row Title | SF Pro | 16.5pt | 600 | 0 | Meal slot, ingredient name (500) |
| Subtitle | SF Pro | 16pt | 400 | 0 | Grey line under a title or figure |
| Body | SF Pro | 14.5pt | 400 | 0 | Info card copy, row details |

Principles: titles and hero figures are always centred; lists are always left aligned. Weight does the hierarchy (700 → 600 → 400), colour barely changes. Sentence case everywhere, no all-caps. All numbers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Junction diagram**: a 342pt-wide stage. Disc 284pt (196pt on a detail screen), two 102pt tiles placed off-axis so they overhang the disc edge, 3–4 pills scattered in the opposite corners, two elbow arrows meeting at a 28pt check.
- **Squircle tile**: white, continuous corner at 27% of the side, 0.75pt hairline, soft shadow. Holds one glyph or one 52pt emoji.
- **Primary button**: full width minus 20pt margins, 60pt tall, 26pt continuous radius, coral fill, white 17pt semibold label, coral glow shadow. Pinned above the home indicator on flow screens.
- **Outlined row**: white, 26pt radius, 1pt hairline, 18pt horizontal padding, 68pt tall. Emoji 24pt in a 30pt column, title + one-line detail, trailing value (17pt semibold + grey unit) or a 32pt coral-soft add circle for an empty slot.
- **Info card**: `#F5F5F6`, 26pt radius, 20/18pt padding, green check + 15.5pt semibold title + 14.5pt grey copy.
- **Tab capsule + plus**: floating 62pt white capsule (hairline, shadow `black 8% / r18 / y8`) with four items; a separate 62pt coral circle with a plus sits 12pt to its right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt. Top chrome row starts 4pt under the safe area and is 44pt tall.
- Title block sits 20–24pt below the chrome; the hero figure or diagram follows after 8–22pt.
- Row gap 10pt, section gap 26pt, info card 12–14pt below the list it comments on.
- Scrolling screens keep 110pt bottom inset so content clears the tab capsule. A white scrim sits behind the tab capsule (transparent at its top edge, solid white from mid-capsule down to the screen bottom) so content scrolling underneath dissolves instead of colliding with it.
- Row subtitles and ingredient names are written short enough to fit on one line without truncation; insight cards keep their message to two lines.

## 6. Data, Media & Interactive States

- **Slider / progress**: 6pt track, coral fill up to the thumb, white 38×26 capsule thumb. End labels in Meta grey; the current stop is Ink semibold.
- **Week bars**: 30pt wide, 11pt radius, height = kcal ÷ 2,500 × 132pt. Past days coral-soft, today solid coral with its value above in coral 12pt semibold. Goal is a dashed Ink line (1pt, dash 3/5) with a "Goal" label on the right.
- **Sparkline**: 2pt Ink stroke, round joins, no fill; latest value marked with a 9pt coral dot ringed in white.
- **Media**: no photography; food is a system emoji on a white tile.
- **Selected states**: segmented control uses a white capsule with shadow inside a Well trough; tabs switch to Ink. Pressed button: scale 0.98, opacity 0.92.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure white and let the grey disc be the only background shape.
- Route connectors as right-angle elbows with rounded corners and end them at a green check.
- Centre titles and hero numerals; keep one coral action per screen.

**Don't**
- Don't tint cards with coral or use coral for text paragraphs.
- Don't add gradients to buttons or drop heavy shadows under rows; outlined rows have no shadow at all.
- Don't use more than one disc, or turn the disc into a rounded rectangle.
- Don't use system `List`, large navigation titles or all-caps eyebrows.
