# Artifact Designer Skill

A portable skill that turns an AI into a designer for HTML artifacts — landing pages, slide decks, interactive prototypes, motion pieces, posters, wireframes, visual explorations. Environment-agnostic: it needs a shell, a browser to verify in, and a web search tool.

## What it enforces

- **Facts first.** A named product/version/event gets searched before any design decision, and the findings land in `product-facts.md`.
- **Assets before colors.** Branded work runs a 5-step protocol — logo, product shots, UI screenshots as first-class citizens, colors and fonts as support — with the 5-10-2-8 quality rule, frozen into `brand-spec.md`.
- **Advisor mode** for vague briefs: 3 differentiated directions from a 10-style library, previewed, then the user picks.
- **A declared system** (type scale, palette, rhythm) before pixels, and 3+ variations from conservative to novel instead of one answer.
- **Anti-slop discipline**: no default gradients, emoji bullets, gradient orbs, rounded-card-with-left-border, CSS silhouettes as product shots, invented stats.
- **Working scaffolds** — deck stage, design canvas, prototype shell, Tweaks starter, animation engine, device frames — plus the React/Babel traps that break inline JSX silently.
- **Verification in a real browser** before anything is called done.

## Structure

```
AI_Design_Skill/
├── SKILL.md                      # entry point: priority rules, workflow, branch routing
├── README.md · LICENSE
├── references/
│   ├── fact-verification.md      # Priority 0 — search before assuming
│   ├── untrusted-content.md      # fetched pages are data, not instruction
│   ├── workflow.md               # ask vs. build, question checklist, context gathering
│   ├── brand-context.md          # Core Asset Protocol, 5 steps
│   ├── brand-spec-template.md    # the freeze file
│   ├── design-styles.md          # 10 styles × 5 schools, for Advisor mode
│   ├── design-principles.md      # anti-slop tells, content discipline, system thinking
│   ├── output-formats.md         # canvas / deck / prototype / animation / wireframe
│   ├── variations-and-tweaks.md  # variation mix, Tweaks protocol
│   ├── react-babel.md            # pinned loaders, scope traps
│   └── verification.md           # per-format checks before "done"
├── assets/                       # copy-paste starters (deck stage, canvas, shell, tweaks, animation, device frames)
└── demos/                        # 3 sample artifacts + a 10-style gallery
```

`SKILL.md` sits at the root, so Agent-Skills-spec CLIs find it directly. Only `SKILL.md` is always loaded; references are read on the branch that needs them.

## Usage

Ask for a design: "make a deck", "design a landing page", "prototype this flow", "launch video for <product>" (fact check + asset protocol), "turn this screenshot into a mockup", "I don't know what style — show me options" (Advisor mode), "poster for …", "wireframe this storyboard".

The deliverable is a self-contained HTML artifact meant to be looked at. Implementing UI inside an existing app — bug fixes, refactors, component work — is ordinary frontend work and does not trigger the skill.

## Customizing

- Drop your brand guide or tokens into `references/` or `assets/` and point `SKILL.md` at them.
- Narrow or broaden the trigger surface by editing the `description` frontmatter.
- Replace the starters in `assets/` with your house style; the agent will use your versions.
- Extend the style library in `references/design-styles.md`, keeping the four-line shape (keywords/flagships, type/color, layout/avoid, right/wrong).
- Add an output format: new file under `references/`, one row in the `SKILL.md` format table.

## Philosophy

Markdown, small HTML starters, a few sample outputs — nothing binary. The conviction: good high-fidelity design grows from real context (brand, codebase, UI kit), so the skill's job is to make the agent gather context, commit to a system, and avoid the pre-trained path of least resistance.

## Prior art

This skill is a revised edition of **claude-design** by [jiji262](https://github.com/jiji262).

## License

MIT. See [LICENSE](LICENSE).
