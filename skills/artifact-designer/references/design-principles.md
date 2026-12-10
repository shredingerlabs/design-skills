# Anti-slop and content discipline

AI slop is a specific look: a narrow set of pre-trained defaults. It is not cured by cleverness, it is cured by a stated system and commitment.

## Tells

Each is "instead, do X" — the tell itself is never the answer.

- **Gradient backgrounds as decoration**, above all purple-to-blue, sunset, and conic rainbows → a solid brand color, a single-hue gradient (<10° variance), texture, or a full-bleed photograph.
- **Emoji in headlines or as bullets** → real iconography or a labeled placeholder, unless the brand's own channels use emoji.
- **Rounded cards with a left-border accent stripe** (usually with a muted icon and gradient) → a different container: full-bleed panel, numbered sequence, framed cell, ticket shape, overlapping pair.
- **SVG-drawn imagery standing in for real assets** — a hero illustration, screenshot, portrait, product → labeled placeholder plus a request for real material.
- **CSS silhouettes as product shots** — the exact signature of generic tech animation, every brand ends up looking alike → real render via the [Core Asset Protocol](brand-context.md), or an honest placeholder.
- **Gradient orbs "representing AI"** → a diagram, a waveform, a product surface, a typeset word.
- **Default font stacks** (Inter, Roboto, Arial, system-ui, Fraunces) → the brand font, or a pairing with deliberate voice (JetBrains Mono + Söhne, Tiempos + Inter Display, PP Neue Montreal + Commit Mono); commit.
- **Decoration-by-dataviz** — fake stats, invented numbers, charts that mean nothing → every number on screen means something.
- **Hero → three-column feature grid → testimonials → CTA** as the default page → single-column narrative, comparison table, full-bleed demo, stacked case studies; pick the grid only because it fits.
- **Icon-per-bullet lists** → plain or numbered lists; iconography only where the icon carries signal (file types, states).

## Content discipline

- **No filler.** No dummy sections ("Our values", "Why choose us"), no invented testimonials, no feature grid to fill the middle.
- **Composition solves emptiness.** Sparse? Scale up, go full-bleed, use intentional negative space, enlarge the hero. Never pad with invented content.
- **One thousand no's per yes.** Ask: is this needed, or did the layout look sparse? If the latter, delete it and rebalance what's there.
- **Ask before expanding.** Extra section, page, or copy block → ask first. Expand on demand, not by default.
- **The user's voice.** Their copy verbatim; placeholder copy in the register they used in the brief — no slick marketing-speak on a technical product.

## Working inside an existing design

Spend a minute observing before writing code: copy tone, palette, density, shadow depth, hover and click states, motion. Say it out loud — "Observed: 4/8 spacing grid, near-black on off-white, one shadow depth, no icons inside buttons" — then build to that observation. Match the conventions that exist; extend the system explicitly when you need something it lacks.

## System thinking

When the deliverable is a family of artifacts (deck, multi-screen prototype, page plus email), the system is the product:

- 1–2 background colors for everything, used with meaning: accent for section starts, neutral for body.
- One type scale (e.g. 72 / 48 / 32 / 20 / 16 / 13), those exact sizes only.
- One spacing grid (4 / 8 / 12 / 16 / 24 / 32 / 48 / 64), those exact values only.
- One motion language: same easing, same duration range.
- Derived colors come from `oklch()` on the system colors, not from a new hue.

A coherent system is what lets you take a risk on one screen: the through-line carries it.

## Gut check

Look at the artifact as a stranger:

1. Does it read as one specific designer's work, or could any AI have made it?
2. Is there a point of view, or did every decision hedge?
3. Is there one thing a viewer would remember?

Any "generic" answer → rebalance toward specificity: bolder color, heavier weight, bigger hero, drop the decorative second section. A distinctive imperfect artifact beats a safe forgettable one.
