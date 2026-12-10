# Skills

Skills are folders of instructions, scripts, and resources that an AI agent loads dynamically to improve performance on specialized tasks. Skills teach the agent how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

Adapted and maintained by **Shredinger Labs**. Based on the open [Agent Skills](https://agentskills.io) standard.

# About This Repository

This repository contains reusable skills that teach AI agents to design visually appealing documents and media. The skills here cover brand styling, original canvas art, frontend design direction, artifact theming, document co-authoring, and self-contained web artifacts.

Each skill is self-contained in its own folder with a `SKILL.md` file containing the instructions and metadata that the agent uses. Browse through these skills to get inspiration for your own skills or to understand different patterns and approaches.

The skills are open source — most ship a `LICENSE.txt` (Apache 2.0) with complete terms. Bundled third-party assets (SIL Open Font License fonts in [`canvas-design`](./skills/canvas-design), shadcn/ui components in [`web-artifacts-builder`](./skills/web-artifacts-builder)) are listed in [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).

## Disclaimer

**These skills are provided for demonstration and educational purposes only.** The implementations and behaviors you receive from your agent may differ from what is shown in these skills. These skills are meant to illustrate patterns and possibilities. Always test skills thoroughly in your own environment before relying on them for critical tasks.

# Skill Sets

- [./skills](./skills): Six skills for design and document work:

| Skill | What it does |
| --- | --- |
| [`brand-guidelines`](./skills/brand-guidelines) | Restyles slide decks, documents, or HTML pages to the house brand — palette and Poppins/Lora typography |
| [`canvas-design`](./skills/canvas-design) | Creates original visual art as `.png` or `.pdf` from an invented aesthetic movement |
| [`doc-coauthoring`](./skills/doc-coauthoring) | Co-authors a document through context gathering, section-by-section drafting, and a fresh-reader test |
| [`frontend-design`](./skills/frontend-design) | Sets a distinctive visual direction — palette, typography, layout — for UI work |
| [`theme-factory`](./skills/theme-factory) | Applies one of ten preset color-and-font themes, or a generated custom one, to artifacts |
| [`web-artifacts-builder`](./skills/web-artifacts-builder) | Builds multi-component React + TypeScript + Tailwind artifacts bundled to one self-contained `bundle.html` |

# Using These Skills

Skills are provider-agnostic: any agent that supports the Agent Skills standard can use them. To use a skill, make the folder available to your agent (e.g., by copying it into your agent's skills directory) and then ask it to perform a matching task, for instance: "Use the theme-factory skill to apply the Ocean Depths theme to this deck".

`web-artifacts-builder` bundles helper scripts that scaffold and bundle a React project; they require Node.js 18+ and pnpm, and the skill documents the workflow.

# Creating a Basic Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions. A minimal skill looks like this:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that the agent will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

The frontmatter requires only two fields:
- `name` - A unique identifier for your skill (lowercase, hyphens for spaces)
- `description` - A complete description of what the skill does and when to use it

The markdown content below contains the instructions, examples, and guidelines that the agent will follow. For more details, see the [Agent Skills specification](https://agentskills.io).
