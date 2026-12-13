---
version: alpha
name: Volt Arena
description: "A scoreboard switched on after dark: near-black canvas, flat borderless charcoal panels, and full-bleed action imagery stamped with an extended heavy all-caps title over a black scrim. One electric volt (#E5FF1A) appears only as a fill carrying black text: the pinned capsule, win discs, live badges, leading stat bars. Imagery supplies every other colour."
colors:
  primary: "#E5FF1A"
  accent: "#E5FF1A"
  light:
    canvas: "#FFFFFF"
    surface: "#F2F2F2"
    raised: "#E8E8E8"
    hairline: "#E4E4E4"
    track: "#E4E4E4"
    hero-band: "#F4FFB0"
    ink: "#0A0A0A"
    secondary: "#5C5C5C"
    tertiary: "#9E9E9E"
    volt: "#E5FF1A"
    on-volt: "#0A0A0A"
    alert: "#FF3B30"
    scrim: "#000000CC"
  dark:
    canvas: "#0A0A0A"
    surface: "#161616"
    raised: "#222222"
    hairline: "#2E2E2E"
    track: "#2E2E2E"
    hero-band: "#161616"
    ink: "#FFFFFF"
    secondary: "#A6A6A6"
    tertiary: "#6B6B6B"
    volt: "#E5FF1A"
    on-volt: "#0A0A0A"
    alert: "#FF453A"
    scrim: "#000000CC"
typography:
  hero: { fontFamily: Extended Heavy Grotesk, fontSize: 40px, fontWeight: 900, lineHeight: 38px, letterSpacing: 0px }
  figure: { fontFamily: Extended Heavy Grotesk, fontSize: 56px, fontWeight: 900, lineHeight: 56px, letterSpacing: 0px }
  card-title: { fontFamily: Extended Heavy Grotesk, fontSize: 24px, fontWeight: 900, lineHeight: 24px, letterSpacing: 0px }
  stat-value: { fontFamily: Extended Heavy Grotesk, fontSize: 18px, fontWeight: 800, lineHeight: 20px, letterSpacing: 0px }
  section: { fontFamily: Extended Heavy Grotesk, fontSize: 15px, fontWeight: 800, lineHeight: 18px, letterSpacing: 0.3px }
  greeting: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 28px, letterSpacing: -0.3px }
  row: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 20px, letterSpacing: -0.1px }
  capsule: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 22px, letterSpacing: -0.2px }
  segment: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 20px, letterSpacing: 0px }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 17px, letterSpacing: 0px }
  badge: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 800, lineHeight: 13px, letterSpacing: 0.4px }
  tab: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 500, lineHeight: 12px, letterSpacing: 0px }
rounded:
  bar: 3px
  row: 12px
  panel: 20px
  image-card: 20px
  segment: 9999px
  capsule: 9999px
  disc: 9999px
  tab-item: 18px
spacing:
  margin: 16px
  panel-padding: 14px
  panel-gap: 12px
  section-gap: 24px
  disc: 28px
  icon-button: 40px
  capsule-height: 52px
  tab-height: 60px
---

# Design System: Volt Arena (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A scoreboard switched on after dark. **Dark is the primary mode** (light is a mapped counterpart). Near-black canvas `#0A0A0A` runs edge to edge; content sits on flat charcoal panels `#161616` with no border, shadow or blur.

The anchor is **the stamped title**: an extended heavy grotesk, all caps, over the lower third of a full-bleed image under a black scrim, one meta line beneath. The same face carries every big number. Volt `#E5FF1A` is a switch-on, never paint: always a fill holding black text or glyphs.

**Key Characteristics:**
- Canvas `#0A0A0A` → panel `#161616` (radius 20) → raised/selected `#222222`; no borders, no shadows
- Extended heavy grotesk caps, leading ~0.95, for titles, scores, percentages, stat values
- SF Pro for the rest: Bold 22 greeting, Semibold 15 rows, Regular 13 meta in `#A6A6A6`
- Full-bleed image hero with `#000000` 0 → 80% bottom scrim
- One 52pt volt capsule, full width, black glyph + label, pinned at the bottom
- 28pt discs: win/done = volt + black letter; upcoming/today = 1.5pt white ring; other = bare grey letter
- Comparison bars: volt leading side, `#2E2E2E` remainder

## 2. Color Palette & Roles

### Ink (dark / light)
- **Ink** `#FFFFFF` / `#0A0A0A`: titles, names, values, selected labels.
- **Secondary** `#A6A6A6` / `#5C5C5C`: meta, unselected segments, stat labels, the trailing big figure.
- **Tertiary** `#6B6B6B` / `#9E9E9E`: axis ticks, column heads, draw/loss letters, ranks.

### Surfaces
- **Canvas** `#0A0A0A` / `#FFFFFF`; **Surface** `#161616` / `#F2F2F2` (panels, tab capsule, icon buttons); **Raised** `#222222` / `#E8E8E8` (selected segment, highlighted row, timeline nodes).
- **Hairline / Track** `#2E2E2E` / `#E4E4E4`: 0.5pt row dividers, timeline spine, bar tracks.
- **Scrim** `#000000` 0 → 80% on images — the only gradient. Light mode may back one hero with `#F4FFB0`.

### Accent discipline
- **Volt** `#E5FF1A` + `#0A0A0A` content only: primary capsule, win/done discs, `LIVE` badge, key-event nodes, leading bar fill. On dark it may colour one short link.
- **Alert** `#FF453A` (dark) / `#FF3B30` (light): limits and errors only.
- No second accent. Contrast: ink/canvas 19.8:1; secondary/surface 7.4:1; black/volt 17.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size / LH | Weight | Use |
|---|---|---|---|---|
| Hero | Extended Heavy, caps | 40 / 38 | 900 | Stamped image title; score right-aligned same size |
| Figure | Extended Heavy | 56 / 56 | 900 | Lead stat; opponent at 28pt secondary |
| Card Title | Extended Heavy, caps | 24 / 24 | 900 | In-feed image card; 17pt in detail nav |
| Stat Value | Extended Heavy | 18 / 20 | 800 | Stat row ends, `GOAL`-type events, scores |
| Section | Extended Heavy, caps | 15 / 18 | 800 | Group heads, Meta on the right |
| Greeting | SF Pro | 22 / 28 | 700 | Screen title under a Meta date |
| Row | SF Pro | 15 / 20 | 600 | Rows, names, event titles |
| Capsule | SF Pro | 17 / 22 | 600 | Primary capsule |
| Segment | SF Pro | 15 / 20 | 500 | Segmented tabs |
| Meta | SF Pro | 13 / 17 | 400 | Meta lines, captions |
| Badge | SF Pro | 11 / 13 | 800 | `LIVE`, disc letters, +0.4 tracking |
| Tab | SF Pro | 10 / 12 | 500 | Tab-bar labels |

Extended shouts, SF Pro explains; extended is always heavy, tracking 0. Tabular figures everywhere. **Chinese:** PingFang SC Heavy for hero/section titles, line height 1.1, one step larger (40 → 44, 24 → 26); PingFang SC Semibold for rows; numerals stay in the extended face.

## 4. Component & Surface Craft

- **Image hero**: photo to ~60% height, scrim on bottom 55%. 40pt circular icon buttons (black 55%, white 18pt glyph) at 16pt inset. Lower third: 26pt status chip, Hero title, one Meta line.
- **In-feed image card**: radius 20, ~150pt tall; `LIVE` badge top-left at 12pt; Card Title + Meta bottom-left at 14pt.
- **Segments**: 36pt row, 16pt spacing; selected = `#222222` capsule, 14pt h-padding, white; others secondary. No underline.
- **Panel**: `#161616`, radius 20, 14pt padding; header Row left, Meta right.
- **Form row**: label left, seven 28pt discs, 6pt gaps.
- **Week strip**: 7 columns; today = 30pt 1.5pt white ring.
- **Fixture rows**: 64pt, two stacked names + scores; 0.5pt vertical divider; 72pt right column with `LIVE` + minute, time + `Kick-off`, or `FT`.
- **Table**: Meta tertiary heads; 32pt rows; highlighted row `#222222`, radius 12.
- **Primary capsule**: 52pt, width minus 2×16pt, volt, black 18pt glyph + 8pt gap + label; 12pt above home indicator; one per screen.
- **Tab bar**: floating, 16pt margins, 60pt, `#161616`, 0.5pt `#2E2E2E`, radius 30; 4 items (22pt glyph + Tab label); selected on `#2E2E2E` tile, radius 18.

## 5. Layout, Spacing & Rhythm

- 4pt grid. Margin 16pt; panel padding 14pt; panel gap 12pt; section gap 24pt (head 12pt above panel).
- Key–value strip: three columns, 16pt above the capsule.
- Bottom inset ≥ 96pt under a tab bar, ≥ 80pt under a pinned capsule; never both on one screen.

## 6. Data, Media & Interactive States

- **Split bar**: 10pt, radius 3; volt leading, `#2E2E2E` trailing; Figure left, 28pt secondary figure right, Meta captions below.
- **Stat row**: Stat Value at both ends, Meta label centred, 6pt bar beneath (volt from left, `#2E2E2E` rest, 4pt split gap).
- **Momentum chart**: panel; 0.5pt `#2E2E2E` baseline; home bars up `#FFFFFF`, away down `#6B6B6B`, 10pt wide, 6pt gaps; event markers as 1pt dashed white verticals with SF 11 minute labels.
- **Timeline**: 44pt right-aligned minute column; 1pt `#2E2E2E` spine; 28pt nodes — default `#222222` + white glyph, key event volt + black glyph, current 1.5pt white ring; score right-aligned.
- **Badges**: `LIVE` = 20pt volt capsule, black Badge text.
- **Selected**: `#222222` fill (or `#2E2E2E` tab tile), never a volt tint.
- **Pressed**: capsule scale 0.97, fill `#CFE600`; rows overlay white 6%. **Disabled**: `#222222` fill, tertiary label.

## 7. Do's & Don'ts

**Do**
- Stamp one extended caps title over the lower third of a full-bleed image.
- Keep volt a fill with black content; one pinned volt capsule per screen.
- Set big numbers in the extended face.

**Don't**
- Never use volt as body text or under white text; on light, never text.
- Never add a second accent; alert red is for limits only.
- Never use rounded or light headlines.
- Never use glass panels, gradients (except the image scrim) or shadows.
- Never border panels; hairlines only for dividers, spine and tab capsule.
- Never make small tracked engraved labels the main voice.
- Don't volt-fill anything beyond the capsule, discs, `LIVE`, key nodes and leading bars.
