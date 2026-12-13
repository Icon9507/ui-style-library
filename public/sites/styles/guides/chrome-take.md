---
version: alpha
name: Chrome Take
description: "A pitch-black iOS style for generative video: true #000 canvas, one liquid-chrome edge that outlines the hero object on each screen, a condensed heavy wordmark and numerals, solid white pills for the single primary action, and a periwinkle-violet-orchid gradient reserved for the membership capsule and the 'now' data point. All colour comes from the footage itself."
colors:
  primary: "#FFFFFF"
  accent: "#8B3DFF"
  dark:
    canvas: "#000000"
    surface: "#0D0D0F"
    raised: "#17171A"
    panel-top: "#141416"
    panel-bottom: "#050506"
    hairline: "#27272C"
    ink: "#FFFFFF"
    secondary: "#8F8F98"
    tertiary: "#56565E"
    chrome-light: "#F4F4F6"
    chrome-mid: "#9A9AA2"
    chrome-shade: "#6C6C74"
    chrome-dark: "#1C1C20"
    violet: "#8B3DFF"
    orchid: "#E04FD2"
    periwinkle: "#6F7BFF"
typography:
  wordmark: { fontFamily: SF Pro Condensed, fontSize: 25px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.3px }
  title: { fontFamily: SF Pro Condensed, fontSize: 34px, fontWeight: 800, lineHeight: 1.05, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 50px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  figure-small: { fontFamily: SF Pro Condensed, fontSize: 30px, fontWeight: 800, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro Condensed, fontSize: 13px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.4px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  prompt: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 400, lineHeight: 1.3 }
  nav: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  row: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  filmstrip: 10px
  tile: 18px
  card: 24px
  hero: 26px
  action: 20px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  hero-padding: 20px
  card-padding: 18px
  tile-gap: 10px
  section-gap: 30px
  button-height: 56px
  chip-height: 30px
  tab-height: 58px
---

# Design System: Chrome Take (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Chrome Take is a dark screening room. The canvas is true black (`#000000`) so the display disappears and only two things glow: the footage, and a thin **liquid-chrome edge** — an angular sweep of white, steel and near-black that reads like light running round polished metal. The edge outlines exactly one object per screen: the prompt composer, the render-in-progress banner, the credit gauge, the preview frame.

Everything else stays quiet. Secondary cards are a barely-lifted `#0D0D0F` with a 0.5pt `#27272C` hairline. The primary action is always a solid white pill with black text. The only chroma in the chrome is a **periwinkle → violet → orchid** gradient, kept for the membership capsule, the upgrade link and the single "today" bar.

Type has two voices. **Condensed heavy SF Pro** is the poster voice: wordmark, scene titles in caps, big numerals, small tracked eyebrows. **Regular SF Pro** is the working voice: prompts, labels, metadata.

**Key Characteristics:**
- True black canvas `#000000`; no grey backgrounds, no blur behind content
- Chrome edge: 1.5–2pt angular gradient stroke (`#F4F4F6` · `#6C6C74` · `#1C1C20` · `#9A9AA2` · `#FFFFFF`), rotated −24°, on one hero per screen
- Hero panels fill `#141416 → #050506` top to bottom, 26pt continuous radius
- Condensed 800-weight caps for wordmark, titles and figures
- White capsule = primary action; chrome-edged dark tile = secondary action
- Gradient capsule (`#6F7BFF → #8B3DFF → #E04FD2`) for PRO only

## 2. Color Palette & Roles

### Ink
- **Ink** `#FFFFFF`: wordmark, titles, figures, active filter, primary pill fill.
- **Secondary** `#8F8F98`: metadata, eyebrows, prompt description, units.
- **Tertiary** `#56565E`: inactive filters, unselected tab icons, inactive bar values.

### Surfaces
- **Canvas** `#000000` — the only background.
- **Surface** `#0D0D0F` — stat tiles, chart card, spec cells, preset capsules.
- **Raised** `#17171A` — tab capsule.
- **Panel** `#141416 → #050506` — chrome-edged heroes only.
- **Hairline** `#27272C` (0.5pt) — quiet card borders; thumbnails use white 10%.

### Chrome
A nine-stop angular gradient: `#F4F4F6`, `#6C6C74`, `#1C1C20`, `#9A9AA2`, `#FFFFFF`, `#4A4A52`, `#1C1C20`, `#C9C9D0`, `#F4F4F6`. Used as stroke only — borders, ring progress, the play-button ring. Linear two-stop versions (`#D8D8DE → #5A5A62`) fill chart bars and meters.

### Accent discipline
- **Violet** `#8B3DFF`: the text cursor in the composer and the condensed `MAX ›` upgrade link.
- **Gradient** periwinkle/violet/orchid: PRO capsule; the current-day bar. Nothing else.
- No red/green status colour. Progress is chrome; emphasis is white.

Contrast: Ink on Canvas 21:1; Secondary on Canvas 6.6:1; Tertiary is for inactive, non-essential labels only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Condensed | 25pt | 800 | +0.3 | Centred product name, caps |
| Title | SF Pro Condensed | 34pt | 800 | 0 | Scene title on detail, caps |
| Figure | SF Pro Condensed | 46 / 36 / 30pt | 800 | 0 | Credits, gauge percent, stat tiles |
| Eyebrow | SF Pro Condensed | 12–13pt | 700 | +1.3 | `NEW SCENE`, `CREDITS`, spec keys |
| Section | SF Pro | 20pt | 600 | 0 | `Continue`, `Looks`, filter tabs |
| Prompt | SF Pro | 19pt | 400 | 0 | Composer text, 4pt line spacing |
| Button | SF Pro | 17pt | 600 | 0 | Pill and tile actions |
| Body | SF Pro | 15.5pt | 400 | 0 | Prompt recap in secondary |
| Meta | SF Pro | 11.5–13pt | 400 | 0 | Model · ratio, captions |
| Badge | SF Pro | 11pt | 600 | 0 | Duration badges, monospaced digits |

Principles: condensed is for names and numbers, never for sentences. All-caps appears only in condensed. Every numeral that can change uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Composer (hero)**: panel gradient, 26pt radius, 2pt chrome edge, 20pt padding, soft violet shadow (`#8B3DFF` 16% / r30 / y14). Rows: eyebrow + credit cost → prompt with violet cursor → parameter chips → 52pt circular attach button + white `Create Scene` pill.
- **Chrome banner**: 76pt tall, 22pt radius, 1.5pt chrome edge; 44pt chrome ring progress with condensed percent, title, frame count, glass dismiss button.
- **White pill**: full capsule, 52–56pt tall, `#FFFFFF`, black 17pt semibold label with optional trailing glyph. One per screen.
- **Chrome tile button**: 56pt, 20pt radius, panel fill, 1.5pt chrome edge, white label — the secondary action beside a white pill.
- **PRO capsule**: 32pt tall, gradient fill, crown glyph + bold 12pt label, top-right on every tabbed screen.
- **Footage tile**: 18pt radius, white 10% hairline, 78pt bottom black scrim (0 → 82%) under the title, duration badge (black 55% capsule) in a corner.
- **Tab capsule**: floating, centred, three 60×46pt icon slots inside 6pt padding; no labels. Sits on a canvas-black fade so scrolled content dissolves beneath it.
- **Nav chrome**: no navigation bar. Two-bar menu glyph left, title centred, PRO right. Detail swaps to a grey `xmark` and the violet `MAX ›`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; hero padding 20pt; quiet card padding 14–18pt; tile and card gap 10pt; section gap 30pt.
- The hero sits 18pt below the top bar and is always the first object on screen.
- Bottom inset ≥ 120pt on tabbed screens; detail pins its action pair over a black fade.
- Radii step down with importance: 26 hero → 24 card → 20 action → 18 tile → 10 filmstrip.

## 6. Data, Media & Interactive States

- **Credit gauge**: 112pt ring, 11pt chrome stroke over a white 7% track, round cap, condensed percent centred; condensed 46pt balance beside it, always on one line.
- **Week bars**: seven columns, 7pt radius, chrome linear fill; today uses the accent gradient with white labels, others tertiary values. Bar height maps linearly to seconds, max 96pt.
- **Preview**: 300pt frame, 2pt chrome edge, 68pt blurred play disc with chrome ring, timecodes bottom-left/right.
- **Filmstrip**: eight frames, 2pt gaps, 10pt radius; frames after the playhead drop to 50% opacity; playhead is a 4×58pt white capsule.
- **Pressed**: scale 0.97, no colour change. **Disabled**: 40% opacity. **Selected**: white text or chrome ring, never a tint.

## 7. Do's & Don'ts

**Do**
- Keep the canvas true black and let footage supply the colour.
- Give each screen exactly one chrome-edged hero and one white pill.
- Set names and numbers in condensed heavy; set sentences in regular SF Pro.

**Don't**
- Don't put the chrome edge on every card — it stops being a signature.
- Don't use violet or the gradient for buttons, charts in general, or body text.
- Don't add grey page backgrounds, large-title nav bars or system grouped lists.
- Don't use red/green status colours or coloured shadows other than the faint violet under a hero.
