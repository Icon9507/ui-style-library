---
version: alpha
name: Vermilion Timeplate
description: "A confident field-camera iOS style: warm cream canvas, extra-heavy vermilion headlines, navy ink for everything that explains, and one signature object — a smoked-glass 'timeplate' with a thin-weight clock, a red hairline rule and the date, laid over every photograph. Actions are vermilion slabs with navy labels; nothing is ever white-on-orange."
colors:
  primary: "#E5502A"
  accent: "#1A2B5E"
  light:
    canvas: "#F4EFE3"
    surface: "#FFFCF5"
    well: "#EAE3D2"
    hairline: "#DFD7C5"
    vermilion: "#E5502A"
    vermilion-deep: "#C93F1D"
    navy: "#1A2B5E"
      secondary: "#7C786E"
    tertiary: "#A9A498"
    plate: "#242428"
    plate-rule: "#E5372C"
    plate-text: "#FFFFFF"
  dark:
    canvas: "#15161B"
    surface: "#1F2027"
    well: "#2A2B33"
    hairline: "#34353E"
    vermilion: "#F0623C"
    navy: "#E9ECF7"
      secondary: "#9A978F"
    tertiary: "#6B6962"
    plate: "#0E0E11"
    plate-rule: "#F0473C"
    plate-text: "#FFFFFF"
typography:
  display: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 800, lineHeight: 0.98, letterSpacing: -1.8px }
  title: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.5px }
  subhead: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.25 }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.3px }
  plate-time: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 100, lineHeight: 1.0, letterSpacing: -1.4px }
  plate-figure: { fontFamily: SF Pro, fontSize: 76px, fontWeight: 100, lineHeight: 1.0, letterSpacing: -3px }
  plate-date: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.2px }
  chip: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  plate: 16px
  photo: 20px
  card: 24px
  card-outer: 28px
  button: 22px
  bar: 10px
  chip: 9999px
  dock: 26px
spacing:
  margin: 18px
  card-padding: 16px
  plate-inset: 10px
  card-gap: 14px
  section-gap: 26px
  button-height: 60px
  dock-height: 64px
---

# Design System: Vermilion Timeplate (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Vermilion Timeplate looks like a safety poster that learned manners. The canvas is a warm cream (`#F4EFE3`) from edge to edge, and on it sit only three voices: **vermilion** (`#E5502A`) shouts the headline in extra-heavy grotesk, **navy** (`#1A2B5E`) explains in bold, and warm grey fills in the small print. There is no black text anywhere on the cream.

The signature object is **the timeplate**: a smoked-glass rounded slab (`#242428` at 84%) that sits on top of photographs. Inside it the clock is set in *thin* weight at 44pt — the deliberate opposite of the heavy headlines — followed by a 2pt red vertical rule, then date and time zone, with the address underneath. Full-size plates close with a 0.5pt white-14% hairline and a footer row — company (12.5pt semibold) on the left, job number and bay (10.5pt, white 60%) on the right — so neither is ever truncated beside the clock. On hero moments the plate is wider than the photo it describes and overhangs both edges, so it reads as a physical stamp rather than a caption.

**Key Characteristics:**
- Cream canvas `#F4EFE3`; cards are a lighter cream `#FFFCF5` with a 0.5pt `#DFD7C5` hairline and no shadow
- Headlines: SF Pro heavy, 46–56pt, tracking −1.5 to −1.8, vermilion, tight leading
- Subheads directly under the headline: 17pt bold navy, no gap larger than 4pt
- Timeplate: smoked `#242428` @ 84%, 16pt radius, thin 44pt clock, 2pt `#E5372C` rule, white text at 100 / 72 / 62%
- Vermilion fills always carry navy labels and glyphs — buttons, selected chips, badges
- Floating cream tab dock with a raised vermilion shutter (navy ring + navy core)

## 2. Color Palette & Roles

### Voice colours
- **Vermilion** `#E5502A`: screen headlines, primary button fill, selected chip, "today" bar, leading figure, shutter. Never used for body text below 14pt.
- **Navy** `#1A2B5E`: subheads, row titles, labels on vermilion, icons, past data bars, section heads.
- **Secondary** `#7C786E`: descriptions, metadata values, captions. **Tertiary** `#A9A498`: disabled and placeholder only.

### Surfaces
- **Canvas** `#F4EFE3` — the only page background.
- **Surface** `#FFFCF5` — cards, unselected chips, circular icon buttons, tab dock.
- **Well** `#EAE3D2` — progress tracks. **Hairline** `#DFD7C5` (0.5pt) — card edges, row separators, dashed "upcoming" bars.

### Plate colours
- **Plate** `#242428` at 84% over photos, 92% when used as a stat slab on cream; 62% for on-photo chrome circles.
- **Plate rule** `#E5372C` — the 2pt vertical divider; also the 3pt tick beside the wordmark. A slightly cooler red than vermilion so it still reads against orange imagery.
- Plate text is white: 100% for time/date/company, 72% for address, 62% for zone and job line.

Contrast: Navy on Canvas 11.6:1; Navy on Vermilion 3.6:1 (bold ≥ 13.5pt only); Vermilion on Canvas 3.3:1 (display sizes ≥ 30pt only); Secondary on Surface 4.4:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 56pt | Heavy | −1.8 | Cover headline, 2 centred lines |
| Title | SF Pro | 46pt | Heavy | −1.5 | Screen titles, left aligned |
| Detail Title | SF Pro | 36pt | Heavy | −1.1 | Single shot name |
| Subhead | SF Pro | 17–19pt | Bold | 0 | Navy line under every headline |
| Plate Time | SF Pro | 44pt (24 compact) | Thin | −1.4 | The clock on a timeplate |
| Plate Figure | SF Pro | 76pt | Thin | −3 | Hero stat on a dark slab |
| Row Title | SF Pro | 16.5pt | Bold | 0 | List and card titles |
| Body / Meta | SF Pro | 15 / 13.5pt | Regular | 0 | Values, descriptions |
| Button | SF Pro | 18pt | Bold | +0.2 | Navy on vermilion |

Principles: weight is the hierarchy — Heavy on cream, Thin on smoked glass, nothing in between for numerals. Title Case for headlines and buttons, sentence case elsewhere. All digits use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Timeplate (regular)**: 14pt h / 10pt v padding, 16pt continuous radius, 0.5pt white 10% inner stroke. Row 1: time · 11pt · rule (2×36) · 11pt · date over zone · spacer · company over job (right aligned). Row 2: address, 14pt at 72%.
- **Timeplate (compact)**: for grid thumbnails — 24pt thin clock, 1.5×22 rule, 11.5pt date, 10pt place; 11pt radius; company block omitted.
- **Photo card**: Surface, 28pt radius, 8pt mat, photo radius 20pt, plate inset 10pt from the photo's bottom. Caption row beneath with title, grey meta and a 36pt vermilion capsule action.
- **Primary button**: 60pt tall, 22pt radius, vermilion fill, navy bold label centred (kept 52pt clear of each edge when an arrow is present, shrinking to 85% before it would touch it), optional navy `arrow.right.circle.fill` pinned 22pt from the trailing edge; shadow `vermilion 28% / r14 / y8`.
- **Chips**: 34pt capsules. Selected = vermilion + navy label; default = Surface + hairline + navy label.
- **Tab dock**: floating, 18pt side margins, 64pt tall, 26pt radius, Surface + hairline, shadow `navy 12% / r20 / y10`. Centre item is a 58pt vermilion shutter raised 10pt. Selected tab is vermilion, others navy 45%.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; cards 14pt apart; 26pt before each section head; 12pt from head to content.
- Headline starts 8–14pt under the top chrome; its navy subhead follows within 2–4pt; first content block 18pt later.
- Detail screens run the photo full-bleed under the status bar (404pt tall, bottom corners 32pt); the plate straddles the photo's bottom edge by 30pt and the title starts 50pt below.
- Bottom content inset ≥ 120pt so the dock or the sticky action never covers a card.

## 6. Data, Media & Interactive States

- **Hero stat slab**: plate-coloured card, thin 76pt figure, red rule, white label, vermilion delta capsule with navy text (`↗ 18% vs week 10`).
- **Bars**: 10pt-radius columns, 10pt gaps. Past days navy, today vermilion, upcoming days a 26pt dashed hairline outline with an en dash above. Value label above each bar, weekday below (today in heavy navy).
- **Pressed**: vermilion deepens to `#C93F1D`, scale 0.98. **Disabled**: Well fill, tertiary label.

## 7. Do's & Don'ts

**Do**
- Put navy on vermilion every time — labels, arrows, badge dots.
- Keep the clock thin and the headline heavy; the contrast between them is the identity.

**Don't**
- Don't set white text on vermilion or black text on cream.
- Don't use pure white or grey backgrounds; every surface is a cream.
- Don't add drop shadows to cards — hairlines only; shadows belong to the button, the dock and the plate.
- Don't use system `List`/`Form` grouped styles or large-title navigation bars.
