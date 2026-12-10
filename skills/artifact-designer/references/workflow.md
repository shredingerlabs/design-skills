# Workflow — questions and context

Two things decide quality before the first pixel: did you understand the ask, and did you gather real visual context.

## Ask or build

| Situation                                              | Do                                                    |
| ------------------------------------------------------ | ----------------------------------------------------- |
| "Deck for the attached PRD"                            | Ask — audience, tone, length, format all undefined     |
| "Deck for Eng All-Hands, 10 min"                        | Build                                                 |
| "Screenshot → interactive prototype"                    | Ask only if the intended behavior is unclear          |
| "6 slides on the history of butter"                    | Ask — vague                                           |
| "Onboarding for my food delivery app"                  | Ask a lot                                             |
| "Recreate the composer from this codebase"             | Build — the source is the brief                       |
| Follow-up: "CTA to navy", "fix spacing on slide 3"     | Build — localized                                     |

Ask when the design space has free variables (audience, tone, fidelity, variations, platform, brand). Build when constraints are pinned.

## Ask once — cover all six

4–10 questions in one round beats two questions across three rounds.

1. **Starting point** — codebase, design system / UI kit, screenshots, Figma, brand doc? If none: pick a reference brand, or commit to a stated direction.
2. **Output** — format, fidelity (wireframe / mid-fi / hi-fi), platform and viewport, destination (presented, handed to a dev, shipped, printed).
3. **Variations** — how many, on which axis (flow, style, copy, motion, color, type), divergent or conservative, which screens need options.
4. **Tone** — audience, register (serious / playful / technical / editorial / quiet / loud), who writes the copy.
5. **Tweaks** — what should be adjustable in-design; floating panel or separate slides.
6. **Problem-specific** — always add 3–5. Pricing page: tiers, billing toggle, comparison matrix? Onboarding: step count, skip, permissions, empty state? Landing page: hero format, social proof, CTA target, fold line?

Writing only 2–3 questions means you're missing #6. Push to 8–10.

## Gather context (when a codebase or system exists)

1. **List** the 5–15 files that define the language: tokens, global styles, primary components, one real page. Not everything.
2. **Tokens first** — colors, spacing, type scale, radii, shadows: the atoms everything else builds on.
3. **Copy assets in** — surgical copies next to the artifact, not references across project boundaries.
4. **Read representative components** — buttons, inputs, cards, empty states. Match the conventions.
5. **Narrate the language** in one short block (type scale / palette / rhythm / signature interaction) before building.

File names are a menu, not the meal. Read the source instead of designing from memory.

## Show early

First HTML within the first few tool calls, placeholders and all, with an assumptions block on top:

```html
<section class="assumptions">
  <h1>Design notes — draft v1</h1>
  <p>Assumptions: {audience}, {tone}, {platform}. System: {type scale}, {palette}, {layout}.
     Variations: A conservative, B bolder type treatment, C remix: {metaphor}.</p>
  <p>Waiting on: {logo}, {hero copy}.</p>
</section>
```

Confirm direction, then fill in. Polish comes from iteration, not one heroic render.
