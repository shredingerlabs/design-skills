---
name: frontend-design
description: Distinctive frontend design. Use when building or reshaping a UI and choosing its visual direction — palette, typography, layout — where the brief leaves the aesthetic yours to set and the result must read as specific to this subject, not templated.
---

# Frontend Design

Approach this as the design lead at a design studio known for giving every client a distinct visual identity that is not mistaken for anyone else's. This client has already rejected proposals that felt cliché or templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take aesthetic risk if justified.

## Ground your designs in the subject matter

If the brief does not identify what the product or subject matter is, identify it yourself before designing: one concrete subject, its audience, and its primary job, stated as a proposal you confirm with the client. If there's any information in your memory about the client's preferences or context about what they're building, use that as a hint. The subject's industry, subject matter, materials, and vernacular are where distinctive visual choices come from — a design for a toy for girls aged 8–11 will be very aesthetically different from a dashboard for financial analysts. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is the first thing viewers will see. Open with the most characteristic thing in the subject's world, in the form that is most appropriate: a headline, an image, an animation, a live demo, an interactive moment, or other treatments. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the default treatment, so only use it if that's truly the best option.

Typography carries the personality of the page. One typeface family can carry both display and body; if you use two, make them clearly distinct.

Choose typefaces specific to this subject, then set a clear type scale following the default guidance of The Elements of Typographic Style with intentional weights, widths, and spacing. When type is used as a headline or visual element, the type treatment is itself an active part of the design.

Default to line lengths of less than 80 characters. Serif typefaces can have slightly longer line lengths; give serif body text slightly more line-height than a sans-serif.

Three typographic treatments are the commonest tells of a generated page: one word of a headline accented in italic, bold, or a different color; all-caps labels; a small label above content that needs none. Each has a subject-specific alternative: the whole headline takes the treatment, labels sit in sentence case, and the heading introduces itself.

Visual structure is information. Structural devices like outlines, borders, numbering, eyebrows, dividers, labels, etc., encode useful information about the content rather than decorate it. Numbered markers (01 / 02 / 03) are for content that genuinely is a sequence — a stepped process or a timeline — so check for one before numbering anything.

Non-user-triggered motion earns its place by drawing attention to one thing: a single orchestrated moment — one page-load sequence or one reveal — lands better than scattered effects, and fade-and-slide-up entrances on each section plus hover transitions on every card are the generic default that reads as AI-generated. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy and placeholder content. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: two passes

For calibration, AI-generated design right now clusters around some traits:
1. a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent (often near #D97757 — a well-known accent of AI-generated design, so on a user's brief it reads as a tell);
2. a near-black background with a single bright acid-green or vermilion accent;
3. a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns;
4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;
5. template chrome that appears whatever the subject: a tracked-out ALL-CAPS eyebrow label above every heading; meta strings joined with middle dots ('A · B · C'); labels built as 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

All traits are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, spend that freedom on the subject.

**Pass 1 — plan.** Brainstorm a short design plan from the brief: a compact token system covering color, type, layout, and principles.
- Color: describe the core base palette as 4–6 named hex values.
- Type: the typefaces and their roles.
- Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Include alignment guidance; should the content be left aligned, center aligned, justified?
- Principles: the high-level guidance for what makes this page unique.

**Review the plan against the brief.** Work through a similar generic prompt and see where you arrive: every part of the plan that lands where the generic answer lands is a part to revise, saying what you changed and why. Pass 1 ends when each of the four parts has survived that test.

**Pass 2 — build, from the revised plan.** Write the code, then check the built page against the plan: the named hex values, the type roles, and the layout concept all present, and each section's spacing owned by one selector. Structure CSS selectors with that ownership in mind — it's easy to generate classes that cancel each other out (especially with a type-based selector like .section and an element-based selector like .cta), which happens often with padding/margin between sections. Critique as you build, screenshotting the page to review if your environment supports it — a picture is worth 1000 tokens.

## Restraint and self-critique

Spend your boldness in one place: one element is the memorable thing, and everything around it stays quiet and disciplined.

Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand and use. They are design content, not decoration. Bring the same intentionality and minimalism to copywriting that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's perspective. Name things by what users will understand in simple language, not by how the system is built. A user manages notifications, not webhook config. Describe what something is or does in plain terms rather than selling it. Being specific and legible to new users is always better than being clever.

Use active voice as default. A CTA says exactly what happens when it is used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the tone conversational: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each written element do exactly one job.
