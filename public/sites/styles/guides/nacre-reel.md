---
version: alpha
name: Nacre Reel
description: "A pure-black, media-first iOS style for a generative video studio: full-bleed stills and a tilted wall of rounded clips do the talking, bold white SF Pro headlines sit on the black below them, and one mother-of-pearl gradient (lavender, rose, sky, mint) marks the single thing to do next. A white arrow capsule, a silver selected plan card and a small violet badge complete the kit."
colors:
  primary: "#FFFFFF"
  accent: "#7D55E0"
  dark:
    canvas: "#000000"
    surface: "#131315"
    raised: "#1D1D20"
    dock: "#17171A"
    hairline: "#FFFFFF1F"
    outline: "#FFFFFF80"
    text: "#FFFFFF"
    secondary: "#A3A3AB"
    tertiary: "#6C6C74"
    violet: "#7D55E0"
    violet-soft: "#B9A4F5"
    nacre-lavender: "#CBC8F6"
    nacre-rose: "#F4CBDD"
    nacre-sky: "#A9D0F3"
    nacre-mint: "#C2EACB"
    silver-top: "#FFFFFF"
    silver-bottom: "#B4B4BE"
typography:
  display: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1.1px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  clip-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  plan-figure: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  caption: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  thumb: 14px
  plan: 20px
  tile: 22px
  mosaic: 24px
  card: 28px
  pill: 9999px
  dock: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  tile-gap: 10px
  card-gap: 12px
  section-gap: 26px
  pill-height: 54px
  arrow-pill-height: 58px
  dock-height: 66px
  mosaic-tilt: -9deg
---

# Design System: Nacre Reel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Nacre Reel is a screening room. The canvas is true black (`#000000`), so generated clips look projected rather than placed. Chrome is almost absent: no navigation bars, no dividers, no tinted panels — what is not a picture is white type on black.

Two things carry the identity. **The tilted wall**: on the cover, three columns of rounded stills are rotated −9°, staggered, bleed off every edge and dissolve into black. **Nacre**: a pale four-stop gradient — lavender `#CBC8F6`, rose `#F4CBDD`, sky `#A9D0F3`, mint `#C2EACB` — with a soft white sheen. It is pearly, never neon, and is reserved for the one primary action, for progress that is filling, and for a single headline word.

**Key Characteristics:**
- True black canvas; media runs full-bleed and fades into it, never a hard edge
- Tilted mosaic wall: 3 columns, 168pt tiles, 24pt radius, 10pt gaps, −9° rotation
- Nacre pill (54pt capsule, black semibold label, top sheen) as the sole primary CTA
- White arrow capsule (58pt, centred label, trailing `arrow.right`) for commit actions
- Bold, tightly tracked SF Pro headlines; one word per screen may be filled with nacre
- Near-black cards (`#131315`) with a 0.5pt white-12% hairline and no shadow
- Plan cards: black with 1pt white-50% outline; the selected one inverts to white-to-silver with a violet badge on its top edge
- Floating black dock capsule with a nacre "+" in the centre

## 2. Color Palette & Roles

- **Text** `#FFFFFF`: headlines, figures, selected tab. **Secondary** `#A3A3AB`: ledes, side-links, idle chips. **Tertiary** `#6C6C74`: idle tabs, axis labels, footnotes.
- **Canvas** `#000000` — the only background. **Surface** `#131315` — cards, prompt block, idle chips. **Raised** `#1D1D20` — credit chip, circular secondary buttons. **Dock** `#17171A` at 96%.
- **Glass** black 42% + white-16% hairline — the only chrome allowed on top of media.
- **Nacre** `#CBC8F6` → `#F4CBDD` → `#A9D0F3` → `#C2EACB`, leading to trailing; angular for rings, vertical for the "today" bar. Labels on nacre are pure black.
- **Violet** `#7D55E0`: badge fills with white label. **Violet soft** `#B9A4F5` on violet 20%: icon wells and status capsules. Violet annotates; it never fills a button.
- **Silver** `#FFFFFF` → `#B4B4BE`, black text: the selected plan card only.

Contrast: white on canvas 21:1; Secondary on Surface 7.4:1; black on the darkest nacre stop 12:1.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 38pt | 700 | −1.1 | Cover headline, two lines, one nacre word |
| Title | 34pt | 700 | −0.9 | Screen titles |
| Clip Title | 30pt | 700 | −0.8 | Detail headline under the hero |
| Figure | 38pt | 700 | −1.2 | Ring numeral |
| Plan Figure | 26pt | 800 | −0.6 | Credit amount in a plan card |
| Section | 20pt | 700 | −0.4 | Group heads, featured title |
| Lede / Pill | 17pt | 400 / 600 | 0 | Cover subtitle; button labels |
| Body | 15.5pt | 400 | 0 | Prompt text, line spacing +3.5 |
| Caption | 14pt | 600 | 0 | Tile prompts over media, 2 lines |
| Meta / Badge | 12.5 / 11.5pt | 500 / 700 | 0 | Counts, timestamps; capsules |
| Tab | 10.5pt | 500 | 0 | Dock labels |

One family (SF Pro); weight does the hierarchy. Sentence case, no all-caps eyebrows. Changing numerals use monospaced digits.

## 4. Component & Surface Craft

- **Nacre pill**: full-width 54pt capsule, inset white 45%→0% sheen on the top half. One per screen.
- **White arrow pill**: 58pt white capsule paired with a 58pt Raised circle for the secondary action.
- **Still**: picture in a continuous rounded rectangle with a white-8% 0.5pt inner stroke so dark images keep an edge on black.
- **Clip tile**: 22pt radius, bottom black gradient, prompt + model line inset 12pt, duration in a black-45% capsule top-right.
- **Featured card**: 28pt radius, 218pt tall, nacre badge over a 20pt bold title, glass play button.
- **Filter chips**: 36pt capsules; selected is solid white with black label.
- **Credit chip**: 34pt Raised capsule with a 16pt angular-nacre ring glyph.
- **Plan card**: 122pt tall, 20pt radius, "Weekly / amount / credits / price" set 10pt below centre so the label clears the badge; 22pt violet badge offset −11pt.
- **Dock**: 66pt floating capsule, five slots, centre is a 52×44 nacre capsule; selected tab white, idle Tertiary, no indicator shape.

## 5. Layout, Spacing & Rhythm

- Margin 20pt; card padding 18pt; tile gap 10pt; card gap 12pt; section gap 26pt.
- Cover: the wall fills the top 66%; text is bottom-anchored — badge, headline, lede (+12), pill (+26), sign-in line (+16).
- Feed: title row, chip rail, featured card, then a two-column grid alternating 232 / 180pt tiles so columns never align.
- Detail: hero is 42% of the safe height (max 340pt) plus the status-bar area and carries the player; actions are pinned to the bottom.
- Scrolling screens keep ≥130pt bottom inset and fade to black behind the dock; the strip under the dock (home-indicator area) is solid black.

## 6. Data, Media & Interactive States

- **Stills** are drawn in `Canvas` (dunes, moonlit tide, neon street, aurora, espresso pour, koi pond) from layered gradients, glows and seeded detail. Rich colour lives only inside pictures.
- **Credit ring**: 11pt stroke, white-10% track, angular nacre arc from 12 o'clock, figure centred.
- **Week bars**: 26pt capsules — past days white 20%, today vertical nacre, future days a dashed outline. Values above bars; no axes or gridlines.
- **Model rows**: violet icon well, name + clip count, credits right-aligned, 4pt nacre progress line.
- **Scrubber**: white-25% track, nacre elapsed fill, 11pt white knob. **Story segments**: 3.5pt capsules, done = nacre, upcoming = track.
- **Takes strip**: 62pt thumbnails; selected gets a 2pt nacre stroke, others drop to 62% opacity.
- **Pressed**: pills scale to 0.98; tiles dim 10%. **Disabled** pill: nacre at 45%.

## 7. Do's & Don'ts

**Do**
- Let media touch the screen edges and dissolve into black; put text on the black, not on a panel.
- Keep nacre scarce: one pill, the progress that is live, one headline word.
- Use the tilted wall for cover moments and an upright staggered grid for browsing.

**Don't**
- Don't use grey or tinted backgrounds, card shadows, or row separators.
- Don't saturate the gradient or add stops; nacre stays pastel and cool.
- Don't put a nacre pill and a white arrow pill on the same screen, or select two plan cards.
- Don't use system `List`, large-title navigation bars or all-caps labels.
