---
version: alpha
name: Skywash Vessel
description: "A soft, airy iOS style for a screen-time companion: a periwinkle dusk that washes down into an ice-blue canvas, bold centred SF headlines in near-black, one saturated sky blue for every number and every action, and a tall rounded 'vessel' — pale track, solid fill rising from the base — that turns time into a level you can read at a glance. Slate-grey gradient bars carry history; blue is reserved for today."
colors:
  primary: "#2E9BFF"
  accent: "#5B57C9"
  light:
    canvas: "#EAF1FB"
    dusk: "#A9AEF0"
    haze: "#C6D9F8"
    surface: "#FFFFFF"
    blue: "#2E9BFF"
    blue-deep: "#1F7FF0"
    blue-light: "#4FB0FF"
    track: "#C8E0FB"
    wash: "#DCEAFB"
    indigo: "#5B57C9"
    ink: "#0B0C10"
    text: "#1D2330"
    secondary: "#5D6675"
    tertiary: "#98A2B1"
    hairline: "#D5E0EF"
    slate-top: "#8C9097"
    slate-bottom: "#C9CDD3"
    toggle-off: "#D3DBE7"
typography:
  headline: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  figure-mid: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bar: 7px
  vessel-small: 13px
  vessel: 22px
  button: 22px
  card: 26px
  hero-card: 28px
  app-tile: 27%
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  row-padding: 16px
  card-gap: 14px
  section-gap: 28px
  button-height: 58px
  tab-height: 64px
  vessel-width: 112px
  vessel-height: 214px
---

# Design System: Skywash Vessel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The sample product is **Offhour**, a fictional screen-time shield.

## 1. Visual Theme & Atmosphere

Skywash Vessel looks like early evening seen through frosted glass. The top of every screen carries a **periwinkle dusk** (`#A9AEF0`) that drains diagonally through a hazy blue (`#C6D9F8`) into an ice-blue canvas (`#EAF1FB`) within the first 360pt. A faint white bloom sits in the top-right corner. Nothing else in the system is decorative: the sky is the mood, and everything on top stays plain.

The signature object is **the vessel** — a tall, generously rounded column with a pale blue track (`#C8E0FB`) and a flat, saturated fill (`#2E9BFF`) rising from the bottom. It has no gradient, no gloss, no border. Above it sits a single large blue numeral in SF Pro Rounded. The vessel is the answer to "how much?" everywhere: as a slider on the limit editor, as a guess-versus-actual pair on Insights, as a white-on-blue countdown inside the live session card, and miniaturised as the product mark on the cover.

**Key Characteristics:**
- Periwinkle-to-ice sky wash on the top 360pt, its lower half feathered to transparent so it melts into the flat `#EAF1FB` canvas with no visible edge
- The vessel: pale track + flat blue fill from the base, 22pt continuous radius, no stroke
- Large SF Pro Rounded numerals in sky blue; units set at ~55% of the numeral size
- One full-width blue button, 58pt tall, 22pt radius, soft blue glow beneath
- History is slate grey (vertical gradient bars); today is the only blue bar
- Indigo (`#5B57C9`) appears only as the secondary illustration colour, never on controls

## 2. Color Palette & Roles

### Sky & surfaces
- **Dusk** `#A9AEF0` → **Haze** `#C6D9F8` → **Canvas** `#EAF1FB`: the backdrop gradient, top-leading to bottom.
- **Surface** `#FFFFFF`: cards, the tab capsule, the selected segment.
- **Hairline** `#D5E0EF` (0.5pt): row separators only, inset to the text edge.

### Blue (the only action colour)
- **Blue** `#2E9BFF`: button fill, vessel fill, hero numerals, toggle on, selected tab, today's bar, links.
- **Track** `#C8E0FB`: the empty part of a vessel on canvas.
- **Wash** `#DCEAFB`: vessel track on white cards, progress troughs, chip backgrounds, selected-tab well.

### Ink
- **Ink** `#0B0C10`: headlines, row titles, chrome glyphs.
- **Text** `#1D2330`: ledes and values — helper copy is dark, not grey.
- **Secondary** `#5D6675`: captions, labels under figures.
- **Tertiary** `#98A2B1`: reassurance footnotes, axis labels, pickup counts.

### Supporting
- **Indigo** `#5B57C9`: illustration tiles and orbit arcs on the cover, one schedule icon.
- **Slate** `#8C9097` → `#C9CDD3`: historic bars, top-to-bottom.

Contrast: Ink on Canvas 17.2:1; Text on Canvas 13.9:1; white on Blue 2.9:1 — button labels are therefore 19pt semibold or larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Headline | SF Pro | 31pt | 700 | −0.6 | Centred flow headline, 2 lines |
| Title | SF Pro | 28pt | 700 | −0.5 | Left-aligned screen title, detail question |
| Figure | SF Pro Rounded | 54pt | 700 | −1.0 | Hero time; `h`/`m` units at 30pt |
| Section | SF Pro | 20pt | 700 | −0.3 | Group heads, with a 15pt blue link at right |
| Button | SF Pro | 19pt | 600 | 0 | Primary button label |
| Lede | SF Pro | 17pt | 400 | 0 | Centred helper copy under a headline |
| Row Title | SF Pro | 17pt | 600 | 0 | Schedule and app names |
| Body | SF Pro | 15pt | 500 | 0 | Time windows, captions |
| Chip / Tab | SF Pro | 13.5 / 11pt | 600 | 0 | Capsule chips, tab labels |

Principles: rounded design is reserved for numbers; words are always standard SF Pro. Sentence case throughout, no all-caps labels. Times and durations use `.monospacedDigit()` in rows.

## 4. Component & Surface Craft

- **Vessel**: track rectangle with a bottom-aligned fill, clipped to a continuous rounded rectangle. Standard 112×214pt at 22pt radius; compact 46×150pt at 13pt; live-card 64×132pt at 16pt in white over 28% white. When adjustable, a 34×4pt white grab line sits 12pt below the fill's top edge and a `hand.point.up.left.fill` glyph rests beside the level.
- **Primary button**: full width, 58pt tall, 22pt continuous radius, flat Blue, shadow `blue 28% / r16 / y8`. One per screen, always the lowest element.
- **Live session card**: Blue Light → Blue Deep gradient, 28pt radius, 20pt padding. Status dot + label, 46pt rounded countdown, caption, two translucent white chips; a white vessel on the right.
- **Card**: white, 26pt radius, no border, shadow `#4A6FA8 8% / r18 / y8`. Row lists use 0 padding with 16pt row insets.
- **App tile**: squircle at 27% radius, vertical two-stop gradient, white SF Symbol at 44% of the tile. Shielded state: saturation 0.55, opacity 0.8, 20pt blue lock badge with a 2pt canvas ring at bottom-right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 20pt; row inset 16pt; card gap 14pt; section gap 28pt; section head to card 12pt. Schedule rows use 10pt vertical padding so the shielded strip clears the tab bar. Status chips keep their copy on one line, never truncated.
- Flow screens (cover, detail) are a single non-scrolling column: chrome → headline → lede → flexible space → hero object → flexible space → controls → button. The hero is always horizontally centred.

## 6. Data, Media & Interactive States

- **Week bars**: 26pt wide, 7pt radius, slate vertical gradient; today's bar uses the blue gradient and a bold blue weekday letter. A 1pt dashed tertiary goal line runs across with its label at the right end; bars leave a 48pt gutter for it.
- **Guess vs. actual**: two compact vessels on one scale; the guess uses a lighter blue (`#9CCBFA`), the actual uses Blue.
- **Toggle**: 50×30pt capsule, Blue when on, `#D3DBE7` when off, white knob with a 1pt soft shadow.

## 7. Do's & Don'ts

**Do**
- Express every duration as a level in a vessel with one large blue numeral above or beside it.
- Keep fills flat and tracks pale; let the sky wash be the only large gradient on canvas.
- Use slate for the past and blue for now.
- End each flow screen with a single wide blue button and, if needed, one tertiary reassurance line.

**Don't**
- Don't introduce red, orange or green for limits, overages or streaks — the system never scolds.
- Don't outline cards or vessels; depth comes from the faint shadow and the track colour.
- Don't use indigo on buttons, toggles or text; it belongs to illustration.
- Don't use system `List`/`Form` styling, large navigation titles or more than one primary button per screen.
