---
version: alpha
name: Harbor Rail
description: "A steady, single-hue iOS style for guided self-help: cool grey canvas, borderless white cards, and one harbor steel-blue that does every job — buttons, icons, links, charts. The day is a vertical rail of ring nodes threading cards, each card closed by a flat blue-tonal illustration thumbnail. Circles are the recurring shape: week dots, rail nodes, score badge, concentric cover rings."
colors:
  primary: "#1F5F8B"
  accent: "#F2A93B"
  light:
    canvas: "#F1F2F4"
    surface: "#FFFFFF"
    tint: "#E4EEF6"
    harbor: "#1F5F8B"
    deep: "#16486B"
    abyss: "#0F3550"
    sky: "#8FB6D8"
    mist: "#C9DDEE"
    rail: "#C9CED4"
    hairline: "#E2E5E9"
    ink: "#0E1B26"
    secondary: "#66758A"
    tertiary: "#9AA5B1"
    sand: "#EFE4D2"
    brass: "#C8973E"
    gold: "#F2A93B"
typography:
  display: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.7px }
  question: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 600, lineHeight: 1.18, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.8px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.3px }
  card-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4 }
  button: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
rounded:
  thumbnail: 10px
  quote: 12px
  card: 14px
  pill: 9999px
  node: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  stat-padding: 18px
  card-gap: 14px
  rail-width: 22px
  rail-gap: 12px
  section-gap: 28px
  thumbnail: 96x68px
  button-height: 50px
  cta-height: 54px
---

# Design System: Harbor Rail (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Harbor Rail looks like a calm morning on the water, drawn with one pot of ink. The canvas is a cool neutral grey (`#F1F2F4`); on it sit plain white cards with no border and almost no shadow. Everything that acts or informs is the same **harbor steel-blue** (`#1F5F8B`): the primary button, the small round category badges, the link-style labels beneath titles, the tab selection, the chart line. Nothing competes with it. A single warm gold (`#F2A93B`) is reserved for the streak flame and review stars.

The signature move is **the rail**. Today's plan is a vertical track: a 2pt grey line down the left edge with a 22pt ring node beside each card. Finished steps fill solid blue with a white check; upcoming ones stay hollow.

Each card ends in a **flat illustration thumbnail** — a 96×68pt picture built from four or five blue tones plus one sand or brass note: a lake with a ripple, a magnifier over paper, a desk lamp, a quill. Circles repeat everywhere: week strip, rail nodes, score badge, icon wells, and the cover's concentric rings on deep blue (`#16486B`).

**Key Characteristics:**
- Cool grey canvas `#F1F2F4`; borderless white cards, 14pt radius, shadow `#0F3550 5% / r10 / y3`
- One hue: harbor `#1F5F8B` for every button, badge, link label, chart and selected state
- Vertical rail: 2pt `#C9CED4` line + 22pt ring nodes, solid blue with check when done
- Flat blue-tonal thumbnail (96×68, 10pt radius) on the trailing edge of each plan card
- Week strip of seven 40pt circles; done = solid blue check, today = white with blue ring
- Line chart with arrowhead axes, blue-to-clear area fill, round points
- Cover inverts: deep blue field, concentric rings, white capsule CTA

## 2. Color Palette & Roles

### The one hue
- **Harbor** `#1F5F8B`: primary buttons, icon badges, kind labels, progress segments, chart stroke, selected tab, selected row outline.
- **Deep** `#16486B`: cover background, darkest illustration shapes.
- **Abyss** `#0F3550`: chart axes, shadow tint, lowest mood step.
- **Sky** `#8FB6D8` / **Mist** `#C9DDEE`: secondary bars, lighter mood steps, illustration skies.
- **Tint** `#E4EEF6`: quote block, unselected icon wells, delta capsules, avatar.

### Neutrals
- **Canvas** `#F1F2F4` — every screen background except the cover.
- **Surface** `#FFFFFF` — cards, tab bar, bottom action bar, circular nav buttons.
- **Rail** `#C9CED4` — the rail line, hollow nodes, unchecked circles.
- **Hairline** `#E2E5E9` (0.5pt) — only on top of the tab bar and bottom bar.
- **Ink** `#0E1B26` titles; **Secondary** `#66758A` body; **Tertiary** `#9AA5B1` metadata, weekday labels, idle tabs.

### Warm notes
- **Gold** `#F2A93B`: streak flame and rating stars only.
- **Sand** `#EFE4D2` / **Brass** `#C8973E`: inside illustrations only, never UI chrome.

Harbor on white clears AA for text, so the blue kind labels stay legible at 15pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 33pt | 600 | −0.7 | Cover headline, two lines, centred, white |
| Question | SF Pro | 26pt | 600 | −0.5 | The prompt on a guided step |
| Figure | SF Pro | 32pt | 600 | −0.8 | Stat tile numerals, monospaced digits |
| Section | SF Pro | 21pt | 600 | −0.3 | "Today's Plan", "Thinking Patterns" |
| Card Title | SF Pro | 18pt | 600 | −0.2 | Plan card titles |
| Kind Link | SF Pro | 15pt | 400 | 0 | Blue label after the round badge |
| Body | SF Pro | 14.5pt | 400 | 0 | Card descriptions, secondary colour |
| Button | SF Pro | 16.5pt | 600 | 0 | Capsule labels |
| Meta | SF Pro | 12.5pt | 400–500 | 0 | Durations, timestamps, legends |
| Weekday | SF Pro | 11.5pt | 500 / 700 today | +0.4 | The only uppercase text in the system |

Principles: semibold for anything you can name, regular for anything that explains. Blue text is always regular weight — colour carries the emphasis.

## 4. Component & Surface Craft

- **Plan card**: white, 14pt continuous radius, 14pt padding. Left: title, badge + kind label, duration in tertiary. Trailing: illustration thumbnail.
- **Check-in card**: first rail stop. Greeting, two-line description, thumbnail, capsule mood chips (selected = Tint + Harbor label), full-width 42pt Harbor capsule.
- **Rail node**: 22pt circle, 2pt stroke. Pending = canvas fill + Rail stroke. Done = Harbor fill + white heavy checkmark. The line stops at the last node.
- **Kind badge**: 20pt Harbor circle, white 10pt semibold SF Symbol.
- **Selectable row**: white card, 38pt Tint icon well, title + quoted example, 24pt trailing circle. Selected: well and circle fill Harbor, card gains a 1.5pt Harbor outline.
- **Quote block**: Tint fill, 12pt radius, 3pt Harbor leading bar, ink text, one meta line.
- **Step header**: 40pt white circle buttons either side of five 4pt progress capsules.
- **Primary capsule**: Harbor fill, white label, 50pt; on the cover it flips to white with ink label, 54pt.
- **Tab bar**: flat white, 0.5pt top hairline, five items, selected in Harbor, others Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; rail column 22pt + 12pt gap, so cards start 54pt from the screen edge.
- Card gap 14pt on the rail, 10pt between selectable rows, 12pt between stat tiles.
- Section title sits 28pt below the previous block and 12–14pt above its content.
- Header is one 36–40pt row: streak left, centred title, avatar or filter right. No large titles.
- Bottom bars are opaque white and reserve their own safe-area inset; no blur.

## 6. Data, Media & Interactive States

- **Score chart**: 2pt Abyss L-shaped axes with open arrowheads; rotated "total score" label; Harbor 2.2pt polyline with 5pt round points; area fill Harbor 85% → Sky 4%; latest point gets a halo and white centre; dashed Sky goal line.
- **Score badge**: 52pt Harbor circle, white 24pt numeral, beside a two-line summary and a Tint delta capsule.
- **Pattern bars**: 8pt capsules on a Canvas track; top item Harbor, the rest Sky.
- **Mood grid**: 30pt dots, 7 × 4 weeks, five-step ramp Abyss → Harbor → `#5E93BE` → Sky → Mist (heavy to light); future days are dashed Rail outlines.
- **Illustrations**: Canvas-drawn, 4–5 blue tones + one warm note, no outlines.
- **Pressed**: capsules dim to 85%; cards scale 0.98. **Disabled**: Harbor at 35%.

## 7. Do's & Don'ts

**Do**
- Keep the rail visible whenever items have an order; let done nodes fill.
- Use Harbor for every interactive element, and only for interaction and data.
- Close each content card with a thumbnail in the same tonal family.

**Don't**
- Don't introduce a second UI hue — no green for success, no red for distress scores.
- Don't put borders on cards; only selected rows get an outline.
- Don't use photos, emoji or multicolour icons in thumbnails.
- Don't use gold outside the streak flame and stars.
