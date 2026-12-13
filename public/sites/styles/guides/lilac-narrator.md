---
version: alpha
name: Lilac Narrator
description: "A bedtime-listening iOS style: a dusk gradient that falls from periwinkle to deep slate, lilac panels that rise from the bottom edge like a lit room, and one butter-yellow capsule that carries every primary action. Type is SF Rounded throughout, soft and close-voiced; generated cover art supplies the only serif. Thin contour ripples sit behind hero artwork, a pink tag marks paid content, a mint diamond marks rewards."
colors:
  primary: "#FFD587"
  accent: "#7667C4"
  dark:
    canvas-top: "#5D65A8"
    canvas-mid: "#41467A"
    canvas-low: "#2A2C45"
    slate: "#31334A"
    slate-deep: "#25273B"
    panel-hi: "#8E7EDC"
    panel: "#7667C4"
    panel-low: "#6557B0"
    panel-ink: "#4B3F8C"
    butter: "#FFD587"
    butter-hi: "#FFE0A3"
    butter-ink: "#3B2D12"
    pink: "#FF9FD8"
    pink-hi: "#FFD0EC"
    pink-ink: "#8C1F6C"
    mint: "#62E2C3"
    mint-ink: "#0E4A3C"
    ink: "#FFFFFF"
    secondary: "#FFFFFFA8"
    tertiary: "#FFFFFF6B"
    veil: "#FFFFFF14"
    veil-hi: "#FFFFFF24"
    tab-fill: "#3A3D62"
typography:
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  display: { fontFamily: SF Pro Rounded, fontSize: 28px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  screen-title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.15 }
  track-title: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.9px }
  tag: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.8px }
  cover-title: { fontFamily: New York, fontSize: 16px, fontWeight: 600, lineHeight: 1.15 }
rounded:
  tag: 6px
  row-button: 10px
  row: 16px
  cover: 18px
  tile: 22px
  card: 28px
  sheet: 34px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  text-margin: 22px
  card-padding: 18px
  row-gap: 10px
  card-gap: 12px
  section-gap: 26px
  pill-height: 58px
  row-height: 60px
  tab-height: 62px
---

# Design System: Lilac Narrator (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Lilac Narrator looks like the last light in a bedroom window. The canvas is never black: it is a vertical **dusk gradient** that starts periwinkle (`#5D65A8`), passes through indigo (`#41467A`) at the midpoint and settles into deep slate (`#2A2C45`). The onboarding cover uses a flatter, quieter slate (`#31334A`) so the first lilac sheet reads as the brightest thing on screen.

Two things sit on that sky. **Lilac panels** (`#8E7EDC` → `#6557B0`) are the product's lit rooms: the bottom sheet on the cover, the resume card, the bonus card, the up-next drawer. Everything else is a **veil** — white at 8% or 14% — so secondary content stays part of the dusk rather than competing with it.

The signature is the pairing of lilac with a single **butter capsule** (`#FFD587`, dark brown label). Butter is the only warm colour and it always means "do this now": start, resume, claim, play. Around hero artwork, hairline **contour ripples** — irregular closed curves drawn at 1pt in fading white — stand in for sound without using a waveform cliché. All interface text is SF Rounded; the only serif appears inside generated cover art, where it belongs to the book rather than the app.

**Key Characteristics:**
- Dusk gradient canvas `#5D65A8 → #41467A → #2A2C45`; no black, no pure grey
- Lilac panels with a 0.75pt white-16% edge and a deep indigo shadow (`#1C1D33` 45–50% / r24 / y14)
- One butter capsule per screen for the primary action; butter ink `#3B2D12` on top
- 1pt contour ripples behind hero covers, opacity fading outward from 20% to 0
- Pink gradient tag (`#FFD0EC → #FF9FD8`) for paid content; mint diamond `#62E2C3` for gems
- Floating indigo tab capsule; the selected tab expands into a butter pill with its label

## 2. Color Palette & Roles

### Canvas
- **Dusk top** `#5D65A8`, **mid** `#41467A`, **low** `#2A2C45` — the standard three-stop background for feed, stats and player.

### Panels
- **Panel hi** `#8E7EDC`, **Panel** `#7667C4`, **Panel low** `#6557B0` — gradient stops for lilac cards and sheets, lighter at the top or top-leading corner.
- **Panel ink** `#4B3F8C` — the filled "Claim" button, the chapter-number chip, and the label colour on a white selected chip.
- **Veil** white 8% and **Veil hi** white 14% — neutral rows, tiles, chips and icon buttons on the gradient. On lilac, inner rows use white 10%.

### Accents
- **Butter** `#FFD587` (top stop `#FFE0A3`) — primary capsules, the play button, played progress, today's bar, reward amounts, section links. Label on butter is always `#3B2D12`.
- **Pink** `#FF9FD8` with `#FFD0EC` highlight, label `#8C1F6C` — the paid tag and the filled heart. Nothing else.
- **Mint** `#62E2C3` — the gem diamond and the positive-delta capsule (label `#0E4A3C`).

### Text
- **Ink** white 100% for titles and figures; **Secondary** white 66% for metadata; **Tertiary** white 42% for axis labels and eyebrows on the gradient. On lilac panels, secondary copy rises to white 74–80% to hold contrast.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Figure | SF Rounded | 54pt | 700 | Weekly listening total; units at 22pt 600 in secondary |
| Display | SF Rounded | 28pt | 700 | Cover headline, two centred lines |
| Screen title | SF Rounded | 27pt | 700 | Greeting and section screens, under a 13.5pt date line |
| Track title | SF Rounded | 23pt | 700 | Chapter name on the player |
| Section | SF Rounded | 20pt | 700 | Shelf and list heads, with a 14pt butter link opposite |
| Pill | SF Rounded | 18pt | 700 | Butter capsule label |
| Meta | SF Rounded | 12.5–14.5pt | 500–600 | Narrator, durations, captions |
| Eyebrow / Tag | SF Rounded | 10.5pt | 800 | Tracked +0.8 to +1.0, uppercase, used sparingly |
| Cover title | New York | 8–22pt | 600 | Only inside generated cover art |


## 4. Component & Surface Craft

- **Butter capsule**: full capsule, 58pt tall (52pt inside a card), vertical gradient `#FFE0A3 → #FFD587`, glow shadow `butter 28% / r18 / y8`. Optional 16pt bold glyph before the label.
- **Lilac sheet**: top corners 30–34pt continuous, bleeds through the bottom safe area, 40×5pt white-28% grabber. Holds a headline, short copy, three stat tiles and one capsule.
- **Lilac card**: 28pt radius, 16–18pt padding, gradient top-leading to bottom-trailing, white-16% 0.75pt edge.
- **Bonus row**: 60pt tall, 16pt radius, white 10% fill. Left: reward in butter 15pt bold over the task in 13pt. Right: a 68×34pt button with 10pt radius — filled Panel ink with a butter label for "Claim", 1pt white-70% outline for "Go".
- **Cover art**: 18pt radius at shelf size, 30pt on the player, white-14% edge, bottom scrim black 0 → 38%.
- **Tab capsule**: floating, 28pt side margins, fill `#3A3D62`, white-12% edge, shadow `black 35% / r24 / y12`. Fill is fully opaque so scrolled content never ghosts through. Four items; the selected one becomes a 46pt butter pill sized to its glyph and single-line label (never wrapped or truncated), others show glyph only.

## 5. Layout, Spacing & Rhythm

- Card margin 20pt; loose text aligns at 22pt so headings sit 2pt inside card edges.
- Section gap 26pt; card-to-card gap 12pt; row gap 10pt.
- Scroll content keeps a 120pt bottom inset so nothing hides behind the tab capsule.
- At most two lilac surfaces per screen; the rest must be veils.

## 6. Data, Media & Interactive States

- **Week bars**: seven 26pt columns with 11pt radius, tallest 92pt, minimum 14pt. Past days use a lilac gradient fading to 55%; today is butter with a bold white weekday letter and a butter value above.
- **Streak ring**: 50pt, 6pt stroke, white-14% track, butter arc with round caps, moon glyph centred.
- **Scrubber**: 56 rounded bars, 3pt gap, 38pt tall; played bars butter, unplayed white 22%. Elapsed left, remaining right with a true minus sign.
- **Play button**: 76pt butter circle with a 28pt glyph and butter glow; side controls are 44pt hit targets in plain white.
- **Locked content**: pink tag beside the title or pinned top-trailing on a cover; the cover itself is never dimmed.

## 7. Do's & Don'ts

**Do**
- Keep the gradient visible above and below every panel; the dusk is the brand.
- Give each screen exactly one butter capsule as its primary action.
- Draw ripples at 1pt and let them fade — they are atmosphere, not data.

**Don't**
- Don't use black or neutral-grey backgrounds, or place lilac panels on anything but the dusk gradient.
- Don't use butter for decoration, or pink for anything other than the paid tag and the heart.
- Don't introduce a serif in interface text; it lives only on covers.
- Don't use system `List`, grouped forms or a standard tab bar.
