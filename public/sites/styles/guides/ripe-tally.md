---
version: alpha
name: Ripe Tally
description: "A fresh, photo-first calorie and macro tracker: oat-white canvas, one deep pine instrument card carrying a 240° citron day dial, rounded numerals that read like a kitchen scale, and top-down meal photos on coloured tablecloths. Pine is ink and action, citron is the single spark, and three macro colours (coral, saffron, periwinkle) appear only as data."
colors:
  primary: "#12281E"
  accent: "#D8F45B"
  light:
    canvas: "#F2F1EB"
    surface: "#FFFFFF"
    well: "#E8E7DF"
    hairline: "#E4E3DB"
    ink: "#11261C"
    secondary: "#5E6B63"
    tertiary: "#98A19A"
    pine: "#12281E"
    pine-raised: "#21402F"
    on-pine: "#9FB5A8"
    citron: "#D8F45B"
    citron-deep: "#5C7A0B"
    macro-protein: "#FF7A55"
    macro-carbs: "#F4B92F"
    macro-fat: "#7E8BF5"
    cloth-sky: "#B7CDE0"
    cloth-sage: "#9DB8A3"
    cloth-blush: "#EBC4BC"
    cloth-navy: "#3B5B88"
  dark:
    canvas: "#0C1711"
    surface: "#14231B"
    well: "#1D3226"
    hairline: "#243A2D"
    ink: "#F1F3EC"
    secondary: "#A5B3AA"
    tertiary: "#6C7B72"
    pine: "#1A3526"
    pine-raised: "#2A4D3A"
    on-pine: "#9FB5A8"
    citron: "#D8F45B"
    citron-deep: "#C2E04A"
    macro-protein: "#FF8A69"
    macro-carbs: "#F6C44E"
    macro-fat: "#929DFA"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 64px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  stat: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.1 }
  title: { fontFamily: SF Pro, fontSize: 29px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.8px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  row-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.3px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Expanded, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.7px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  hero: 36px
  card: 32px
  card-small: 30px
  photo: 24px
  tile: 22px
  bar: 9px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  hero-padding: 20px
  card-gap: 12px
  section-gap: 22px
  dial-size: 240px
  dial-stroke: 20px
  cta-height: 58px
  tab-height: 66px
---

# Design System: Ripe Tally (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the shipped look; dark tokens are provided for parity.

## 1. Visual Theme & Atmosphere

Ripe Tally feels like a clean kitchen counter in morning light. The canvas is an oat white with a faint green cast (`#F2F1EB`); on it sit soft white cards and exactly one heavy object per screen — a **deep pine block** (`#12281E`). On Today that block is the instrument card; in Diary it is the selected day; in Trends it is the bars; on a scanned meal it is the energy tile and the confirm button. Pine is both ink and action, so the interface never needs a "brand blue".

The signature is the **day dial**, paired with **top-down meal photos** on coloured tablecloths (sky, sage, blush, navy) that carry the only varied colour in the product. The dial is a 240° gauge, 20pt thick, opening downward. The eaten portion is filled in citron (`#D8F45B`) and *cut into segments by meal*, so the arc is literally built from today's plates. A dotted inner tick ring gives it an instrument feel, and the remaining calories sit in the middle in 64pt heavy rounded numerals.

**Key Characteristics:**
- Oat-white canvas `#F2F1EB`, white cards with a barely-there pine shadow (`#11261C` 5% / r16 / y6), no borders
- One pine object per screen; citron is used only on pine or as a small pill with pine text
- 240° citron day dial, 20pt stroke, segmented per meal, dotted tick ring inside
- SF Pro Rounded for every number; SF Pro for words; SF Pro Expanded caps for tiny eyebrows
- Top-down plate photos on four tablecloth colours, 24–26pt continuous corners

## 2. Color Palette & Roles

### Ink & action
- **Pine** `#12281E`: hero card, primary CTA, selected day capsule, chart bars, camera button, the energy tile.
- **Pine Raised** `#21402F`: dial track, progress tracks and chips that sit on pine.
- **On Pine** `#9FB5A8`: secondary text on pine.
- **Ink** `#11261C`: headlines and numerals on light surfaces.
- **Secondary** `#5E6B63`: descriptions, units, ingredient lists.
- **Tertiary** `#98A19A`: eyebrows, timestamps, axis labels, unselected tabs.

### Surfaces
- **Canvas** `#F2F1EB` is the only page background. **Surface** `#FFFFFF` for cards, icon buttons and the tab capsule. **Well** `#E8E7DF` for tracks, "remaining" bar ghosts and empty macro bar. **Hairline** `#E4E3DB` for row separators only.

### Accent discipline
- **Citron** `#D8F45B`: dial fill, today's bar, the "Snap a meal" capsule, status pills, the avatar, the AI sparkle badge. Text on citron is always pine; small supporting text on citron uses **Citron Deep** `#5C7A0B`.
- **Macro triad**: Protein `#FF7A55`, Carbs `#F4B92F`, Fat `#7E8BF5`. They colour 6–8pt dots, 5–12pt bars and nothing else. Coral doubles as the "over goal" cap on a bar and the streak flame.
- **Tablecloths**: sky `#B7CDE0` (breakfast), sage `#9DB8A3` (lunch), blush `#EBC4BC` (snack), navy `#3B5B88` (dinner). These exist only inside photos.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 700 | −0.9 | Screen title (Nov 29, Diary, Trends) |
| Hero Figure | SF Pro Rounded | 64pt | 800 | −2.0 | Calories left, centre of the dial |
| Figure | SF Pro Rounded | 44pt | 800 | −1.2 | Weekly average |
| Stat | SF Pro Rounded | 22–28pt | 700 | 0 | Macro grams, meal kcal, weight, streak |
| Title | SF Pro | 29pt | 700 | −0.8 | Meal name on the scan result |
| Section | SF Pro | 19pt | 700 | −0.3 | "Today's plates", "On this plate" |
| Eyebrow | SF Pro Expanded | 10.5pt | 600 | +0.7 | Uppercase slot labels (LUNCH · 12:48 PM) |
| Tab | SF Pro | 10.5pt | 500/700 | 0 | Tab labels |

Principles: numbers are always rounded and heavier than the words beside them; units are smaller, regular-weight and secondary. Eyebrows are the only uppercase text. Titles stay on one line.

## 4. Component & Surface Craft

- **Instrument card**: pine, 36pt continuous radius, 20pt side padding (16pt top, 18pt bottom). Dial on top with "Eaten" and "Goal" stats tucked into the two empty top corners, a 1pt white-8% divider, then three macro columns (dot + label, rounded value with `/ target g`, 6pt capsule bar on pine-raised).
- **Day dial**: 240pt square, arc from 150° to 390°; track pine-raised, fill citron, round caps; meal boundaries are 2pt pine cuts; inner ring of 1.5pt ticks at white 22%. A pine-raised status chip sits in the mouth of the arc.
- **Plate tile**: 124×124pt photo, 26pt radius, bottom black 55% gradient, slot name and kcal in white. A suggested meal gets a 26pt citron plus badge.
- **Meal card**: white, 32pt radius, 10pt padding; 112pt photo (24pt radius) with a 22pt citron sparkle badge; right column is eyebrow + time, name, one-line ingredients, then kcal and three macro dots on the baseline.
- **Scan pins**: 28pt white capsules (colour dot, name, portion) joined by a 1.3pt white leader line to a 9pt white anchor dot with a translucent halo.
- **Tab capsule**: floating, 66pt, white, shadow pine 12% / r22 / y10; four labelled tabs and a 52pt pine camera button in the centre. A short canvas fade sits behind it so scrolled content dissolves instead of colliding with the capsule.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 12pt; section gap 22pt; header to first block 12–16pt.
- Header is always eyebrow + 32pt title on the left, one or two 40pt controls on the right — no navigation bar.
- Scan result: 340pt full-bleed photo, then a canvas sheet with 34pt top corners overlapping the photo by 32pt; the confirm bar floats over a canvas fade.
- Bottom content inset ≥ 110pt so nothing rests under the tab capsule.

## 6. Data, Media & Interactive States

- **Bars**: 30pt wide, 9pt radius, pine. Anything above goal is a separate coral cap, split by a 2pt gap that lines up with the dashed goal line. Today is citron with a well-coloured ghost showing what is left. Value labels carry a surface-coloured backing so the dashed goal line never strikes through them.
- **Macro balance**: one 12pt bar split into three capsules with 3pt gaps; legend shows grams in rounded bold and share in tertiary.
- **Photos**: drawn offline — tablecloth, napkin, shadowed dish, layered ingredients with small lift shadows. Never desaturate or tint them.
- **Empty meal slot**: dashed 1.2pt tertiary outline, 28pt radius, white plus puck, one line of guidance.

## 7. Do's & Don'ts

**Do**
- Keep exactly one pine block as the anchor of every screen.
- Put pine text on citron and white text on pine — nothing else.
- Set every number in SF Pro Rounded with its unit smaller and lighter.
- Let photos supply the colour; keep chrome neutral around them.

**Don't**
- Don't use citron as body text or on white without a pine partner.
- Don't use macro colours for buttons, backgrounds or headings.
- Don't use red/green judgement colours; over-goal is a calm coral cap.
- Don't add borders to cards or use system grouped lists and navigation bars.
