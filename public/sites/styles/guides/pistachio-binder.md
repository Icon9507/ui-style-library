---
version: alpha
name: Pistachio Binder
description: "A dark, friendly document-scanner style: ink-navy canvas, one step lighter slate cards with no borders, bold white SF Pro titles, and a single pistachio-mint accent that owns every primary action — a softly rounded rectangular button and a floating round plus that bulges out of the tab bar. Warmth comes from a violet blob illustration with tiny floating paper sheets, sky-blue folders and a few sunny yellow ticks."
colors:
  primary: "#B8F0A2"
  accent: "#7B3FD1"
  dark:
    canvas: "#1D1F2A"
    surface: "#2B2D3B"
    surface-hi: "#363949"
    bar: "#282A37"
    strip: "#1B2A33"
    hairline: "#FFFFFF12"
    mint: "#B8F0A2"
    mint-ink: "#15241A"
    violet: "#7B3FD1"
    violet-soft: "#A98BF0"
    indigo: "#30297E"
    sun: "#FFD166"
    sky: "#8FC4F2"
    sky-deep: "#5E9FE0"
    text: "#FFFFFF"
    secondary: "#9A9DB0"
    tertiary: "#666A7E"
    paper: "#F3F2EE"
    paper-line: "#C6C8D2"
    paper-ink: "#3C4257"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.3px }
  tile-value: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.1 }
  lead: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.25 }
  button: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  section: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  paper: 4px
  icon-chip: 7px
  button: 10px
  card: 12px
  bar: 6px
  tag: 9999px
  fab: 9999px
spacing:
  margin: 16px
  cover-margin: 24px
  card-padding: 16px
  tile-gap: 8px
  section-gap: 18px
  label-gap: 10px
  button-height: 54px
  fab-size: 58px
  fab-rise: 26px
---

# Design System: Pistachio Binder (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Pistachio Binder is a document scanner that feels like a tidy desk at night. The canvas is a deep ink-navy (`#1D1F2A`) — blue enough to feel soft, never pure black. On it sit flat slate cards (`#2B2D3B`) that are only one step lighter: no borders, no shadows, just a 12pt continuous radius. The interface is quiet so that the two bright things can speak — **white paper** and **pistachio mint**.

Mint (`#B8F0A2`) is the one action colour. It appears as a softly rounded rectangular button with near-black green ink, and as the **floating plus**: a 58pt mint disc that rises 26pt out of the tab bar with a faint mint glow. Anything mint is something you can do, or something that just succeeded.

Personality comes from the illustration: a **violet blob** melting into indigo, with satellite blobs, dashed orbit rings, tiny tilted paper sheets, a green toggle and a scatter of sunny yellow chevrons. Folders are glossy sky-blue.

**Key Characteristics:**
- Ink-navy canvas `#1D1F2A`; slate cards `#2B2D3B`, 12pt radius, borderless and shadowless
- One action colour: pistachio mint `#B8F0A2` with `#15241A` ink
- Primary button is a 54pt-tall rounded rectangle (10pt radius), never a capsule
- Mint 58pt plus disc bulging out of a flat two-tab bar
- Bold white SF Pro 34pt left-aligned screen titles; regular-weight grey 13pt section labels
- Violet blob illustration with floating sheets and yellow ticks on the cover only

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#1D1F2A` — every screen background.
- **Surface** `#2B2D3B` — cards, source tiles, tool tiles, grouped lists, secondary square buttons.
- **Surface-hi** `#363949` — chart tracks, inactive bars, inactive page dots.
- **Bar** `#282A37` — tab bar, with a 0.5pt white-7% top hairline.

### Text
- **Text** `#FFFFFF` — titles, row titles, figures, active tab. Lead paragraphs use white at 86%.
- **Secondary** `#9A9DB0` — section labels, metadata, tool labels.
- **Tertiary** `#666A7E` — inactive tab, plus glyphs in tiles, chevrons, bar value labels.

### Action & accents
- **Mint** `#B8F0A2` / ink `#15241A` — primary buttons, the plus disc, today's bar, the storage ring, detected-edge brackets, the selected thumbnail ring, success tags (mint text on mint 14%).
- **Violet** `#7B3FD1` → **Indigo** `#30297E` — illustration blobs only. **Violet-soft** `#A98BF0` is its data and thumbnail tint.
- **Sky** `#8FC4F2` → `#5E9FE0` — folder glyphs, receipt category.
- **Sun** `#FFD166` — illustration ticks, the plus in "Binder +", one data category. Never a fill for buttons.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 700 | −0.4 | Screen titles, cover headline (2 lines) |
| Figure | SF Pro | 44pt | 700 | −0.8 | Hero stat numeral |
| Title | SF Pro | 24pt | 700 | −0.3 | Document name on detail |
| Lead | SF Pro | 17pt | 400 | 0 | Cover paragraph, nav text actions |
| Row title | SF Pro | 16pt | 500 | 0 | Folder and document names |
| Button | SF Pro | 16pt | 600 | 0 | Mint button label |
| Section / Meta | SF Pro | 13pt | 400 | 0 | Group labels, sizes, dates |
| Tag | SF Pro | 11pt | 600 | 0 | Status capsules |

Principles: only two weights do the work — bold for names of places and numbers, regular for everything explaining them. Sentence case throughout; section labels are small and grey rather than uppercase. All counts, sizes and dates use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Mint button**: full width, 54pt tall, 10pt continuous radius, flat mint fill, 16pt semibold mint-ink label, optional leading 16pt bold glyph. No shadow, no gradient.
- **Floating plus**: 58pt mint circle, 24pt semibold plus, glow `mint 28% / r14 / y4`, centred on the tab bar and raised 26pt above its top edge.
- **Tab bar**: flat `#282A37`, two items with an 84pt gap for the plus; 19pt filled glyph over an 11pt label; active white, inactive tertiary.
- **Source tile**: three across, 8pt gaps, 12pt padding. White 30pt chip (7pt radius) with a coloured glyph, then label left and a tertiary plus right.
- **Folder row**: surface card, 14pt padding; 60×46pt folder glyph (darker tabbed back, lighter gradient front with a white-35% top edge), name + count, bold ellipsis.
- **Document row**: 42×54pt paper thumbnail with a soft drop shadow, name + meta, right-aligned page count and optional mint tag. Rows share one card, separated by 0.5pt hairlines inset 56pt.
- **Paper**: `#F3F2EE`, 4pt radius, shadow `black 40% / r16 / y10` when large. Content is abstract 3pt capsule lines in `#C6C8D2` with real-looking headings in `#3C4257`.
- **Edge brackets**: 3pt mint L-shaped corners, 18pt arms, 7pt outside the page — the "scan detected" signature.
- **Page preview**: 356pt surface card holding a 224×290pt page tilted −1.2°, set 44pt from the top and 22pt from the bottom so the 24pt status pills (12pt inset, top corners) never touch the page or its brackets. Everything drawn on the page stays inside its 20pt side padding — the signature block is two equal columns, never fixed widths.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (cover uses 24pt for a more editorial feel).
- Title sits immediately under the 44pt chrome row; first section label 18pt below it.
- Section label → content 10pt; content → next section label 18pt; sibling tiles 8pt apart.
- Card padding 16pt (14pt for dense list cards).

## 6. Data, Media & Interactive States

- **Week bars**: seven 26pt columns, 6pt radius, peak height 132pt. All bars Surface-hi; only today is mint. Value label above (11pt semibold), weekday below.
- **Type breakdown**: 8pt colour dot + name + page count, 6pt capsule track in Surface-hi with a tinted fill. Categories: sky, violet-soft, sun, mint — fixed order, never reassigned.
- **Storage ring**: 56pt, 7pt stroke, mint arc with round caps on a Surface-hi track, percentage centred.
- **Pressed**: scale 0.98 and 90% opacity. **Disabled**: mint drops to 35% opacity, ink unchanged.

## 7. Do's & Don'ts

**Do**
- Keep mint for actions and success only; one mint button per screen plus the floating plus.
- Use flat, borderless slate cards and separate groups with space, not lines.
- Keep the illustration playful: blobs, tilted sheets, a few yellow ticks.

**Don't**
- Don't use capsule-shaped primary buttons; the rounded rectangle is the signature.
- Don't add borders, glass blur or drop shadows to cards.
- Don't use pure black backgrounds or system grouped `List` styling.
- Don't put violet on controls; it belongs to illustration and data tint only.
