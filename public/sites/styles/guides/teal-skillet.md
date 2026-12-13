---
version: alpha
name: Teal Skillet
description: "A warm, appetising dark iOS style for cooking apps: one deep petrol-teal canvas, white recipe cards whose top half is a top-down dish and whose bottom half is clean white type, a butter seam badge straddling the two, gold rating stars, and a single cream capsule for every primary action. Friendly rounded bold headlines, quiet SF Pro for everything else."
colors:
  primary: "#063D49"
  accent: "#F2B544"
  dark:
    canvas: "#063D49"
    deep: "#042F39"
    raised: "#0D4B58"
    raised-hi: "#135867"
    card: "#FFFFFF"
    cream: "#FBF7EF"
    butter: "#FBEFC9"
    ink: "#0A3A45"
    ink-soft: "#5C7A81"
    skeleton: "#EEF0EF"
    text: "#FFFFFF"
    text-mid: "#FFFFFFBD"
    text-low: "#FFFFFF7A"
    hairline: "#FFFFFF1A"
    gold: "#F2B544"
    tomato: "#E8503F"
    herb: "#8CC084"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0px }
  hero: { fontFamily: SF Pro Rounded, fontSize: 28px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  photo-time: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 14.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
  lede: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  card: 24px
  mini-card: 20px
  panel: 24px
  tile: 22px
  meta-tile: 18px
  pill: 9999px
  chip: 9999px
  badge: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  panel-padding: 20px
  card-gap: 14px
  section-gap: 24px
  pill-height: 54px
  chip-height: 36px
  search-height: 50px
  tab-height: 62px
  seam-badge: 36px
---

# Design System: Teal Skillet (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the only mode.

## 1. Visual Theme & Atmosphere

Teal Skillet feels like a dim, well-kept kitchen with one plate under the pass light. The whole app sits on a single **deep petrol teal** (`#063D49`) — saturated enough to read as a colour, dark enough that food glows against it.

The signature object is the **white recipe card**. Its top half is a top-down dish on a pale tabletop, its bottom half is pure white with teal-ink type. A small **butter seam badge** (36pt circle, white ring) sits exactly on the line between the two, on the right, like a stamp across a postcard.

Actions are equally singular: **one cream capsule** (`#FBF7EF`) with an uppercase teal-ink label. The same cream marks the selected chip, the selected tab and the checked ingredient — cream means "this one". Gold (`#F2B544`) is reserved for stars and small "see all"-style links.

**Key Characteristics:**
- One canvas colour `#063D49`, edge to edge; a soft lighter-teal radial glow may sit behind a hero card
- White cards, 24pt continuous radius, shadow `black 28% / r24 / y14` — the only real shadow in the system
- Dish occupies the card's upper ~70%; bottom 45% of the photo gets a clear→black 45% scrim for the time label
- Butter seam badge straddling photo and white, trailing inset 18pt
- Cream capsule CTA, 54pt tall, uppercase rounded bold 14.5pt with +0.6 tracking
- Headlines in SF Pro Rounded Bold, white, centred on cover and left-aligned elsewhere

## 2. Color Palette & Roles

### Teals (structure)
- **Canvas** `#063D49`: every screen background.
- **Deep** `#042F39`: tab capsule, icon wells inside tiles.
- **Raised** `#0D4B58`: search field, unselected chips, stat panels, ingredient list.
- **Raised Hi** `#135867`: secondary round button, empty bar, cover glow.
- **Ink** `#0A3A45`: all type on white or cream; ring stroke on the white stat card.
- **Ink Soft** `#5C7A81`: secondary type on white.

### Lights (focus)
- **Card** `#FFFFFF`: recipe cards and the single hero stat card. Never used for panels.
- **Cream** `#FBF7EF`: primary pill, selected chip/tab, filled bars, checked circle.
- **Butter** `#FBEFC9`: seam badge fill only.

### Accents (seasoning)
- **Gold** `#F2B544`: stars, text links, the peak bar, delta capsule, count badge.
- **Tomato** `#E8503F` and **Herb** `#8CC084`: one icon tint or one chart segment each; never button fills.

Text on canvas: white 100% / 74% / 48%.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 30pt | 700 | Screen titles, two lines max |
| Hero | SF Pro Rounded | 28pt | 700 | Centred onboarding headline, Title Case |
| Figure | SF Pro Rounded | 28–36pt | 700 | Stat numerals; unit at 17pt 600 in text-mid |
| Section | SF Pro Rounded | 20pt | 700 | Group headings on canvas |
| Card Title | SF Pro Rounded | 19pt (14.5 mini) | 700 | Recipe names in Ink |
| Pill | SF Pro Rounded | 14.5pt | 700, +0.6 | Uppercase CTA label |
| Lede | SF Pro | 16.5pt | 400 | Onboarding support copy, text-mid |
| Body | SF Pro | 15.5pt | 500 | List rows |
| Meta | SF Pro | 13.5pt | 400–600 | Dates, subtitles, review counts |

Principles: rounded bold for anything named or counted, plain SF for anything explained. Only the CTA is uppercase. Quantities use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Recipe card**: photo block (196–286pt) + white block with 18pt horizontal, 16pt top, 18pt bottom padding. White block order: star row with rating and count → title → one-line subtitle. Clip the whole card to a 24pt continuous radius, then shadow.
- **Seam badge**: 36pt (28pt on mini cards); white circle, butter circle inset 3pt, Ink glyph at 38% of diameter. Centre sits on the seam.
- **Bookmark dot**: 36pt, black 42%, white glyph; `bookmark.fill` when saved. 14pt from the photo's top-right.
- **Cream pill**: capsule, full width minus margins, optional leading 14pt glyph, shadow `black 22% / r16 / y8`.
- **Search**: 50pt Raised capsule, placeholder in text-low, trailing 34pt cream filter circle.
- **Chips**: 36pt capsules; selected cream with Ink text, others Raised with hairline.
- **Panels & tiles**: Raised fill, hairline stroke, 20pt padding, no shadow.
- **Tab capsule**: floating, Deep fill, hairline, 7pt inner padding; the selected item expands into a cream capsule showing glyph + label, the rest are glyph-only at 58pt.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (cover CTA 18pt to feel wider); card gap 14pt; section gap 24–28pt.
- Cover: wordmark → 400pt stage → headline → lede → page dots → pill → text link. The card is 292pt wide and never rotated; props (sprig, tomatoes, lemon) overlap its edges by up to 30pt, carry their own small shadows, and never cover the card's text (tomatoes intrude at most 10pt, inside the 18pt text inset).
- Detail: nav row, full-width card, three equal meta tiles, ingredient panel; a sticky footer fades from clear to canvas over 36pt and holds the pill plus a 54pt round basket button.
- Bottom inset ≥ 110pt beneath scrolling content so nothing hides under floating chrome.

## 6. Data, Media & Interactive States

- **Dish art**: drawn top-down, centred, radius ≈ 43% of the short side; zoom 1.3–1.5 on wide crops so the rim bleeds off the frame. Tabletops are pale (stone, linen, peach, sage) so the white card reads as one bright object.
- **Ring**: 12pt stroke, Ink on `#EEF0EF` track, round cap, lives only on the white hero stat card; rounded-bold numeral centred.
- **Bars**: 22pt-wide capsules, cream; the week's peak is gold with a gold value label; a rest day is an 8pt Raised Hi stub with an en dash.
- **Mix bar**: one 12pt segmented capsule (3pt gaps) in cream / gold / tomato / herb with a four-column legend beneath (10pt column gaps; labels scale down rather than touch).
- **Checked ingredient**: cream disc with Ink checkmark and the label drops to text-mid; unchecked is a 1.5pt text-low ring.
- **Pressed**: pill and cards scale to 0.97; no colour change.

## 7. Do's & Don'ts

**Do**
- Let one white card dominate each screen; everything else stays teal.
- Put the seam badge on every recipe card — it is the fingerprint.
- Keep cream for the single chosen thing: one CTA, one selected chip, one selected tab.

**Don't**
- Don't introduce black, grey or a second background hue.
- Don't use white for panels, tiles or list containers — white is for recipe cards and the one hero stat.
- Don't fill buttons with gold, tomato or herb.
- Don't use system `List`/`Form` styles, large nav bars or all-caps headings.
