---
version: alpha
name: Sesame Griddle
description: "A warm, appetite-first iOS style for a flame-grill counter: toasted-cream canvas, cocoa-brown ink instead of black, chunky SF Rounded in heavy and black weights, one fire-red capsule per screen, and flat Canvas-drawn food sitting on yolk and orange discs. Secondary actions are cocoa outlines; offers are small square-cornered cocoa tags; a single leaf-green block is reserved for promotions."
colors:
  primary: "#D62300"
  accent: "#FF8732"
  light:
    canvas: "#F5EBDC"
    stage: "#F1DFC0"
    surface: "#FFFAF1"
    hairline: "#E4D4BC"
    ink: "#502314"
    secondary: "#8A6A58"
    tertiary: "#B9A392"
    fire: "#D62300"
    orange: "#FF8732"
    yolk: "#FFAA00"
    leaf: "#198737"
    bun: "#F39A3D"
    bun-deep: "#DE7C22"
    patty: "#5C2B12"
    cheese: "#FFC42E"
    lettuce: "#58A83A"
    tomato: "#E2372B"
  dark:
    canvas: "#1E120C"
    stage: "#2A1A11"
    surface: "#2F1E15"
    hairline: "#45301F"
    ink: "#F5EBDC"
    secondary: "#C2A792"
    tertiary: "#84695A"
    fire: "#F03A14"
    leaf: "#2BA14B"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 37px, fontWeight: 900, lineHeight: 1.05, letterSpacing: -1px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 58px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  title: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 900, lineHeight: 1.1, letterSpacing: -0.8px }
  section: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 900, lineHeight: 1.15, letterSpacing: -0.5px }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.3px }
  pill: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 800, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.2px }
  tag: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 800, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tag: 6px
  offer-button: 9px
  fact: 16px
  card: 24px
  panel: 28px
  hero: 34px
  pill: 9999px
  disc: 9999px
spacing:
  margin: 16px
  text-margin: 20px
  card-padding: 10px
  panel-padding: 20px
  card-gap: 12px
  section-gap: 22px
  pill-height: 54px
  chip-height: 40px
  tab-indicator: 3px
---

# Design System: Sesame Griddle (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Sesame Griddle looks like a paper tray liner come to life. The whole app sits on **toasted cream** (`#F5EBDC`) — the colour of a bun's cut face — and every piece of text is **cocoa brown** (`#502314`) rather than black, so the interface never goes cold. On that warm, quiet ground the food does the shouting: flat, geometric burgers, fries and cups drawn in `Canvas`, each parked on a **yolk or orange disc** like a sticker on kraft paper.

Type is the second half of the personality. Everything is **SF Pro Rounded**, and headlines are set at weight 900 with tight negative tracking so they read as plump, bitten-off, almost edible letterforms.

Colour is disciplined around appetite. **Fire red** (`#D62300`) belongs to the one thing you should tap: the full-width capsule, the add button, the Redeem pill. Its partner is always a **cocoa outline capsule** of the same size. **Leaf green** (`#198737`) appears as one full promotional block per screen at most.

**Key Characteristics:**
- Toasted-cream canvas `#F5EBDC`; lighter `#FFFAF1` cards with no border and no shadow — separation is by tone alone
- Cocoa ink `#502314` for all text and outlines; never pure black, never grey
- SF Pro Rounded 800–900 for anything with a name or a number; Medium for explanation
- One fire-red capsule (54pt) per screen, paired with a 1.5pt cocoa-outline capsule
- Canvas-drawn food on yolk `#FFAA00` / orange `#FF8732` discs; a deeper sand stage `#F1DFC0` for hero panels
- Square-ish offer tags (6pt radius): cocoa fill with cream text, or cocoa outline

## 2. Color Palette & Roles

### Ground
- **Canvas** `#F5EBDC` — the only screen background, including the tab bar and order bar.
- **Stage** `#F1DFC0` — hero panel, product stage, segmented-control track, time chip.
- **Surface** `#FFFAF1` — menu cards, stat tiles, location row, circular icon buttons.
- **Hairline** `#E4D4BC` (1pt) — tab bar rule, row dividers, empty bars.

### Ink
- **Cocoa** `#502314` — headlines, prices, outlines, selected chip fill, offer tag fill, the dark rewards card.
- **Secondary** `#8A6A58` — descriptions, calories, labels.
- **Tertiary** `#B9A392` — inactive steppers, non-highlighted bar values.

### Heat
- **Fire** `#D62300` — primary capsule, add button, badge, eyebrow, "See all", the peak bar.
- **Orange** `#FF8732` / **Yolk** `#FFAA00` — discs behind food, bar fills, progress gradient (yolk → orange).
- **Leaf** `#198737` — promo block, location pin, positive delta (on 13% tint).

### Food pigments (illustration only)
Bun `#F39A3D → #DE7C22`, sesame `#FFF1D6`, patty `#5C2B12`, cheese `#FFC42E`, lettuce `#58A83A`, tomato `#E2372B`. These never colour UI chrome.

Contrast: Cocoa on Canvas 11.2:1; white on Fire 5.1:1; Secondary on Surface 4.7:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Rounded | 58pt | 900 | −2 | Seeds balance |
| Display | SF Pro Rounded | 37pt | 900 | −1 | Cover headline, two lines |
| Product title | SF Pro Rounded | 29pt | 900 | −0.8 | Detail name |
| Section | SF Pro Rounded | 23pt | 900 | −0.5 | "Fan Favorites" |
| Row title | SF Pro Rounded | 17pt | 800 | −0.3 | Menu item names |
| Pill | SF Pro Rounded | 17pt | 800 | 0 | Capsule labels |
| Body | SF Pro Rounded | 14.5pt | 500 | 0 | Descriptions |
| Meta | SF Pro Rounded | 13pt | 500 | 0 | Calories, captions |
| Eyebrow | SF Pro Rounded | 11.5pt | 800 | +1.2 | Caps labels in fire or pale orange |
| Tab | SF Pro Rounded | 11.5pt | 500 / 800 | 0 | Tab labels; selected goes heavy |

Principles: Title Case for names and buttons, sentence case for explanation. Caps are allowed only on eyebrows and the wordmark. Prices are always weight 900 in cocoa — never red.

## 4. Component & Surface Craft

- **Fire capsule**: 54pt tall, full width, `#D62300`, white 17pt heavy label with a 15pt bold glyph to its left. Outlined twin: clear fill, 1.5pt cocoa stroke, cocoa label.
- **Menu card**: Surface, 24pt continuous radius, 10pt padding. 96pt art badge (disc at 82% + food) · name / note / price row · 38pt red circular plus.
- **Offer tag**: 24pt tall, 6pt radius, tag glyph + 12pt heavy label. Filled cocoa for an applied deal, outlined cocoa for an available one.
- **Promo block**: Leaf green, 28pt radius, 172pt tall; pale-orange eyebrow, cream 28pt headline, cocoa 9pt-radius "Add offer" button; burger overlaps the right edge on a 12% white disc.
- **Category chips**: 40pt capsules; selected is cocoa with cream text, others a 1.5pt cocoa-28% outline.
- **Rewards card**: cocoa block, 30pt radius, orange disc bleeding off the top-right corner with a cocoa crown cut into it; 12pt progress capsule.
- **Segmented size picker**: Stage track, 4pt inset, selected segment is a cocoa capsule.
- **Tab bar**: five items on canvas; selected gets a 3pt cocoa bar at the very top edge, red glyph and heavy label.

## 5. Layout, Spacing & Rhythm

- Cards and panels use a 16pt screen margin; free-standing text aligns at 20–22pt so it sits optically inside the card radius.
- Card gap 12pt; section gap 22pt; panel padding 20pt.
- Detail: a 400pt sand stage bleeds under the status bar; the cream sheet rises over it with 34pt top corners, and the order bar is pinned with a 1pt rule.

## 6. Data, Media & Interactive States

- **Illustration**: all food is flat vector — no outlines, no gradients beyond a two-stop bun shade, one soft cocoa-16% ground ellipse. Cheese always drips one triangle.
- **Bars**: 9pt-radius columns, orange fill; the peak day is fire red with its value in red; a zero day is a 10pt hairline stub and an en dash.
- **Progress**: 12pt capsule, yolk → orange gradient on white-14% track (on cocoa).

## 7. Do's & Don'ts

**Do**
- Give each screen exactly one fire-red capsule and pair it with an outline twin when there is a second choice.
- Put food on a disc — yolk for hero items, orange for sides.

**Don't**
- Don't use black, grey, or pure white anywhere, including shadows.
- Don't add drop shadows or borders to cards; tone separates surfaces.
- Don't use red for prices or body text, and don't use green for buttons.
- Don't float the tab bar or blur it; it is printed on the same cream paper.
