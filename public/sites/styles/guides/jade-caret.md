---
version: alpha
name: Jade Caret
description: "A dark, luminous iOS style for an AI writing keyboard: green-tinted ink-black canvas, charcoal cards that catch a coloured glow from one corner, a single jade action colour that literally emits light, and two-line headlines whose second line fades from jade through sage to amber. Dense bento on top, quiet rows below, one glowing jade bar to finish."
colors:
  primary: "#19B8A2"
  accent: "#F0B25A"
  dark:
    canvas: "#0E1110"
    surface: "#181C1B"
    surface-hi: "#202524"
    well: "#131716"
    hairline: "#FFFFFF12"
    jade: "#19B8A2"
    jade-top: "#1FC4AD"
    jade-bottom: "#12A391"
    jade-tint: "#123A35"
    amber: "#F0B25A"
    dusk-start: "#4FC4AE"
    dusk-mid: "#9DBB86"
    dusk-end: "#F0B25A"
    text: "#F4F6F5"
    secondary: "#A9B2AF"
    tertiary: "#6B7471"
    glow-plum: "#B65C9E"
    glow-gold: "#D9B44A"
    glow-iris: "#8E7BEA"
    glow-rose: "#E2706F"
typography:
  hero: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  screen-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  detail-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.5px }
  card-title: { fontFamily: SF Pro, fontSize: 17.5px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  result: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.45 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  key: 7px
  icon-tile: 11px
  stat: 16px
  row: 18px
  button: 18px
  card: 22px
  hero-card: 26px
  pill: 9999px
spacing:
  margin: 14px
  card-padding: 16px
  card-gap: 12px
  row-gap: 10px
  section-gap: 26px
  button-height: 62px
  input-height: 56px
  bento-tall: 172px
  bento-wide: 80px
---

# Design System: Jade Caret (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Jade Caret looks like a keyboard glowing in a dark room. The canvas is an ink-black with a faint green cast (`#0E1110`) — never pure black, never neutral grey. Everything on it is a charcoal slab (`#181C1B`) one step lighter, separated from the canvas by tone alone plus a 7%-white hairline.

Three moves carry the identity:

1. **Corner glow.** Feature cards are not flat. Each one has a radial bloom of its own colour (plum, jade, gold, rose, iris) entering from one corner and dying out before the opposite edge, as if a small lamp sat just outside the card.
2. **Dusk headline.** Marketing and hero text is two lines of bold SF Pro: the first white, the second filled with a left-to-right gradient jade → sage → amber (`#4FC4AE → #9DBB86 → #F0B25A`). The same gradient paints the one hero numeral on the stats screen.
3. **The jade bar.** The primary action is a wide 62pt jade slab with a centred label, an arrow pinned right, and a jade shadow beneath it — the button casts light, not darkness.

**Key Characteristics:**
- Green-black canvas `#0E1110`; charcoal cards `#181C1B`; 0.5pt hairline at white 7%
- Corner-glow cards: radial gradient of the card's tint at 40–55% → 0%, radius ≈ 85% of the card's long side
- Two-line headlines, second line in the jade→sage→amber dusk gradient
- One action colour (jade `#19B8A2`); amber `#F0B25A` is a highlight, never a button
- Jade bar CTA: 62pt tall, 18pt radius, jade shadow `45% / r22 / y10`, right-pinned arrow
- Flat four-item tab bar that melts into the canvas — no capsule, no blur plate
- Circuit traces and a large radial jade bloom behind the cover hero only

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0E1110` — every screen background and the tab bar.
- **Surface** `#181C1B` — cards, rows, metric tiles, icon buttons.
- **Surface Hi** `#202524` — inactive pills on top of a card.
- **Well** `#131716` — sunken blocks: the user's original draft.
- **Hairline** white 7%, 0.5pt — card edges only; rows have none.

### Action & highlight
- **Jade** `#19B8A2` — CTA fill (top `#1FC4AD` → bottom `#12A391`), selected pills, mic button, eyebrow labels, positive deltas, chart bars.
- **Jade Tint** `#123A35` — the draft speech bubble and the left end of the input bar.
- **Amber** `#F0B25A` — end of the dusk gradient, today's bar cap, word counts, highlighted dates in a result. Maximum two amber elements per screen.

### Glow tints (content only)
Plum `#B65C9E`, Gold `#D9B44A`, Iris `#8E7BEA`, Rose `#E2706F` and Jade. Each feature owns one tint; it appears as the card's corner glow and as its glyph colour, nowhere else.

### Text
- **Text** `#F4F6F5` — titles and result copy.
- **Secondary** `#A9B2AF` — descriptions, section heads.
- **Tertiary** `#6B7471` — metadata, unselected tabs, axis labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | SF Pro | 34pt | 700 | −0.6 | Two-line cover headline, line 2 in dusk gradient |
| Figure | SF Pro | 46pt | 700 | −1.2 | The single hero numeral, dusk gradient, monospaced digits |
| Screen Title | SF Pro | 30pt | 700 | −0.5 | "Compose", "Insights" |
| Card Title | SF Pro | 17.5pt | 700 | 0 | Bento card names |
| Section | SF Pro | 17pt | 600 | 0 | Group heads, Secondary colour |
| Button | SF Pro | 18pt | 600 | 0 | Jade bar label |
| Result | SF Pro | 17pt | 400 | 0 | AI output, line spacing 5 |
| Body | SF Pro | 14pt | 400 | 0 | Card and row descriptions |
| Chip | SF Pro | 13pt | 600 | 0 | Tone pills, badges, eyebrows |
| Tab | SF Pro | 11.5pt | 500 | 0 | Tab labels |

Principles: one family, weight does the work. Title Case for feature names and buttons; sentence case for descriptions. No all-caps except the 13pt heavy "PLUS" badge. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Bento card (tall)**: 172pt high, 22pt radius, 16pt padding, corner glow from top-leading. Top row: tilted white icon tile left, a black-28% capsule badge right. Bottom: card title + two-line description.
- **Bento card (wide)**: 80pt high, glow from the trailing edge at 40%, title/description left, a bold 22pt tinted glyph right. Two stack beside one tall card.
- **Prompt row**: Surface, 18pt radius, 13pt vertical padding, title + one-line description, a 36pt tinted icon tile (tint at 16% fill) on the right. 10pt gap between rows, no separators.
- **Jade bar**: see §1. Secondary companion is a 62pt square Surface button with a jade-35% 1pt outline.
- **Input bar**: 56pt capsule, horizontal gradient `#12403A → #1A2523`, 1pt jade-40% outline, a 32pt white-10% plus circle left and a 44pt glowing jade mic circle right.
- **Tone pills**: capsules, 13–14pt semibold; selected = jade fill + white label, others = Surface + Secondary label.
- **Result card**: 24pt radius, jade corner glow at 32%, 1pt jade-30% outline, brand mark + "Polished" head, 17pt result text with key facts tinted jade or amber.
- **Tab bar**: four items, 21pt glyph + 11.5pt label, selected in Text, others Tertiary, canvas background, no top border.

## 5. Layout, Spacing & Rhythm

- Screen margin 14pt for card grids (cards run close to the edge, as in the bento); text aligned to cards gets an extra 6pt inset. Cover and CTA use 24pt margins.
- Card gap 12pt; row gap 10pt; section gap 26pt.
- Scroll areas above a docked bar (message bar, tab bar, CTA row) dissolve over their last 28pt (`scrollEdgeFade`) instead of hard-clipping rows mid-glyph.
- Segmented period control (Week / Month / Year) is fixed-size and single-line; it takes layout priority over the title block and never wraps.
- Cover is centred on one axis: hero composition → headline → two-line body → jade bar → page dots (one 18×4 capsule among 4pt dots).

## 6. Data, Media & Interactive States

- **Weekly bars**: seven columns, 8pt radius, jade gradient 50% → 18%. Today's bar is amber-to-jade, glows, and carries an amber value label; its day label switches to Text.
- **Delta badge**: jade text on jade-16% capsule with an up-right arrow. Negative deltas use Secondary, never red.
- **Clarity ring**: 7pt stroke, track white 8%, value an angular jade→amber gradient with round caps, bold numeral centred.
- **Before/after**: the user's draft sits in a Well at Secondary colour, truncated to three lines; the result sits in a glowing card at full Text colour. Difference is shown by surface, not strikethrough.
- **Media**: no photography. Illustration is SF Symbols on white tiles, emoji, Canvas-drawn circuit traces and a ghosted two-row key strip that fades out downward.

## 7. Do's & Don'ts

**Do**
- Give every feature card exactly one glow colour from one corner.
- Reserve the dusk gradient for one headline line or one numeral per screen.
- Let the jade bar be the only glowing rectangle on a screen.

**Don't**
- Don't use pure black `#000000` or neutral grey surfaces.
- Don't fill buttons with amber or any glow tint — actions are jade only.
- Don't add drop shadows in black to cards; light comes from colour, not depth.
- Don't use system `List`/`Form` styles, separators between rows, or a blurred tab plate.
