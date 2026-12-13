---
version: alpha
name: Russet Lectern
description: "A devotional-calm iOS style for daily read-aloud classics: parchment canvas, Palatino serif throughout, painted dawn vignettes with an umber scrim carrying white copy, borderless white rows, and one russet capsule with a tan rim."
colors:
  primary: "#A4500E"
  accent: "#D3A87C"
  light:
    canvas: "#F1EDE6"
    surface: "#FFFFFF"
    cream: "#F6EEE3"
    chip: "#E9E3D9"
    hairline: "#E2DBD0"
    ink: "#2B2723"
    text: "#3B3631"
    secondary: "#7A736B"
    tertiary: "#A9A198"
    sienna: "#A4500E"
    sienna-deep: "#86400A"
    tan: "#D3A87C"
    tan-soft: "#E6D3BC"
    umber-scrim: "#2A2118"
    gold: "#F3C766"
  dark:
    canvas: "#1B1713"
    surface: "#27211B"
    cream: "#30281F"
    chip: "#322B24"
    hairline: "#3D352C"
    ink: "#F3EDE3"
    text: "#E4DCD0"
    secondary: "#A79D90"
    tertiary: "#756C61"
    sienna: "#C9712A"
    sienna-deep: "#A4500E"
    tan: "#B88E63"
    tan-soft: "#4A3A28"
    umber-scrim: "#120E0A"
    gold: "#F3C766"
typography:
  display: { fontFamily: Palatino, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  figure: { fontFamily: Palatino, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  headline: { fontFamily: Palatino, fontSize: 24px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  card-title: { fontFamily: Palatino, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  verse: { fontFamily: Palatino, fontSize: 17px, fontWeight: 400, fontStyle: italic, lineHeight: 1.45 }
  body: { fontFamily: Palatino, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: Palatino, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: Palatino, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: Palatino, fontSize: 12px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 1.2px }
rounded:
  row: 18px
  tile: 20px
  painting: 22px
  day-pill: 20px
  tab-bar-top: 28px
  capsule: 9999px
  icon-button: 9999px
spacing:
  margin: 20px
  card-gap: 20px
  row-gap: 10px
  painting-height: 220px
  row-height: 54px
  cta-height: 58px
  tab-bar-height: 72px
---

# Design System: Russet Lectern (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Russet Lectern feels like a reading room at first light: paper the colour of old parchment (`#F1EDE6`), a single bookish typeface, and a wall of small oil paintings. The product reads one classic passage aloud each morning, so the interface behaves like a lectern — quiet, warm, and never in a hurry.

The signature move is the **painted vignette card**: a 220pt landscape drawn entirely in Canvas — gradient sky, blurred clouds, fanned light rays, olive hills, one subject on the right third (tree, open book, lit lantern), blossoms along the bottom edge and a white bird. A horizontal **umber scrim** (`#2A2118`, 92% → 0% by 80% width) darkens the left side so white Palatino copy needs no panel. An outlined **“Go” capsule** anchors the bottom-left; a frosted 28pt chevron disc sits top-right.

Everything that is not a painting is flat and borderless: white rounded rows on parchment, cream circular icon buttons, a white tab bar with a 28pt rounded top. There is exactly one saturated colour — **russet sienna** (`#A4500E`) — and it is always paired with **tan** (`#D3A87C`) as its rim, ring or muted state.

**Key Characteristics:**
- Palatino for all text (bold for titles, roman for copy, italic for quoted verse and soft meta); SF Pro only for weekday letters and timecodes
- Painted Canvas vignettes, 22pt continuous radius, left-to-right umber scrim carrying white serif text
- Outlined “Go” capsule: 88 × 34pt, 1pt white 85% stroke, white 10% fill, bold 18pt serif
- Week strip of seven tall pills: today solid white, done days a sienna book glyph in a tan-ringed disc
- Russet primary capsule, 58pt tall, 2.5pt tan rim; muted state is solid tan

## 2. Color Palette & Roles

### Paper & ink
- **Canvas** `#F1EDE6` — every non-paywall background.
- **Surface** `#FFFFFF` — rows, tiles, today pill, tab bar.
- **Cream** `#F6EEE3` — icon-button discs, selected plan fill.
- **Chip** `#E9E3D9` — inactive day pills, tracks, empty bars.
- **Ink** `#2B2723` / **Text** `#3B3631` — headings and body; never pure black.
- **Secondary** `#7A736B`, **Tertiary** `#A9A198` — meta, units, unselected tabs.

### Russet & tan
- **Sienna** `#A4500E`: primary capsule, selected tab, check badges, radio dot, progress fill, eyebrow.
- **Tan** `#D3A87C`: capsule rim, muted capsule, quote bar, crown glyph.
- **Tan soft** `#E6D3BC`: completed-day disc, radio ring, last-week bars, glyph wells.
- **Gold** `#F3C766`: only on paintings, for a positive delta.

Painting pigments (slate, wheat, olive, bark, blossom pastels) are content only and never appear in chrome.

Contrast: Ink on Canvas 12.9:1; white on Sienna 5.9:1; Secondary on Surface 4.7:1. White copy on paintings must sit inside the first 60% of the scrim.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Figure | Palatino | 44pt | Bold | Hero numerals on a painting; unit in roman 20pt |
| Display | Palatino | 26pt | Bold | Screen title (“Your Journey”) |
| Headline | Palatino | 24–25pt | Bold | Paywall promise, passage title |
| Card Title | Palatino | 20pt | Bold | White title on a painting |
| Verse | Palatino Italic | 17pt | Regular | Quoted lines, 5pt extra leading |
| Row | Palatino | 16pt | Regular | Radio rows, plan lines (bold 16.5) |
| Body | Palatino | 15.5pt | Regular | Painting excerpts, bullets |
| Eyebrow | Palatino | 12pt | Regular, +1.2 | Caps date line in sienna (one per screen) |
| Button | Palatino | 20pt | Bold | Primary capsule; “Go” is 18pt |

Principles: one family, weight does the hierarchy. Title Case on paintings and the paywall headline, sentence case elsewhere. Excerpts truncate at three lines inside a 226pt column.

## 4. Component & Surface Craft

- **Painting card**: 220pt tall (146pt for the stats hero), 22pt radius, content padding 24pt leading / 20pt top and bottom. Stack: title → 12pt → excerpt → flexible gap → “Go” capsule + italic meta. Blossoms and birds stay in the right third (x ≥ 68% for blossoms), clear of the meta line and the chevron disc.
- **Week strip**: 7 equal columns, each a 20pt-radius pill with 10pt vertical padding; weekday letter, 12pt gap, 32pt disc. Sits 12pt under the header row.
- **Icon button**: 44pt cream disc, SF Symbol at 42% size, medium weight. On imagery use white 92%.
- **White row**: 54pt tall (62pt with a progress ring), 18pt radius, 16pt side padding, 10pt gaps. No dividers, no chevrons.
- **Radio**: 20pt ring, 1.5pt tan-soft stroke; selected = sienna stroke + inset sienna dot.
- **Plan cards**: 56pt, 18pt radius. Selected = cream fill + 1.5pt sienna border; other = white + 1pt hairline with a sienna corner tag.
- **Primary capsule**: 58pt, full width, pinned above the home indicator.
- **Player strip**: white 20pt-radius row; 46pt sienna play disc with tan rim, slim track with a sienna-ringed white thumb.
- **Tab bar**: white, top corners 28pt, 5 items, 22pt glyphs, soft upward shadow.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt everywhere; paintings and rows share the same full width.
- Painting-to-painting gap 20pt; row gap 10pt; tile gap 12–14pt; section head sits 20pt above its group.
- Paywall: imagery owns the top ~430pt and dissolves into white; CTA and fine print are bottom-pinned.
- Detail: a 280pt painting bleeds behind the status bar and fades into the canvas over its last 20%; the eyebrow and title start below the painting, never on top of it.

## 6. Data, Media & Interactive States

- **Paired bars**: two 9pt capsules per weekday, 3pt apart — tan-soft for last week, sienna for this week; future days show a 6pt chip-coloured stub. Value label above in bold 12pt; today's label turns sienna.
- **Progress ring**: 40pt, 4pt stroke, sienna on chip track, round cap, bold 12.5pt percentage centred (no % sign).
- **Wreath emblem** (paywall): leaves, blossoms and berries ringed around a gold-rayed open book on a white halo.
- **Pressed**: capsules dim to `#86400A`; rows drop to cream. **Not yet chosen**: tan fill, roman label.

## 7. Do's & Don'ts

**Do**
- Draw every painting with a clear subject on the right third and keep the left 55% tonally quiet for text.
- Use Palatino for chrome as well as content — buttons, tabs and fine print included.
- Keep sienna to one filled control per screen, always rimmed or echoed in tan.

**Don't**
- Don't put text on a painting without the umber scrim, and don't use a boxed text panel instead.
- Don't introduce a second accent hue; blossoms and skies are pigment, not UI colour.
- Don't use SF Pro for headings, system `List` styling, or grey iOS grouped backgrounds.
- Don't square off corners: nothing interactive is below an 18pt radius.
