---
version: alpha
name: Smoke Aureole
description: "A late-night, prompt-first iOS style for a generative music app: a near-black canvas fogged with out-of-focus amber, olive and plum light, frosted white-8% capsules floating in the smoke, and one hero object per screen wrapped in an amber-to-magenta-to-violet aureole that leaks light beneath it. Selection is spoken in a single stage-gold; the only solid object is a pearl-white round button."
colors:
  primary: "#F6EEF3"
  accent: "#F5C83C"
  dark:
    canvas: "#0D0B0A"
    well: "#17131A"
    dock: "#1A1519"
    glass: "rgba(255,255,255,0.08)"
    glass-raised: "rgba(255,255,255,0.13)"
    hairline: "rgba(255,255,255,0.10)"
    ink: "rgba(255,255,255,0.94)"
    secondary: "rgba(255,255,255,0.58)"
    tertiary: "rgba(255,255,255,0.34)"
    gold: "#F5C83C"
    pearl: "#F6EEF3"
    halo-amber: "#F29A3A"
    halo-magenta: "#D14BB8"
    halo-violet: "#7B4BE0"
    smoke-amber: "#A85A18"
    smoke-olive: "#6B6A2A"
    smoke-rust: "#8A4A22"
    smoke-plum: "#5A2C7A"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.6px }
  track-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.6px }
  lyric-live: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.3px }
  prompt: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.35 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  switch: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
  whisper: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  artwork-small: 14px
  card: 26px
  halo-field: 30px
  artwork-hero: 38px
  pill: 9999px
  button: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 12px
  pill-gap: 12px
  section-gap: 28px
  pill-height: 40px
  switch-height: 46px
  send-button: 44px
  dock-height: 64px
---

# Design System: Smoke Aureole (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Smoke Aureole looks like a recording booth seen through a fogged window at 3 a.m. The canvas is near-black (`#0D0B0A`) but never flat: four or five very large circles of amber, olive, rust and plum sit behind everything at 28–55% opacity under a 90–100pt blur, then a top-heavy black veil pulls them back into the dark. The result is warm brown smoke in the upper two thirds and a plum-magenta undertow rising from the bottom edge.

On that smoke float **frosted capsules** — white at 8%, no visible border, no shadow. They are suggestions, filters, chips, round icon buttons. They never compete for attention.

The signature is **the aureole**: exactly one object per screen (the prompt field, the composing card, today's bar, the primary action) is a dark plum well (`#17131A`) with a 1.2pt rim running amber → magenta → violet, and the same gradient blurred 22pt and pushed 8pt down so light appears to spill out from under it. It is the place where the song is being made.

Colour words are rationed. **Stage gold** (`#F5C83C`) means *selected / live / now*. **Pearl** (`#F6EEF3`) is the one solid surface, reserved for the round send and play buttons with a black glyph.

## 2. Color Palette & Roles

### Ink
- **Ink** white 94%: headlines, prompt text, row titles, played waveform bars.
- **Secondary** white 58%: sub-lines, prompt excerpts, durations, units.
- **Tertiary** white 34%: whisper labels, unselected switch/tab labels, non-current lyric lines, axis letters.

### Surfaces
- **Canvas** `#0D0B0A` under the smoke layers.
- **Glass** white 8%: pills, chips, icon buttons, stat cards (26pt radius, 0.5pt white-7% edge).
- **Glass raised** white 13% + 1pt white-28% ring: the selected segment, chip or tab.
- **Well** `#17131A`: the inside of any aureole object.
- **Dock** `#1A1519` at 92%: tab capsule only.

### Accent discipline
- **Gold** `#F5C83C`: selected labels, the live lyric line, the playing row title, the "composing" eyebrow and dot, positive delta chip (gold on gold 14%). Never a large fill.
- **Aureole gradient** `#F29A3A → #D14BB8 → #7B4BE0`: rims, under-glow, today's bar, the credits ring, the leading mood bar. One per screen, plus at most one small data echo.
- **Magenta** `#D14BB8` alone: the liked heart, nothing else.
- **Pearl** `#F6EEF3`: send and play buttons only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 600 | −0.8 | Centred composer question, 2 lines |
| Title | SF Pro | 34pt | 700 | −0.8 | Left-aligned screen titles |
| Figure | SF Pro | 56pt | 600 | −1.6 | Hero stat; unit 18pt 500 secondary |
| Track title | SF Pro | 28pt | 700 | −0.6 | Player title |
| Live lyric | SF Pro | 20pt | 600 | −0.3 | Current line, gold |
| Prompt | SF Pro | 16.5pt | 400 | 0 | Text inside the aureole field |
| Row title | SF Pro | 16.5pt | 600 | 0 | Library rows |
| Pill | SF Pro | 15.5pt | 500 | 0 | Suggestion and action pills |
| Meta | SF Pro | 13.5pt | 400 | 0 | Excerpts, durations, captions |
| Switch | SF Pro | 13.5pt | 700 | +0.6 | Uppercase segment labels |
| Whisper | SF Pro | 14pt | 400 | 0 | Lowercase section hints |
| Tab | SF Pro | 11pt | 600 | 0 | Dock labels |

Principles: one family, contrast by weight and opacity. Uppercase is reserved for switch labels and tiny type tags; section hints are lowercase. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Aureole field**: 30pt continuous radius, Well fill, faint white 5% → clear top sheen, 1.2pt gradient rim at 85%. Under-glow: same gradient, inset 10pt per side, offset 8pt down, blur 22pt, opacity 55–75%. Padding 20pt leading, 10pt trailing and vertical; send button bottom-aligned.
- **Suggestion pill**: Glass capsule, 40pt tall, 17pt horizontal padding, centred, 12pt apart; widths vary naturally with copy.
- **Mode switch**: Glass capsule with 4pt inner padding; each segment 38pt tall, 16pt padding. Selected = raised glass + ring + gold label.
- **Pearl button**: solid `#F6EEF3`, black bold glyph; 44pt (send) or 70pt (play/pause). No shadow.
- **Library row**: 54pt blob artwork (14pt radius), title + one-line prompt excerpt, right column duration over a 9.5pt `VOCALS` / `INSTR` tag; 0.5pt white-6% separator starting at the text edge.
- **Blob artwork**: plum base, five seeded circles from the smoke/aureole palette blurred at 16% of the side, bottom black 35% vignette, white-12% hairline. Hero version (262pt, 38pt radius) adds five concentric white-9% rings and a pearl centre dot.
- **Dock**: floating capsule, 20pt side margins, 6pt inner padding, 52pt items; soft black shadow `45% / r24 / y10`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; player text block 24pt. Card gap 12pt; section gap 28pt.
- Composer is vertically centred and symmetric: chrome, question, suggestions, switch, aureole field, settings chips — separated by flexible space so the field rests in the plum glow at the bottom third.
- Library and Studio are left-aligned under a 34pt title. In Library the dock overlays a 140pt canvas fade that continues through the home-indicator area; Studio is sized so its last card ends about 20pt above the dock, with no fade.
- Side-by-side stat cards share one height (top-aligned content); dock icons sit in a 22pt box so all four labels share a baseline.
- The aureole object always has ≥ 26pt of clear space beneath it for its glow.

## 6. Data, Media & Interactive States

- **Waveform**: rounded bars at 50% of step width, seeded heights under a slow sine envelope; played = Ink, remaining = white 20%. 28pt tall in cards, 44pt in the player.
- **Bar chart**: 18pt capsules, white 16%; today is filled with the vertical aureole gradient plus a 12pt blurred duplicate, value labelled above, weekday letter in gold.
- **Ring**: 7pt track white 12%, angular aureole stroke with round cap, gold bolt glyph centred.
- **Mood bars**: 7pt tracks white 8%; the leader uses the aureole gradient and a gold percentage, the rest white 34%.
- **Composing state**: aureole card with gold dot + `COMPOSING`, prompt in 17pt medium, waveform filling with a percentage.
- **Pressed**: scale 0.97 and glass up to 13%; disabled send = white 14% circle with tertiary arrow.

## 7. Do's & Don'ts

**Do**
- Keep exactly one aureole object per screen and let its glow breathe.
- Let the smoke show: most surfaces stay translucent.
- Use gold only for what is selected or sounding right now.
- Centre the composer; left-align everything that lists or measures.

**Don't**
- Don't use flat black or cool grey backgrounds — the canvas is always warm smoke.
- Don't fill buttons with the gradient; it is a rim and a glow, plus one small data mark.
- Don't add photographs, album art or avatars; artwork is generated blobs.
- Don't introduce red/green status colours or drop shadows on glass.
- Don't use system `List`, navigation bars or opaque tab bars.
