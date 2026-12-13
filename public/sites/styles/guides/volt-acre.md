---
version: alpha
name: Volt Acre
description: "A night-run territory game in iOS form: forest-black canvas, one electric volt green, a tilted street-grid map whose blocks light up when you circle them, heavy italic grotesque for every shout and number, and monospaced caps for every label. A vertical coordinate ticker and a glowing route line are the only decoration. Ember orange appears solely where a rival threatens your turf."
colors:
  primary: "#3DF53A"
  accent: "#FF7A3D"
  dark:
    canvas: "#0A110C"
    surface: "#121C15"
    raised: "#1A281D"
    hairline: "#25372A"
    volt: "#3DF53A"
    volt-deep: "#1E8F24"
    volt-ink: "#06220A"
    ember: "#FF7A3D"
    ink: "#F4F8F2"
    secondary: "#9DB0A1"
    tertiary: "#5F7365"
typography:
  hero-figure: { fontFamily: SF Pro, fontSize: 88px, fontWeight: 900, fontStyle: italic, lineHeight: 1.0, letterSpacing: -4.5px }
  display: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 900, fontStyle: italic, lineHeight: 0.98, letterSpacing: -1.8px }
  title: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 900, fontStyle: italic, lineHeight: 1.0, letterSpacing: -1.5px }
  figure: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 900, fontStyle: italic, lineHeight: 1.0, letterSpacing: -1.2px }
  metric: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 900, fontStyle: italic, lineHeight: 1.0, letterSpacing: -0.8px }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  body-strong: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.35 }
  button: { fontFamily: SF Mono, fontSize: 15px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.6px }
  label: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.2px }
  ticker: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 2px }
  tab: { fontFamily: SF Mono, fontSize: 10px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.2px }
rounded:
  block: 4px
  bar: 8px
  tile: 22px
  card: 26px
  hero: 28px
  pill: 9999px
spacing:
  margin: 20px
  cover-margin: 28px
  card-padding: 18px
  tile-gap: 10px
  card-gap: 12px
  section-gap: 28px
  button-height: 60px
  row-padding: 14px
---

# Design System: Volt Acre (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Volt Acre looks like a city at 6 a.m. seen through a running watch. The canvas is a **forest-black** (`#0A110C`) — black with a clear green cast, never neutral grey. On it there is exactly one loud colour: **volt green** (`#3DF53A`), used the way a hi-vis vest is used — small area, total attention.

The signature object is the **turf map**: a street grid tilted 14–22° off axis, drawn as rounded 4pt blocks separated by dark streets, every third street a wider avenue. Unclaimed blocks are barely-there white at 4–7%. Blocks you hold fill volt at 20% with a 1pt volt edge. A run is a 3pt volt line with a blurred 9pt glow that follows the streets and closes into a loop; whatever it encloses is yours.

Voice is split in two. Anything the app **shouts** — headlines, distances, ranks — is black-weight italic grotesque with tight negative tracking, leaning forward like a runner. Anything the app **reports** — labels, buttons, timestamps, coordinates — is monospaced caps with wide tracking, like telemetry. Plain SF Pro exists only for sentences.

**Key Characteristics:**
- Forest-black canvas `#0A110C`; surfaces step up in green-black (`#121C15`, `#1A281D`) with 1pt `#25372A` hairlines, no shadows
- One accent: volt `#3DF53A`. Text on volt is always `#06220A`, never white
- Tilted street-grid map with glowing loop route as hero imagery — no photography
- Black italic display type (weight 900) for headlines and every key number
- Monospaced caps, +1.2 tracking, for labels; section heads prefixed `//`
- Vertical volt coordinate ticker running up the left edge of the cover
- Full-capsule 60pt volt button with mono label and a soft volt glow
- Ember `#FF7A3D` reserved for rivals: lost blocks, contested edges, inbound runners

## 2. Color Palette & Roles

### Ground
- **Canvas** `#0A110C` — every screen background and the tab bar.
- **Surface** `#121C15` — cards, stat tiles, metric strip.
- **Raised** `#1A281D` — bar tracks, avatar discs, inactive split bars.
- **Hairline** `#25372A` — 1pt card strokes, 0.5pt row separators, dashed chart gridlines.

### Signal
- **Volt** `#3DF53A` — primary button, held blocks, route line, today's bar, deltas in your favour, selected tab, one highlighted stat tile per screen.
- **Volt Deep** `#1E8F24` — past-day bars; volt that has "cooled".
- **Volt Ink** `#06220A` — the only foreground allowed on a volt fill.
- **Ember** `#FF7A3D` — rival turf (16% fill), contested blocks (dashed 1pt edge), negative deltas, threat copy. Never a button.

### Text
- **Ink** `#F4F8F2` — headlines, figures, names.
- **Secondary** `#9DB0A1` — sentences, section heads.
- **Tertiary** `#5F7365` — units, timestamps, inactive tabs.

Contrast: Ink on Canvas 17.6:1; Volt on Canvas 12.9:1; Volt Ink on Volt 12.1:1; Secondary on Surface 7.6:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Pro Italic | 88pt | 900 | −4.5 | Season distance; unit in 30pt volt italic |
| Display | SF Pro Italic | 46pt | 900 | −1.8 | Cover headline, two lines, centred, caps |
| Title | SF Pro Italic | 36pt | 900 | −1.5 | Run name, one line, caps |
| Figure | SF Pro Italic | 34–54pt | 900 | −1.2 to −2 | Tile values, blocks held |
| Metric | SF Pro Italic | 22–24pt | 900 | −0.8 | Metric strip, card totals, feed deltas |
| Body | SF Pro | 16pt | 400 / 600 | 0 | Feed sentences: name 600 Ink, action 400 Secondary |
| Button | SF Mono | 15pt | 600 | +1.6 | Capsule labels, caps |
| Label | SF Mono | 10.5–12pt | 500 | +1.2 | Section heads, units, chips, badges |
| Ticker | SF Mono | 11pt | 500 | +2.0 | Rotated −90° coordinates in volt |

Principles: italic black shouts, mono reports, regular sans explains. Display copy is always upper case.

## 4. Component & Surface Craft

- **Turf map**: Canvas-drawn, 9×9 grid scaled 1.5–1.75× the frame and rotated; block radius 4pt, street gap 2.5pt, avenue gap 5pt. Fades into the canvas via a vertical gradient.
- **Route**: 3pt volt stroke, round joins, over a 9pt 70%-volt stroke blurred 7pt. Start/finish marker: 12pt Ink dot, 3pt volt ring, 26pt 22% volt halo.
- **Volt button**: 60pt capsule, volt fill, Volt Ink mono label, shadow `volt 35% / r22 / y8`. One per screen.
- **Hero card**: 28pt continuous radius, 280pt tall, map clipped inside and scrimmed to Surface 86–97% across its lower third so the figure never sits on lit blocks, live chip top-left, italic figure bottom-left, 44pt volt circle arrow bottom-right.
- **Stat tile**: 22pt radius, 14pt padding: mono label, italic figure, mono note in volt. Exactly one tile per row may invert to solid volt.
- **Chips & badges**: capsules 26–30pt tall, Canvas at 80% over maps or a hairline outline elsewhere; a 7pt volt dot marks "live".
- **Wire row**: 44pt initials disc (Raised; solid volt for you), two-line sentence, mono meta line, right-aligned italic delta in volt or ember. 0.5pt separators start at the text edge.
- **Tab bar**: flat Canvas with top hairline; four items; selected item is volt with a 22×3pt volt capsule above the glyph.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (28pt on the cover, where everything is centred).
- Card padding 18pt; tile gap 10pt; card gap 12pt; section gap 28pt.
- Cover: map fills the top 55% with the lit loop kept in the top third, clear of the wordmark; copy stack hugs the bottom; ticker sits 12pt from the left edge, 34pt below the status bar.
- Detail: map is full-bleed under the status bar, 400pt tall; content begins on the gradient fade, CTA pinned above the home indicator.

## 6. Data, Media & Interactive States

- **Week bars**: seven 96pt Raised tracks, 8pt radius; filled portion Volt Deep, today solid volt with a volt value above; future days at 45% track opacity.
- **Split bars**: height encodes speed (faster = taller); all Raised except the fastest split in volt.
- **Pace line**: 76pt plot, 2.5pt volt stroke, volt 28% → 0% area fill, three dashed hairline gridlines, Ink dot with volt halo on the latest point. Faster plots higher.
- **Deltas**: `+8` volt, `−3` ember, `!` ember for live threats — italic, never with arrows or pills.
- **Block states**: neutral (white 4–7%), held (volt 20% + edge), rival (ember 16% + 45% edge), contested (ember 10% + dashed edge).

## 7. Do's & Don'ts

**Do**
- Keep volt under roughly 10% of any screen; let the black do the work.
- Tilt the map. An axis-aligned grid reads as a spreadsheet, not a city.
- Put Volt Ink on volt, every time.

**Don't**
- Don't introduce a second bright hue; ember is a warning, not a brand colour.
- Don't set display type upright or lighter than black weight.
- Don't use shadows for elevation — only the volt button glows.
- Don't use photographs, emoji, or system `List`/grouped styles.
