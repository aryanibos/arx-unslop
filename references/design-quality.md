> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](../LICENSE).

# Design quality — scroll moments, defaults, patterns, checkpoints

This file is the design-quality layer of arx-unslop: what makes a rebuilt page feel
designed instead of generated, when the page is a landing page, a hero, or any screen
where scrolling is part of the experience. Read it at step 3 (when the direction is
agreed), step 6 (when the screen is rebuilt), and step 7 (when it is verified).

## Where it comes from

The defaults and the pattern menu below are adapted from Scrolltide AI Studio
(Scrolltide, MIT — see the credit in `CHANGES.md`): its house style was measured from
317 published builds, and its scroll patterns are the working shapes those builds use.
The words here are arx-unslop's own; the measurements are theirs, restated.

What did **not** come over: Scrolltide's nine free library builds. Their licence lets
anyone use them to build websites, but forbids redistributing them as templates,
prompts, themes or kits — so they are not bundled in this skill. The registry notes
them as a reference source in `references/providers.md` (P6). Nothing here downloads
their assets or reproduces their source.

## 1. One scroll moment

A page people remember has **one thing that happens because the visitor scrolls**:
a camera that moves, layers that part, a route that draws itself, a reel that slides
past. Everything else on the page stays still enough for that one thing to read.

- Name the moment in one sentence before building ("scrolling cranes the camera from
  the shopfront to the watch on the counter"). If the moment cannot be named in one
  sentence, the page does not have one yet — propose one, or build a quiet page with
  no scroll moment at all.
- For a landing page or hero, the scroll moment is part of the direction (step 3):
  ask for it in the content ask-gate alongside the section content, with the pattern
  menu in section 3 as options when the user has no reference.
- One moment per page. Two heavy stages can share a page only when ordinary sections
  separate them — never in the same viewport.

## 2. Design defaults

Use these when the direction does not already set a value, and when
design-taste-frontend is not installed. Where the two disagree, the installed
taste-skill wins; where a direction the user picked sets a value on purpose, that
value wins.

### Ground

The page colour is the stage the media sits on, never a decoration.

- **Dark ground is ink, not black.** Tinted near-blacks (`#04050a`, `#05070c`,
  `#07080b`, `#03060a`) — pure `#000000` is the rare exception.
- **Light ground is paper, not white.** Warm stone (`#e9e1d3`, `#efe9df`, `#f2eee6`,
  `#ebe8e1`) — pure `#ffffff` is the rare exception.
- Set the ground on `html` and `body` in the first CSS rule, so nothing flashes
  before it paints.
- When a pinned stage ends, its last layer carries a solid block of the next
  section's colour below it — an apron — so the stage climbs off and the page
  continues with no seam.

### Accent

**One accent hue per page.** It goes on small working parts: an eyebrow label, a
status dot, a progress bar, the one highlighted word, a focus ring. Cards and panels
stay neutral (graphite on dark, stone on light) with a faint inset highlight. Give
the richness to the media, not to colour washes.

Never give each card or tile its own coloured glow, and never use a purple-to-blue
gradient as the page's visual. A row of orange, violet and mint corner glows reads
as generated filler.

### Type

- **One or two families** (three when it is display + text + a mono for readouts).
  Text and UI default to Inter; display takes character from the brand (Satoshi,
  Michroma, Bodoni Moda, Playfair Display, Archivo, Fraunces, Anton); readouts and
  labels take a mono (JetBrains Mono, Geist Mono, IBM Plex Mono, Martian Mono).
- **The one serif word.** In a sans headline, set the single word doing the work in
  an italic serif ("Not *Machines*", "a little *theatre*"). One word, not a phrase.
  Instrument Serif italic is the usual pick.
- **Display sizes are fluid.** Section heads `clamp(…, 5vw, 64px)`; heroes
  `clamp(…, 6vw, 80px)` to `clamp(…, 8vw, 104px)`.
- **A wordmark that must run edge to edge is sized by measurement, not `vw`.**
  Measure it at a probe size and scale it to the container — font advance widths
  make `vw` guesses overflow or fall short.
- **Tracking:** body and UI `-0.01em`; display `-0.02em` to `-0.04em`; uppercase
  mono labels `+0.08em` to `+0.2em`.
- **Line height:** display at `1`; huge display at `0.9` to `0.95`; body at 1.5
  to 1.6. Numbers that change (counters, clocks, prices) get
  `font-variant-numeric: tabular-nums`.

### Shape

- **Actions are pills:** `border-radius: 999px`.
- **Cards sit at 28px.** Technical parts are crisp: 2–6px for tags, HUD frames,
  film stills and data chips.
- Inside a rounded container, an inner shape's radius is the outer radius minus
  the gap, or square.

### Motion

Timed motion (entrances, hovers, state changes):

| Use | Curve |
|---|---|
| Entrances and reveals | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Softer entrances | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Pops, toggles, checks | `cubic-bezier(0.34, 1.56, 0.64, 1)` (spring overshoot) |
| Leg and card swaps | `cubic-bezier(0.2, 0.7, 0.1, 1)` |
| Sheets and state swaps | `cubic-bezier(0.65, 0, 0.35, 1)` |

Durations: **200ms** for hovers; **250–400ms** for UI state; **600–800ms** for
entrances; **1.2–1.6s** for big reveals and preloader exits.

Scroll-driven motion is different: it is not timed at all. It is **arithmetic on
scroll progress** — each beat is a range of progress, eased inside its range
(`easeOutCubic` or `smoothstep`). Never put a CSS transition on a property the
scroll writes every frame.

### Scroll

- **One `requestAnimationFrame` loop runs the page.** It advances the smooth
  scroller (Lenis, `lerp: 0.09`) and every section reads its own progress and
  writes styles directly. Scroll never goes through framework state.
- **Stage lengths:** a full scroll film most often runs **600vh**; a single pinned
  beat runs **200–450vh**. Use `svh` for stage heights so mobile browser bars do
  not resize the stage mid-scroll.
- **Frames, not video, for scrubbing.** A scrubbed film is a canvas frame
  sequence; writing `currentTime` on a `<video>` every tick produces async seeks
  that drop under fast scrolling, while a decoded frame is an array index.
- **Speed-ramp long films.** Map scroll progress to film time through a monotone
  curve: flat stretches hold on the beats that matter, steep stretches travel.
- **One heavy thing per viewport.** A frame film, a WebGL scene or a layered
  stage — not two at once.

### Media

- **Download, never hotlink.** Every asset lives in the project's own `public/`
  and ships with it.
- **Two cuts of everything that fills the screen:** landscape and portrait, so
  phones get a composition, not a crop.
- **Layered stills are cut from one render**, so every layer shares one crop and
  stays registered at every viewport.
- **WebP for frames and layers; H.264 MP4 plus VP9 WebM for looping video**,
  with a poster. Generated imagery is fine; say so on the page if the brand is
  real.

### Words

- **All copy in one content file**, so a rebrand is one file.
- **Specific numbers with units** carry more than adjectives: "384,400 km",
  "481 frames", "Two commissions open this winter".
- **Live readouts** give a page texture: a mission clock, an elevation, a local
  time, a countdown. Mono, small, tracked out, at reduced opacity.
- Headlines are short, with a line break where the thought breaks. Buttons say
  what happens ("Reserve a seat", "Commission a button").
- Never invent a real company's prices, reviews or customer counts.

### Always

- `prefers-reduced-motion` honoured: no smooth scrolling, scroll mappings still
  apply but without smoothing, ambient loops stop, the final state of every
  entrance is shown.
- Pointer-only effects switched off under `(hover: none)`.
- Every reveal visible without JavaScript: hide reveal targets only once a `js`
  class is on `<html>`.
- No sideways scroll at 390, 768, 1280 or 1920 wide.
- Real `<title>`, alt text on meaningful images, `aria-hidden` on decorative
  layers, visible focus.

### Never

- Rainbow glows on cards, glassmorphism stacked on glassmorphism, blobs as the
  visual.
- Two scroll libraries, or an animation library layered on a hand-written loop.
- A pinned stage that scroll-jacks: smoothing is the only change to how the page
  scrolls.
- Placeholder boxes or grey rectangles where media should be. With no media,
  build a type-led page.
- Stock-photo heroes with a dark overlay to make the text readable.

## 3. Scroll patterns — the menu

One scroll moment plus quiet support: reveals for the sections below, one type
move, readouts if the brand suits an instrument feel. A typical long page, top to
bottom: a layered or film stage (440–600svh), an ordinary section with reveals, a
drawn path or a reel (340–380svh), a section of cards, a closing band with a
fitted wordmark.

| Pattern | Reach for it when |
|---|---|
| **One loop, pinned stages, beats as windows** | Always, for anything the scroll drives. The base every other pattern sits on. |
| **Frame-sequence film with speed ramps** | The visitor should play a camera move, a turn or a reveal with the scrollbar. |
| **Layered stage cut from one render** | Depth from stills: a scene that parts as you scroll. |
| **Path that draws itself, with a rider and a counter** | A route, a timeline, a process with an order. |
| **Sideways reel with a focus line** | 3–6 stills or cards to pass through in sequence. |
| **Type moves** (fit-to-width wordmark, resolving title, live readouts, blended nav, the serif word) | Big type, instrument-panel texture, a nav over changing backgrounds. |
| **Reveals that never leave a blank page** | Every section between and below the stages. |
| **Looping video hero with a CSS entrance** | A single screen with an ambient film. |

Offer these as the pattern options in the content ask-gate when a landing or hero
section has no reference: name the moment first, then the pattern that carries it.
A section that needs none of them is a quiet section — say so, and do not force a
scroll effect onto it.

## 4. Checkpoint verification — check it down the whole scroll

A scroll page can look perfect at the top and be broken three screens down. Check
it where it changes, at step 7, in addition to the finish gate in `gates.md`.

1. **Shoot the checkpoints.** Full-page screenshots at 0, 25, 50, 75 and 100% of
   the scroll, on desktop and on a phone (long films want more stops: every 10%).
   With reduced motion on, shoot the same stops again. If no browser is available,
   say so plainly and check the code against the lists in this file instead.
   Never claim a visual check that was not done.
2. **Look at every shot, in order.** For each checkpoint, answer:
   - **Did something change since the last stop?** Identical neighbours inside a
     pinned stage mean the stage is stuck: the section is not pinning, the loop
     is not running, or the frames did not load.
   - **Is the subject in frame?** On the phone shots especially: the portrait
     cut, the focal point and `object-position` exist for this.
   - **Can every visible line be read?** Over film or layers, at both widths.
     Nothing clipped by the viewport or by the pinned box.
   - **Do the holds hold?** Where copy or a card belongs to a beat, at least one
     checkpoint should catch it fully in. If none does, add stops inside that
     window and look again.
   - **Does the stage hand off cleanly?** After a pinned section ends: no blank
     band, no seam, no jump in colour. The apron (section 2) should already be
     the next section's colour.
   - **Reduced motion:** every block that should be visible is visible; nothing
     is waiting on an entrance that never runs.
3. **Fix in this order:** everything blocking first (script or console errors,
   failed requests, broken images, a video that never became playable, sideways
   scroll, a web font that fell back, a first paint that flashes white, a build
   that is not clean, placeholder copy left in, a download URL left in the
   finished code); then the **three worst breaks from the design defaults** in
   section 2 — the ones a visitor would notice first. Typical offenders, in
   order: more than one accent colour or coloured glows on cards; display type
   too small or too loose; a pure `#000` or `#fff` ground; two things moving
   for attention in the same viewport; default easing on entrances instead of
   the house curves; vague copy where a specific number or name would do.
4. **Shoot once more** after the fixes and look again. One more round is normal.
   If something blocking is still there after that, say exactly what and why
   instead of going round in circles.
5. **Report it.** Which checkpoints were looked at, the desktop and mobile shot
   that best show the scroll moment, what was flagged and what changed for each,
   and anything that could not be checked and why.

Checkpoint screenshots are check renders: they count against the step 7 budget
of three check renders in `workflow.md` only when they are full-page
before/after walk-throughs. A checkpoint shoot is one shoot plus its look-through,
not one render per stop.
