---
version: alpha
name: Plasma Bezel
description: "A showroom-dark iOS style for wallpaper and personalisation apps: near-black canvas lit by two blurred plasma glows, oversized iPhone mockups cropped at the screen edges, a two-tone headline (light line over bold line), glass capsules with white hairlines, and one indigo-to-magenta gradient pill carrying a white knob. Content art supplies the colour; chrome stays black, white and plasma."
colors:
  primary: "#E84BF5"
  accent: "#2F6BFF"
  dark:
    canvas: "#05050A"
    surface: "#12111C"
    glass: "#FFFFFF12"
    hairline: "#FFFFFF3D"
    hairline-strong: "#FFFFFFB3"
    ink: "#FFFFFF"
    secondary: "#FFFFFFA8"
    tertiary: "#FFFFFF6B"
    magenta: "#E84BF5"
    pink: "#FF5BD0"
    violet: "#7B2CF5"
    indigo: "#2A14C9"
    blue: "#2F6BFF"
    gold: "#F6A93B"
    selected-well: "#0A1236"
typography:
  display-light: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 300, lineHeight: 1.12, letterSpacing: -0.4px }
  display-bold: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  shout: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 800, lineHeight: 1.1, letterSpacing: 0.2px }
  figure: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.4px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.35 }
  option: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 800, lineHeight: 1.1, letterSpacing: 0.4px }
  eyebrow: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 3px }
  badge: { fontFamily: SF Pro, fontSize: 9.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1px }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
  lock-time: { fontFamily: SF Pro Rounded, fontSize: 66px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  phone: 17%
  card: 26px
  collection: 28px
  tile: 26px
  floating-tile: 24px
  pill: 9999px
  chip: 9999px
  knob: 9999px
spacing:
  margin: 20px
  title-margin: 24px
  card-padding: 18px
  card-gap: 14px
  rail-gap: 12px
  chip-height: 38px
  option-height: 60px
  cta-height: 62px
  tab-height: 66px
  knob: 26px
---

# Design System: Plasma Bezel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark is the only mode.

## 1. Visual Theme & Atmosphere

Plasma Bezel is a dark showroom. The canvas is almost black (`#05050A`) and the only light in the room comes from two places: a pair of heavily blurred **plasma glows** in the upper corners (one blue, one magenta, 110–120pt blur) and the **wallpapers themselves**, shown inside oversized iPhone mockups. The phones are the heroes — a centre device at full strength, two neighbours cropped by the screen edges — so the screen always reads as a slice of a longer shelf.

Below the hardware the image dissolves into black, and type takes over with the signature **two-tone headline**: one line in SF Pro Light, the next in Bold, same size, same white. Under it sits the single call to action, a 62pt **gradient pill** running indigo → violet → magenta with a small white knob parked at its right end, like a switch already thrown.

Chrome is glass: 7% white fills with a 1pt white hairline, always capsule or 26pt continuous corners. Colour belongs to content art and to the plasma gradient — nothing else is tinted.

**Key Characteristics:**
- Near-black canvas `#05050A` with two blurred corner glows (blue `#2F6BFF`, magenta `#E84BF5`)
- Oversized iPhone mockups, 17% corner ratio, gradient white bezel stroke, neighbours cropped off-screen
- Two-tone headline: Light 300 line over Bold 700 line, identical size
- Gradient CTA pill, 62pt, white 26pt knob at trailing edge, coloured glow shadow beneath
- Glass capsules and cards: white 7% fill + white 24% hairline
- Paired radio capsules; selected = deep navy well `#0A1236` + 1.5pt blue stroke
- Gradient uppercase "shout" line (magenta → violet → blue) used once per screen at most

## 2. Color Palette & Roles

### Base
- **Canvas** `#05050A`: the only background; also the fade colour under hardware.
- **Surface** `#12111C` at 92%: tab capsule body.
- **Glass** white 7%: chips, icon buttons, stat cards, unselected option capsules.
- **Hairline** white 24% (1pt): every glass edge. **Strong hairline** white 70% (1.2pt) only on square collection cards, echoing a device bezel.

### Text
- **Ink** `#FFFFFF`: headlines, figures, CTA label.
- **Secondary** white 66%: metadata, captions, card eyebrows.
- **Tertiary** white 42%: inactive tabs, inactive axis labels.

### Plasma
- **CTA cool** `#2410C9 → #5A22F0 → #D24BF7`: default progress action ("Continue").
- **CTA hot** `#6A12E0 → #C92BEF → #FF4FD8`: committing action ("Set Wallpaper") and the selected filter chip.
- **Headline gradient** `#F04BF2 → #8A4BFF → #2F7BFF`: uppercase shout line and brand eyebrow only.
- **Blue** `#2F6BFF`: selection — radio dot, selected capsule stroke, delta chip.
- **Gold** `#F6A93B` / pink `#FF8BE6`: laurel pair. Never used for text.

## 3. Typography & Hierarchy

- **Headline**: 28pt, Light 300 line over Bold 700 line, tracking −0.4.
- **Shout**: 26pt Heavy uppercase in the headline gradient, paired with a Light uppercase line.
- **Figure** 34pt Bold · **Section** 20pt Bold · **CTA** 18pt Bold · **Card title** 16pt Bold over 14pt Regular.
- **Body / meta** 14pt Medium · **Option** 12.5pt Heavy uppercase +0.4 · **Eyebrow** 13pt Heavy +3 · **Badge** 9.5pt Heavy +1 · **Tab** 11pt Semibold.

Principles: weight contrast replaces size contrast — the two headline lines never differ in size. Uppercase is reserved for the shout line, option titles and badges. Numbers always use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Phone mockup**: aspect 1 : 2.06, corner radius 17% of width, black body, wallpaper inset 5pt (at 220pt width), 1.4pt bezel stroke in a white 55% → 10% → 30% diagonal gradient. Lock overlay: island capsule, date line, 66pt rounded clock at 82% white, two circular gauges, flashlight and camera keys, home bar. Where the device bottom dissolves into the canvas fade (cover carousel), the keys are hidden so no glyphs ghost through behind the eyebrow. Centre device casts a shadow tinted with its wallpaper's dominant hue (r36–40, 35–45%).
- **Gradient pill**: capsule, 62pt, leading→trailing gradient, 1pt inner stroke white 35% → 5%, centred label, 26pt white knob 20pt from the trailing edge with an 11pt heavy violet glyph, glow shadow `violet 55% / r24 / y12`.
- **Option capsule**: 60pt, 20pt radio ring, uppercase title + regular subtitle. Always shown in pairs of equal width.
- **Collection card**: 150×150, 28pt radius, art full-bleed, bottom 50% black scrim, bold title + regular subtitle, strong hairline.
- **Wallpaper tile**: 138×284, 26pt radius, badge capsule top-left (black 45% + hairline), name and heart count on a bottom scrim.
- **Glass card**: 26pt radius, 18pt padding, glass fill + hairline; no shadow.
- **Feature card**: same radius, diagonal plasma fill, hairline white 22%, violet glow shadow, laurel pair flanking the headline figure, 1pt divider, three equal stat columns.
- **Tab capsule**: floating, 20pt margins, 66pt tall, `#12111C` 92%, hairline, violet glow; active item uses a pink → violet gradient foreground. Every glyph sits in a fixed 24pt-tall slot so all four labels share one baseline.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt for cards and pills; 24pt for headline blocks.
- Hero phone starts ~62pt from the top; neighbours sit ±268pt off-centre, scaled 0.93 and dropped 34pt.
- Order at the bottom is fixed: page dots → eyebrow → two-tone headline → 22pt → pill → 18pt → reassurance line.
- Rails scroll horizontally with 12pt gaps and deliberately end mid-card.

## 6. Data, Media & Interactive States

- **Bars**: 22pt-wide capsules. Past days white 20%; today a vertical pink → violet → indigo gradient with magenta glow; future days a 10pt stub at white 8% with no value label.
- **Share bars**: 8pt capsule track white 10%, fill uses the palette's own two-stop gradient, normalised to the largest share.
- **Selected**: blue stroke + navy well (options) or hot gradient fill (chips). **Pressed**: scale 0.97, glow shadow halves. **Disabled**: pill desaturates to white 12% with knob at 40%.
- **Imagery**: all wallpapers are drawn locally with Canvas — no photography, no remote assets.

## 7. Do's & Don'ts

**Do**
- Crop neighbour phones at the screen edge; the shelf should feel longer than the screen.
- Keep both headline lines the same size and let weight carry the hierarchy.
- Use exactly one gradient pill per screen, knob on the right.
- Tint the hero shadow and ambient glow from the featured wallpaper.

**Don't**
- Don't place type directly on wallpaper art without the canvas fade or a scrim.
- Don't fill glass cards with colour or give them drop shadows.
- Don't use the plasma gradient for body text, icons in lists, or more than one card.
- Don't use system `List`, grouped forms, or a standard navigation bar.
