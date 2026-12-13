---
version: alpha
name: Dune Murmur
description: "A night-time voice-notes style: near-black canvas, paper-cut dune strata in coal, slate and warm taupe that cast soft shadows on one another, frosted glyph tiles, heavy white SF Pro headlines, graphite cards with white glyphs, and a single off-white action slab. No hue anywhere — warmth comes only from taupe and a sand accent."
colors:
  primary: "#F2F2EF"
  accent: "#B8AE9C"
  dark:
    canvas: "#0B0B0C"
    surface: "#1C1C1E"
    surface-raised: "#26272A"
    well: "#141416"
    hairline: "#FFFFFF14"
    ink: "#F5F5F2"
    secondary: "#A6A6A8"
    tertiary: "#6C6C70"
    slab: "#F2F2EF"
    slab-ink: "#0B0B0C"
    sand: "#B8AE9C"
    taupe: "#77726A"
    slate: "#2C3239"
    coal: "#121315"
    glass: "#FFFFFF21"
typography:
  hero: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  screen-title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.5px }
  card-title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.4px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bar: 9px
  tile: 18px
  slab: 20px
  card: 22px
  hero-card: 28px
  dock: 30px
  glyph-tile: 26%
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 28px
  slab-height: 56px
  tile-height: 72px
  row-height: 74px
  dock-height: 76px
---

# Design System: Dune Murmur (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Dune Murmur looks like a desert at night seen from above, cut out of heavy matte paper. The canvas is near-black (`#0B0B0C`), and wherever the product wants emotion it reveals the **dune strata**: seven broad, slow sine-curved bands stacked from top to bottom, alternating coal, blue-leaning slate and one warm taupe band, each dropping a deep soft shadow onto the band beneath.

Everything else stays quiet. Type is SF Pro only — **heavy and white** for headlines, regular for support. Objects are borderless graphite rounded rectangles (`#1C1C1E`) with solid white SF Symbols; on top of strata they become **frosted tiles** (white 13%, 0.5pt white 16% rim).

One loud element per screen: the **off-white slab** (`#F2F2EF`, 20pt radius, 56pt tall, black label). It is the Continue button, the stop button, the selected segment, today's bar and the dock microphone — the thing to touch or the thing happening now.

**Key Characteristics:**
- Paper-cut dune strata: 7 bands, coal / slate / taupe, shadow `black 62% / r22 / y13`, lit lower lip
- Frosted glyph tile: rounded square (radius 26% of side), white 13% fill, white 16% rim, white glyph
- Monochrome plus warmth: sand `#B8AE9C` is the only accent, used for live dots and small labels
- Page dots with an elongated 38×8 active pill; waveforms as rounded bars

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#F5F5F2`: headlines, glyphs, primary values.
- **Secondary** `#A6A6A8`: metadata, unselected segment labels, transcript copy that is not current.
- **Tertiary** `#6C6C70`: timestamps, counts, unselected tab items, empty checkbox rings.
- **Slab** `#F2F2EF` with **Slab Ink** `#0B0B0C`: the single primary action and every "selected / now" fill.

### Surfaces
- **Canvas** `#0B0B0C` — the only page background.
- **Surface** `#1C1C1E` — cards, folder tiles, note rows, circular buttons.
- **Surface Raised** `#26272A` — glyph tiles inside rows, inactive bars, secondary square button.
- **Well** `#141416` — the track behind a segmented switch.
- **Hairline** white 8%, 0.5pt — only as an inner separator or a rim on floating objects.

### Strata
- **Coal** `#121315`→`#24272B`, **Slate** `#1F2429`→`#363D45`, **Taupe** `#4C4944`→`#8A857C`, over a taupe ground `#6B675F`→`#8F897E`. Each band lightens toward its lower lip.

### Accent discipline
- **Sand** `#B8AE9C`: live recording dot, current transcript timestamp, small status labels, summary numerals, metric glyphs. Never a button fill.
- **Taupe** `#77726A`: one secondary emphasis in data (the peak bar, the active speaker avatar).
- No red, green or blue anywhere; growth is an arrow glyph on a frosted capsule, not a colour.

Contrast: Ink on Canvas 18.4:1; Secondary on Surface 7.0:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 56pt | 800 | −1.5 | Hero stat numerals; units 22pt 700 at 75% |
| Screen Title | SF Pro | 34pt | 800 | −0.8 | "Your notes", "Insights" |
| Hero | SF Pro | 32pt | 800 | −0.6 | Onboarding headline, note title on strata |
| Card Title | SF Pro | 24pt | 800 | −0.4 | Live card title, metric values (26pt) |
| Section | SF Pro | 20pt | 700 | 0 | Group heads with a 15pt secondary trailing link |
| Row Title | SF Pro | 16pt | 600 | 0 | Folder and note names |
| Body | SF Pro | 15pt | 400 | 0 | Summary points, transcript, +3pt line spacing |
| Meta | SF Pro | 13–14pt | 400–600 | 0 | Durations, word counts, dates |
| Tab | SF Pro | 11pt | 600 | 0 | Dock labels |

Principles: two weights do the work — 800 says it, 400 explains it. Sentence case everywhere, no all-caps eyebrows. All timers, counts and percentages use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Dune field**: a `Shape` that fills from the top edge down to `y = h·(base + tilt·t + amp·sin(2π·cycles·t + phase))`, drawn back to front for 7 bands with bases 0.90 → 0.06, amplitude 3–4.5% of height and roughly one cycle per width. Card-sized fields use shadow radius 12–16 and their own `phase` shift.
- **Legibility veil**: black gradient over the field, 0–15% top → 42–55% bottom; the detail hero ends in solid Canvas.
- **Glyph tile**: 80pt on onboarding, 44–46pt in app. Frosted on strata, `#26272A` on cards.
- **Slab**: 56pt tall, 20pt radius, full width; an optional 16pt glyph sits 8pt left of the label. A 56pt square companion in Surface Raised may sit 10pt to its right.
- **Hero card**: 204–216pt tall, 28pt radius, strata inside, 0.5pt white 10% rim, 18pt padding; status row on top, title and data pinned to the bottom.
- **Note row**: 74pt tall, 20pt radius; 46pt glyph tile; line one is the title with the time right-aligned on its baseline, line two is `duration · words` then a sand status label, never truncated.
- **Dock**: floating, 16pt side margins, 76pt tall, 30pt radius, `#1A1A1C`, white 9% rim, shadow `black 60% / r24 / y12`; four items around a 58pt Slab microphone circle.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 18pt; gap between cards and grid tiles 12pt; section gap 28pt.
- The detail player card overlaps the hero by 34pt, anchoring the page to the strata.
- Bottom content inset ≥ 120pt so nothing hides behind the dock or the action bar.
- The dock and the detail action bar sit on a Canvas fade (transparent → 94% within the first third → solid), starting 28pt above them, so scrolled content dissolves instead of slicing past their edges.
- Segmented range labels (Week / Month / Year) and stat values are fixed-size and never truncate; paired metric tiles share a 20pt icon box so their heights match.
- One dune field per screen, never two.

## 6. Data, Media & Interactive States

- **Waveform**: 26–44 rounded bars, bar width 46% of its slot, heights 12–100%; played bars Ink, remaining white 22%.
- **Daily bars**: 28pt wide, 9pt radius, max height 92pt; today is Slab, the weekly peak is Taupe, others Surface Raised; value above in 11pt, weekday letter below. Zero shows a 6pt stub and an en dash.
- **Strata share bar**: 18pt tall, 6pt-radius segments with 3pt gaps, ordered Slab → Sand → Taupe → Slate from largest to smallest; legend rows repeat the 10pt swatch, duration and percentage.
- **Live state**: 8pt sand dot plus the label "Recording now"; the current transcript line gets a Surface card and a sand timestamp, earlier lines stay on bare canvas in Secondary.
- **Pressed**: scale 0.98; **disabled slab**: `#5A5A5C` fill, `#1C1C1E` label.

## 7. Do's & Don'ts

**Do**
- Keep the strata slow and wide — about one undulation per screen width, with deep soft shadows.
- Let exactly one warm taupe band show through the dark ones; it is what makes the scene feel lit.
- Reserve the off-white slab for the single most important action or the current state.

**Don't**
- Don't introduce hue: no blue links, red record buttons or green deltas.
- Don't outline cards or give them shadows; only floating objects get a rim.
- Don't use system `List`/`Form` styles or a standard tab bar.
