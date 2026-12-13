---
version: alpha
name: Honey Vigil
description: "A candle-lit, dark-only iOS style for story and study apps: true black canvas, flat graphite cards with no borders, one honey-yellow that fills every action slab, badge and selected ring, bold white SF Pro headlines, and a warm ember glow resting on the floor of every screen. Artwork is painted in Canvas — a low sun, layered ridges and a small silhouette — and always melts into the black below it."
colors:
  primary: "#FFD54A"
  accent: "#C8650F"
  dark:
    canvas: "#000000"
    surface: "#1D1D20"
    surface-high: "#29292D"
    hairline: "#38383D"
    honey: "#FFD54A"
    honey-deep: "#F0B323"
    honey-ink: "#1A1403"
    honey-muted: "#4A4530"
    ember: "#C8650F"
    text: "#FFFFFF"
    secondary: "#A9A9AF"
    tertiary: "#6D6D74"
    halo-outer: "#4A3F1C"
    halo-inner: "#8C7430"
    sun-core: "#FFF6D8"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  screen-title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  figure: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.6px }
  card-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.9px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  chip: 9px
  highlight: 10px
  card: 14px
  button: 16px
  hero: 20px
  tab-bar: 26px
  badge: 9999px
  radio: 9999px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 10px
  section-gap: 26px
  button-height: 56px
  plan-height: 72px
  segment-height: 3.5px
  tab-inset-bottom: 120px
---

# Design System: Honey Vigil (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Honey Vigil is a room with the lights off and one candle on the floor. The canvas is **true black** (`#000000`) — not charcoal, not navy — so the OLED panel disappears and everything else appears to float. Three things live on it: **graphite cards** (`#1D1D20`) that are flat, borderless and shadowless; **honey slabs** (`#FFD54A`) carrying near-black ink; and the **ember** — a soft orange radial glow (`#C8650F`) that sits half below the bottom edge of every screen, as if the primary button were warming the floor beneath it.

The signature is that pairing: a full-width honey button standing on its own ember. Honey is the only chromatic colour in the interface, and it means exactly one thing — *this is lit*: the action, the selected plan, the kept day, the chapter now playing.

Imagery is painted, never photographed. A Canvas scene — dusk gradient sky, a blooming low sun, two or three sine ridges and one small silhouette (an olive tree, a boat, a tent) — always fades to black along its bottom edge so headlines can sit on it without a scrim box.

**Key Characteristics:**
- Pure black canvas `#000000`; flat graphite cards `#1D1D20`, 14pt continuous radius, no border, no shadow
- One honey yellow `#FFD54A` for button fills, badges, selected rings, progress and deltas; ink on honey is `#1A1403`
- Ember floor glow: radial `#C8650F` 75% → 0%, 380×260pt ellipse, centred, pushed 130pt below the bottom edge
- Full-width honey button, 56pt tall, 16pt radius, centred label + trailing arrow at 24pt inset
- Thin segmented bars (3.5pt capsules, 5pt gap) for steps and episodes; current = white, done = honey, rest = white 22%

## 2. Color Palette & Roles

### Ground
- **Canvas** `#000000` — every screen, edge to edge.
- **Surface** `#1D1D20` — cards, rows, chips, tab bar, round icon buttons.
- **Surface High** `#29292D` — the selected card's fill, small play buttons, empty bars.

### Light
- **Honey** `#FFD54A` — primary button, highlight strip, badges, selected ring and radio, streak pill, today's bar, eyebrow line above a title.
- **Honey Ink** `#1A1403` — all text and glyphs on honey. Never white on honey.
- **Ember** `#C8650F` — floor glow only. Never a fill, never text.

### Text
- **Text** `#FFFFFF` — headlines, card titles, row values, icons.
- **Secondary** `#A9A9AF` — subtitles, card notes, units, inactive tab labels.
- **Tertiary** `#6D6D74` — unselected radio rings, bar value labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 700 | −0.6 | Two-tone milestone headline (honey line + white line) |
| Title | SF Pro | 31pt | 700 | −0.5 | Cover headline, story title |
| Screen Title | SF Pro | 27pt | 700 | −0.4 | Greeting, tab root title |
| Section | SF Pro | 21pt | 700 | 0 | Group headings, verse pull-quote |
| Figure | SF Pro | 34pt | 700 | −0.6 | Stat numerals, monospaced digits; unit in 15pt 600 secondary |
| Card Title | SF Pro | 16.5–17pt | 700 | 0 | Option cards, plan names |
| Button | SF Pro | 17pt | 600 | 0 | Honey button label |
| Badge | SF Pro | 10.5pt | 700 | +0.9 | Uppercase capsule badges |

Principles: weight does the work, not size — titles are bold, everything else regular or semibold. Uppercase is reserved for honey badges and the single reassurance line under the cover button. Numerals always use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Honey button**: 56pt tall, 16pt continuous radius, flat `#FFD54A`. Label centred in Honey Ink; `arrow.right` pinned 24pt from the trailing edge. No shadow — the ember beneath is its shadow. Disabled: 45% opacity.
- **Option card**: Surface, 14pt radius, 16pt padding. Outline SF Symbol top-left (21pt), radio top-right (24pt), bold title 12pt below, grey note 3pt below that. Selected: Surface High fill, 1.5pt honey ring, icon turns honey.
- **Plan card**: 72pt tall. Radio · name (17pt bold) with optional price line · right column of two stacked price lines, left-aligned at 104pt width. The chosen plan gets the honey ring and a capsule badge offset 48pt in, straddling the top edge by 9pt.
- **Story hero**: painted scene, 20pt radius, 248pt tall; honey badge and duration pill on top, title + meta bottom-left, 50pt honey play disc bottom-right, episode segments along the bottom.
- **Tab bar**: floating opaque Surface capsule (26pt radius, white 10% stroke, soft black shadow), 16pt side margins, four items; selected glyph + label in honey, others secondary. A black scrim (0 → 92% over the 36pt above the bar, then 92% down through the home-indicator area) sits behind it so scrolling content fades out instead of showing through. The detail screen's sticky button uses the same idea at 96%.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; card padding 16pt; gap between sibling cards 10pt; gap before a new section heading 26pt, 12–14pt after it.
- Scrolling screens reserve 120pt of bottom inset for the floating tab bar or sticky button.
- Artwork runs full-bleed under the status bar and loses its last 35–55% to a black gradient; text begins inside that fade, never below a hard edge.

## 6. Data, Media & Interactive States

- **Halo**: three stacked circles — 232pt (`#4A3F1C` → `#0A0C0E`), 156pt (`#8C7430` → `#0E1114`), 84pt honey radial core with a 22pt honey glow at 45%. A Honey Ink glyph (flame, check) sits in the core.
- **Week strip**: seven 32pt circles in one Surface card. Kept = honey fill + ink check; today = honey ring + 8pt honey dot; ahead = hairline ring.
- **Bars**: 26pt wide, 7pt radius, bottom aligned. Today honey, past days Honey Muted, empty days a 6pt Surface High stub. Value label above each bar in tertiary, today's in honey.
- **Chapter rows**: 28pt marker — honey check when watched, honey-ringed number when current, grey-ringed number ahead. The current row takes the selected-card treatment.

## 7. Do's & Don'ts

**Do**
- Keep the canvas at `#000000` and let the ember be the only gradient in the chrome.
- Give every screen exactly one honey button, and stand it on the ember.
- Show selection twice: ring on the card and dot in the radio.
- Let artwork dissolve into black before any text block begins.

**Don't**
- Don't add a second accent colour — no blue links, no green success, no red warnings.
- Don't outline or shadow unselected cards; graphite on black is enough separation.
- Don't use white text on honey, or honey for long body copy.
- Don't use photos, avatars or network images; scenes are drawn.
- Don't use system `List`/`Form` grouped styles or a large navigation bar.
