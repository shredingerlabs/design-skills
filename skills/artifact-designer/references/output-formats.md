# Output formats — pick, then build

```
First match wins:
visual only (color, type, static layout)   → design canvas
narrative sequence (story, pitch, class)   → slide deck
interaction / flow / many options          → interactive prototype
motion / timing / video                    → timeline animation
rough ideas, decisions still open          → wireframes
```

Skeletons are ready to copy from [assets/](../assets/); this file holds what each one must do and where it goes wrong.

## Design canvas

**When:** static variants compared at a glance — heroes, color treatments, type pairings, buttons, density.

Must-haves: one HTML file, equal-size cells, a neutral canvas background (cream, light grey) so variant colors read true, 2–3 columns.
Gotchas: label each cell with *what it explores* ("editorial tone"), not just "Variant A"; 4+ per row becomes unreadable.
Start from [assets/design-canvas.html](../assets/design-canvas.html).

## Slide deck

**When:** pitch, talk, report, walk-through, class — each slide has one job and a "next" between them.

Must-haves: fixed 1920×1080 canvas scaled to the viewport and letterboxed; arrow keys, tap zones, and visible prev/next; controls outside the scaled element so they stay usable on small screens; 1-indexed `{current}/{total}` counter; slide index in `localStorage`; one `<section class="slide" data-screen-label="01 Title">` per slide, labels 1-indexed to match the counter; print-to-PDF with one page per slide.

Floors: body ≥ 24px (32–48 for emphasis), headers ≥ 64px. Over ~40 words of body copy → split the slide or move it to speaker notes.

Speaker notes only when asked: a `<script type="application/json" id="speaker-notes">` array, one conversational script string per slide. They buy you less text on the slide.
Start from [assets/deck-stage.html](../assets/deck-stage.html) — never hand-roll scaling.

## Interactive prototype

**When:** the user must feel the interaction — onboarding, multi-step forms, navigation, micro-interactions. React with inline JSX, plus a device frame for mobile or desktop app mockups.

Must-haves: real state (a sign-up flow actually advances), mocked backend inline (`const users = {...}`), platform-correct frame from [assets/device-frames.md](../assets/device-frames.md), hover/focus/active states defined.
Gotchas: dive straight into the product — no title-screen wrapper; center it or fill the viewport with margins; never `scrollIntoView` (it scrolls the host app); loaders and scope rules from [react-babel.md](react-babel.md).
Start from [assets/prototype-shell.html](../assets/prototype-shell.html).

## Timeline animation

**When:** a concept in motion, an interaction demo, a short film-style artifact.

Must-haves: Stage with duration + scrubber + play/pause, Sprites with `start`/`end` in seconds, one motion language (same easings, same duration range), scrubber position in `localStorage`, loop or hold the final frame at the end.
Gotchas: no title card under 30 seconds — just start; reach for Popmotion or GSAP only when Stage + Sprite cannot express the motion.
Start from [assets/animations.jsx](../assets/animations.jsx).

## Wireframes / storyboard

**When:** breadth before polish, ideas still cheap, decisions open.

Must-haves: low-fidelity frames in a grid, black and white plus at most one accent, a number, a title, and a one-line caption per frame ("user lands, sees value, clicks sign up"), 6–12 frames per storyboard.
Gotchas: adding color, shadows, and real type makes it a mid-fi mockup — a different artifact. More than 12 frames means split into flows.

## Fixed-size content — scaling

Anything with a fixed canvas (deck, animation, poster) scales; never assume a 1:1 viewport.

Inner element at fixed size → outer stage filling the viewport, letterboxed on black → JS computes `scale = min(vw/1920, vh/1080)` and applies `transform: scale()` → controls live outside the scaled element. Use the starters; they already cover scaling, keyboard navigation, localStorage, print-to-PDF.

## Linking pages

Multiple HTML files (one per screen or section): plain `<a href="screens/02-onboarding.html">` with relative URLs, same directory tree, so links survive a folder move.
