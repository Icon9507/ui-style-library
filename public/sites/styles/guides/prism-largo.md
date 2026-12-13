---
version: alpha
name: Prism Largo
description: "A gallery-white classical streaming style: geometric Avenir Next in confident demi-bold, performer names always in italic, square-cornered album art, a dim 'concert hall' hero behind the featured record, four two-tone gradient blocks that act as both shortcuts and the category colour system, and one full-bleed painted prism of angular facets with a dark umber mood dial at its centre."
colors:
  primary: "#0E0E10"
  accent: "#F0387F"
  light:
    canvas: "#FFFFFF"
    band: "#F1F1F5"
    tile: "#F0F0F4"
    field: "#E6E7EB"
    hairline: "#E2E2E7"
    ink: "#0E0E10"
    text: "#2A2A2E"
    secondary: "#6F6F76"
    tertiary: "#9C9CA3"
    stage: "#2B2A2D"
    umber: "#4A2E22"
    dial-ring: "#FFD9C7"
    coral-from: "#FF7A59"
    coral-to: "#F0387F"
    violet-from: "#6B3DF0"
    violet-to: "#B45CF5"
    amber-from: "#FF8A3C"
    amber-to: "#F4573B"
    mint-from: "#14C9A5"
    mint-to: "#3FE0C8"
    delta: "#E2366F"
  dark:
    canvas: "#121214"
    band: "#0A0A0C"
    tile: "#1F1F23"
    field: "#2A2A2F"
    hairline: "#303036"
    ink: "#F5F5F7"
    text: "#DEDEE3"
    secondary: "#A0A0A8"
    tertiary: "#6D6D75"
    stage: "#1C1B1E"
    umber: "#3A241B"
    dial-ring: "#FFD9C7"
    delta: "#FF5C8F"
typography:
  display: { fontFamily: Avenir Next, fontSize: 33px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  figure: { fontFamily: Avenir Next, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  hero-title: { fontFamily: Avenir Next, fontSize: 21px, fontWeight: 600, lineHeight: 1.25 }
  section: { fontFamily: Avenir Next, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: Avenir Next, fontSize: 15px, fontWeight: 600, lineHeight: 1.3 }
  performer: { fontFamily: Avenir Next, fontSize: 14.5px, fontWeight: 500, fontStyle: italic, lineHeight: 1.3 }
  meta: { fontFamily: Avenir Next, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: Avenir Next, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1px }
rounded:
  art: 0px
  tile: 4px
  chip: 3px
  bar: 3px
  segmented: 5px
  pill: 9999px
  disc: 9999px
spacing:
  margin: 16px
  shelf-gap: 16px
  tile-gap: 8px
  tile-height: 54px
  section-band: 8px
  row-height: 48px
  play-disc: 46px
  dial: 120px
---

# Design System: Prism Largo (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Prism Largo is a record shop with gallery lighting. The room is pure white (`#FFFFFF`) and almost entirely undecorated: no cards, no shadows on content, no rounded thumbnails. Album covers hang **square-cornered** like prints, and the type beneath them does the talking — a geometric sans (Avenir Next) in demi-bold for the work, and **italic for every human being who performs it**. That roman/italic split is the system's quiet backbone.

Colour arrives in exactly three places. First, the **stage hero**: a dim charcoal band (`#2B2A2D`) washed with a blurred tint of the featured cover, the record floating on it with a deep shadow and a white play disc in the corner. Second, the **gradient blocks**: four two-tone squares — coral, violet, amber, mint — with thin white line glyphs, fused to a pale grey label slab. One palette, three jobs: shortcuts, album actions, era legend. Third, the **prism**: a full-bleed field of angular facets (peach, amber, hot pink, teal, indigo) scored with slanted painted streaks, with a dark umber dial in the middle. It appears whole on the mood screen and as a small strip in stats — nowhere else.

**Key Characteristics:**
- Square album art (0pt radius); everything else caps at a 4pt radius
- Stage hero: charcoal + blurred cover tint + bottom scrim, white title, white italic performer
- White circular play disc (46pt hero, 32pt on shelf covers) with black glyph and soft shadow
- Gradient block + grey slab tiles, 54pt tall, 2 columns, 8pt gutter
- Prism facet field with slanted streaks; umber `#4A2E22` dial ringed in peach `#FFD9C7`

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#0E0E10`: titles, section heads, selected tab, play glyph.
- **Text** `#2A2A2E`: movement names, "Show More" links, durations of emphasis.
- **Secondary** `#6F6F76`: italic performer lines on white, legends, units.
- **Tertiary** `#9C9CA3`: unselected tabs, Roman movement numerals, date eyebrows.
- **Tile** `#F0F0F4`, **Field** `#E6E7EB`, **Band** `#F1F1F5`, **Hairline** `#E2E2E7` (0.5pt): slabs, tracks, dividers, row rules.

### Stage
- **Stage** `#2B2A2D` under a 40pt-blurred diagonal tint taken from the cover's two dominant colours (55% → 10% → 28%), then a clear-to-black-45% scrim from centre to bottom. Text on stage is white; meta is white 62%.

### Category gradients (always top-left → bottom-right)
- **Coral** `#FF7A59 → #F0387F` — Journal, Romantic, progress, peak bar; flat **Delta** `#E2366F` marks the playing row and weekly change.
- **Violet** `#6B3DF0 → #B45CF5` — Curated by Artists, Baroque, Download.
- **Amber** `#FF8A3C → #F4573B` — Originals, 20th Century, Booklet.
- **Mint** `#14C9A5 → #3FE0C8` — Playlists for You, Classical era, Radio.

### Prism
Facets: amber `#C98A5E→#F0A45C`, pink-orange core `#F46AA6→#FF9466→#E83E8C`, teal `#3D8C97→#5A86A8`, indigo `#4B3FA6→#8A3FB0`. Streaks are white or the facet highlight at 5–21% opacity.

Contrast: Ink on Canvas 19.3:1; Secondary on Canvas 5.0:1; white on Stage 14.1:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | Avenir Next | 33pt | Bold | 0 | Cover statement, white on prism |
| Figure | Avenir Next | 52pt | Bold | 0 | Listening hours; units 20pt demi secondary |
| Hero Title | Avenir Next | 21–22pt | Demi | 0 | Album on the stage, 2 lines max |
| Section | Avenir Next | 19pt | Demi | 0 | Shelf heads; paired with 14pt medium link |
| Performer | Avenir Next | 13–14.5pt | Medium Italic | 0 | Artists, ensembles, work subtitles |
| Meta | Avenir Next | 13.5pt | Medium | 0 | Durations, percentages (monospaced digits) |
| Eyebrow | Avenir Next | 10–11pt | Bold | +1.0 | Caps chips and date ranges only |

Principles: roman names the music, italic names the people. Title Case for section heads and tiles. All-caps is reserved for tiny tracked eyebrows and the dial ("PICK MOOD"). If Avenir Next is unavailable, fall back to the system sans — never a serif.

## 4. Component & Surface Craft

- **Stage hero**: full-width, no radius. Top row: white label left, frosted caps chip right. Cover 196–204pt centred, shadow `black 40% / r22 / y12`. Bottom row: title + italic performer left, play disc bottom-right, 16pt insets.
- **Play disc**: white circle, black `play.fill` nudged 3.5% right for optical centring, shadow `black 22% / r8 / y3`.
- **Gradient tile**: 58×54pt gradient block with a 24pt regular-weight white line glyph, joined to a `#F0F0F4` slab holding a 13pt demi label; the pair is clipped to a 4pt radius. On album pages it turns vertical, four across.
- **Movement row**: 48pt tall; 24pt numeral column (Roman, bold, tertiary), title, duration, ellipsis. Hairline on top starting at 36pt. Playing row swaps the numeral for four coral equaliser bars and tints the title Delta pink.
- **Mood dial**: 120pt umber disc, 7pt peach ring, 164pt white-18% halo, a 3pt white progress arc on a 149pt orbit, two stacked bold caps lines. The four mood words (Radiant, Tender, Still, Stormy) sit on open facets around the dial — Still on the upper-left indigo facet — and never under the headline block.
- **Album art label**: 8pt bold tracked caps in the top-left corner; artwork linework (cello strings, wave lines) starts below or clear of it, never running through the label.
- **Tab bar**: flat white, 0.5pt top hairline, five items; selected = Ink + bold weight, others Tertiary. No pill, no tint.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt everywhere; shelves scroll edge-to-edge with 16pt leading inset and 16pt gaps.
- A section is: head → 14pt → content → 24pt → 8pt band → 24pt → next head.
- Radii are deliberately tiny (0 / 3 / 4pt). Only the play disc, the dial and the cover CTA pill are round.

## 6. Data, Media & Interactive States

- **Daily bars**: seven flexible columns, 3pt radius, max 118pt. Resting bars use a pale coral-to-pink tint (`#FFC9B8 → #F9B4CF`); the peak day takes the full Coral gradient, a bold value label above and a bold Ink weekday below.
- **Era bar**: one 30pt-tall stacked strip of the four category gradients with 2pt white gaps, 4pt outer radius; legend in a 2-column grid with 12pt gradient swatches and right-aligned percentages.

## 7. Do's & Don'ts

**Do**
- Set every performer, ensemble and work subtitle in italic; keep works and albums roman demi-bold.
- Keep covers square and let the last one in a shelf bleed off the right edge.
- Keep the prism rare: one full-bleed screen, one small strip.

**Don't**
- Don't wrap sections in rounded cards or add drop shadows to white-canvas content.
- Don't round album art or use radii above 4pt on rectangular elements.
- Don't put text on gradient blocks — glyphs only; labels live on the grey slab.
- Don't tint the tab bar selection — black and bold is the whole state.
