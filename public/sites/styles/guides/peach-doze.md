---
version: alpha
name: Peach Doze
description: "A warm, friendly screen-time style: one flat peach-cream canvas, an expanded-width grotesque for every headline and figure, and cards drawn like stickers with a double black outline — a thick outer line and a thin inner one. Solid black capsules do all the acting. Lilac, mint, butter and peach appear only as flat fills trapped inside ink outlines, and a dozing peach mascot carries the brand."
colors:
  primary: "#0B0B0B"
  accent: "#BE93E0"
  light:
    canvas: "#FBE9D5"
    surface: "#FDF2E4"
    tile: "#FFF7EC"
    track: "#EBD6BD"
    muted: "#C9BBAA"
    ink: "#0B0B0B"
    secondary: "#5E5348"
    tertiary: "#9C8E7E"
    lilac: "#BE93E0"
    lilac-soft: "#E3CDF2"
    peach: "#F7B590"
    peach-deep: "#EE8F66"
    butter: "#F8D98A"
    mint: "#BFE0C2"
    link: "#6FA3E8"
  dark:
    canvas: "#1B1511"
    surface: "#261E18"
    tile: "#30261F"
    track: "#3D3128"
    muted: "#5C4E42"
    ink: "#FBE9D5"
    secondary: "#C4B5A4"
    tertiary: "#8C7D6E"
    lilac: "#A67BCB"
    lilac-soft: "#4A385C"
    peach: "#D9936E"
    peach-deep: "#C4744E"
    butter: "#C9A955"
    mint: "#7FAE86"
    link: "#8DB8F0"
typography:
  display: { fontFamily: SF Pro Expanded, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  section: { fontFamily: SF Pro Expanded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  lead: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.35 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 700, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
rounded:
  glyph: 12px
  stat-chip: 20px
  tile: 26px
  card: 28px
  hero: 30px
  mascot-tile: 40px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 22px
  card-gap: 12px
  section-gap: 26px
  frame-gap: 5px
  outline-outer: 2.5px
  outline-inner: 1.5px
  pill-height: 56px
  tab-height: 62px
---

# Design System: Peach Doze (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark tokens are a derived inversion.

## 1. Visual Theme & Atmosphere

Peach Doze looks like a sheet of friendly stickers laid on warm paper. The canvas is a single flat peach cream (`#FBE9D5`) with no gradient, no texture and no grey. Everything on top of it is drawn with **black ink**: cards, bars, rings and buttons all carry a visible outline, the way a hand-inked illustration would.

The signature is the **double ink frame**. Every content card has a thick 2.5pt outer outline and, 5pt inside it, a thinner 1.5pt second outline that follows the same continuous corner. It makes a plain rectangle feel like a ticket or a label, and it is the one detail that has to survive any adaptation of the style.

Headlines and numbers use **SF Pro at expanded width, bold** — wide, round, confident letterforms that read almost like a logotype. Everything explanatory is regular-width SF Pro in a warm brown-grey. Actions are **solid black capsules** with white labels; nothing else on the screen is that dark and that large, so the primary action is never ambiguous.

**Key Characteristics:**
- Flat peach-cream canvas `#FBE9D5`; cards one step lighter at `#FDF2E4`
- Double ink frame on every card: 2.5pt outer + 1.5pt inner, 5pt apart, 26–30pt continuous radius
- Expanded-width bold SF Pro for titles, figures and section heads; regular SF Pro for the rest
- Solid black capsule buttons, 56pt tall; secondary is the same capsule outlined
- Pastel fills (lilac / mint / butter / peach) always enclosed by a 2pt ink outline

## 2. Color Palette & Roles

### Ink & text
- **Ink** `#0B0B0B`: all outlines, headlines, figures, solid pills, selected tab, dividers.
- **Secondary** `#5E5348`: sub-headlines, card labels, helper lines.
- **Tertiary** `#9C8E7E`: units, category captions, "vs last week" notes. Metadata only.

### Surfaces
- **Canvas** `#FBE9D5` — the only screen background.
- **Surface** `#FDF2E4` — card fill, outlined pill fill, tab capsule.
- **Tile** `#FFF7EC` — empty bar tracks, under-limit chart bars, the mascot tile, the timer face.

### Pastel fills
- **Lilac** `#BE93E0`: the "now" colour — today's bar, the daily limit bar, the running timer arc. `#E3CDF2` is its soft version for the focus prompt card and avatar.
- **Mint** `#BFE0C2`: good news — downward delta chips, leaves, social category.
- **Butter** `#F8D98A`: entertainment category, pickups tile glyph.
- **Peach** `#F7B590` → `#EE8F66`: over-limit bars, streak glyph, the mascot body.

Rules: a pastel never touches the canvas without an ink outline between them. No red anywhere; an over-limit day is peach, not alarm. Ink on Canvas is 17.3:1; Secondary on Surface 6.9:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Expanded | 31pt | 700 | −0.4 | Cover headline, two centred lines |
| Screen title | SF Pro Expanded | 27–30pt | 700 | −0.3 | Greeting, "Your week", session name |
| Figure | SF Pro Expanded | 46pt | 700 | −1.0 | Screen time total, countdown |
| Section | SF Pro Expanded | 16–17pt | 700 | 0 | "Most used", "Where today went" |
| Row title | SF Pro | 16pt | 700 | 0 | App names, card titles |
| Pill | SF Pro | 17pt | 700 | 0 | Button labels |
| Meta | SF Pro | 13.5pt | 500 | 0 | Helper lines under figures |

Principles: expanded width is for things you read at a glance; regular width is for things you read in a sentence. Sentence case throughout, no all-caps. Durations are written `2h 47m`, countdowns `18:24` with monospaced digits.

## 4. Component & Surface Craft

- **Double-frame card**: Surface fill, 2.5pt ink outer outline, 1.5pt inner outline inset 5pt, radius 26–30pt (inner radius = outer − 5). Padding 22pt so content clears the inner line by at least 15pt.
- **Solid pill**: black capsule, 56pt tall, white 17pt bold label, optional leading SF Symbol. Outlined variant: Surface fill + 2.5pt ink. Small variant: 40pt tall, 15pt label, used inside cards.
- **Ink bar**: capsule track in Tile with a 2pt outline; the filled part is a pastel capsule with its own 2pt outline, so the end of the fill reads as a drawn edge. 16pt tall for the hero, 9pt in rows.
- **Mascot tile**: 176pt Tile square, 40pt radius, warm shadow `#8A5A2B 20% / r26 / y16`; lilac pillow circle with white stitch lines; peach body with 3pt outline, closed-eye arcs and a small smile.
- **Tab capsule**: floating, Surface fill, 2.5pt outline, 62pt tall. Selected item expands into a black capsule with icon + label; the others are icon-only in ink.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt on the cover); card padding 22pt; gap between cards 12–14pt; 26pt before a section head.
- Titles sit 10pt under the safe area and are left-aligned on data screens, centred on the cover and the focus screen.
- Primary pill is pinned 14pt above the home indicator with 24pt side inset; scrolling content keeps a 120pt bottom inset to clear the tab capsule.

## 6. Data, Media & Interactive States

- **Week bars**: capsule bars with a 2pt outline, up to 30pt wide. Under-limit days are Tile, over-limit days Peach, today Lilac. Day labels in 12pt; today's label is heavy ink.
- **Limit line**: 1.5pt dotted ink line (2 on / 6 off, round caps) with a small outlined label chip at the right end.
- **Category strip**: 22pt capsule split into flat pastel segments by 2pt ink dividers, followed by a legend with outlined 13pt dots.
- **Focus ring**: 292pt double-outlined face, 60 tick marks (every fifth one longer), a Track rail and a lilac arc sitting on a slightly wider ink arc so the arc itself looks outlined.

## 7. Do's & Don'ts

**Do**
- Draw both outlines on every card, and keep them exactly 5pt apart.
- Use expanded-width bold for every headline and big number.
- Keep one solid black pill as the single primary action on a screen.
- Outline every pastel fill in ink, including the filled part of a bar.

**Don't**
- Don't use white, grey or gradient backgrounds — the canvas is always flat peach cream.
- Don't add drop shadows to cards; the outline is the elevation.
- Don't colour buttons. Pills are black or outlined, nothing else.
- Don't use red or warning tones for over-limit states.
