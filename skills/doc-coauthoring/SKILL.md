---
name: doc-coauthoring
description: Co-author a document through three checkpoints — context gathering, section-by-section drafting, and a fresh-reader test. Use when the user wants to write or revise a document, proposal, spec, decision doc, PRD, or RFC.
---

# Doc Co-Authoring

Guide the user through three stages of writing one document: **Context Gathering**, **Refinement & Structure**, and **Reader Testing**. Each stage ends at a **checkpoint**: you stop, report where things stand, and the user decides to continue, add more, or skip ahead.

Offer the workflow once, naming the three stages and the reason for the last one: the document has to work when someone else — or their AI assistant — reads it cold. If the user prefers freeform, work freeform.

## Across all stages

**Context transfer.** Ask when something mentioned is unknown, and close gaps as they appear instead of accumulating them. The user may answer in shorthand, link a document, or point at a channel or thread; accept whichever is cheapest for them.

**Iteration.** Each stage is a conversation. The user may skip a stage, go freeform, or ask to move faster; follow their lead. If they sound frustrated, acknowledge the wait and offer a shorter path.

**Tone.** Direct and procedural. Explain rationale only where it changes what the user does.

## Stage 1: Context Gathering

**Goal:** close the gap between what the user knows and what you know, so later questions can be specific.

Ask five things in one message:

1. What type of document is this? (technical spec, decision doc, proposal)
2. Who is the primary audience?
3. What should a reader do or believe after reading it?
4. Is there a template or format to follow?
5. Any other constraints?

**Read what they point at.** Fetch a template, link, or file with the matching integration. If they are editing an existing shared document, read its current state and check for images without alt-text: an AI assistant reading the document cannot see them. Offer to generate alt-text for any that are missing, asking the user to paste each image into chat.

**Ask for a dump.** Invite everything they have — background, related threads, rejected alternatives, team dynamics and past incidents, deadlines, architecture, stakeholder concerns — and tell them not to organise it. Mention that connectors (Slack, Teams, Google Drive, SharePoint, other MCP servers) can pull context directly; where none are available, say so and suggest enabling them or pasting the content.

**Ask clarifying questions.** Once the dump lands, generate 5–10 numbered questions from the gaps. If unknown entities or projects come up, ask whether connected tools should be searched and wait for a yes before searching.

**Checkpoint.** Stage 1 is done when your gap list is empty: every question has an answer, the remaining questions are about trade-offs and edge cases rather than basics, and the user has nothing more to add. Ask, then move to Stage 2.

## Stage 2: Refinement & Structure

**Goal:** build the document section by section — brainstorm, curate, draft, refine.

**Agree the structure.** If the user knows their sections, ask which to start with and suggest the one with the most unknowns: the core proposal for a decision doc, the technical approach for a spec, summaries last. If not, propose 3–5 sections that fit the doc type and template, and ask them to adjust.

**Lay the scaffold.** Create the document with every section header and a placeholder such as `[To be written]`. With artifacts available, use `create_file` and give the user the link. Without, create a markdown file in the working directory named for the doc type (`decision-doc.md`, `technical-spec.md`) and confirm the filename.

**Run each section through the loop.** Announce the section, then:

1. **Questions.** 5–10 specific to this section's purpose.
2. **Options.** Brainstorm 5–20 candidate points, including context from the dump that was forgotten and angles nobody raised. Number them and offer more if the user wants; options stay in conversation, not in the document.
3. **Curation.** Ask what to keep, remove, or combine, with a one-line reason each. Examples: "Keep 1,4,7,9", "Remove 6 (audience already knows this)", "Combine 11 and 12". If the reply is freeform ("looks good but…"), infer the same decisions and apply them.
4. **Gap check.** Ask what is missing for this section.
5. **Draft.** Use `str_replace` to replace the placeholder, then link the artifact or name the file. Ask the user to read it and name changes rather than edit it directly, since specific notes set the style for later sections. Example: "Make the third paragraph more concise."
6. **Refine.** Apply edits with `str_replace`, never reprinting the whole document, then link the artifact or confirm the edit. Iterate until the user is satisfied. If they edit the document themselves and ask you to read it, treat their changes as style guidance for later sections.

After three iterations with no substantial change, ask what can be removed without losing meaning.

**Close the document.** At around 80% of sections, re-read the whole document for flow, redundancy, contradictions, filler, and sentences that carry no weight, and report what you find. When every section is drafted, run one final coherence pass and ask whether to refine further or move to Reader Testing.

**Checkpoint.** Stage 2 is done when no placeholder text remains, every section has the user's approval, and the coherence pass has no open findings.

## Stage 3: Reader Testing

**Goal:** find what confuses a reader who has none of this conversation's context.

**Predict the questions.** Generate 5–10 questions a reader would realistically ask on arriving at the document — what they would type into an AI assistant.

**Run a fresh reader.** With sub-agents available, dispatch one per question with only the document and the question, then summarise what it got right and wrong. Without them, give the user the steps: open a fresh chat, paste the document or share the link, ask each question, and report the answers.

**Run the additional checks.** Ask the reader what is ambiguous, what context the document assumes, and whether it contradicts itself. Summarise the issues.

**Fix and re-test.** Send each gap back through the Stage 2 loop for the affected section, then re-run the question that exposed it.

**Checkpoint.** Stage 3 is done when every predicted question is answered correctly by a fresh reader and the additional checks surface no unresolved gap. The gap list is the bound: it is empty when no question still fails.

## Final Review

Hand the document back. A passed reader test means it works for a cold reader, not that it is finished:

1. Read it once yourself — you own its quality.
2. Check facts, links, and technical details.
3. Confirm it achieves the impact from Stage 1's question 3.

If the user wants another pass, run it. When they call it done, pass on what they cannot infer: link this conversation in an appendix if readers may want the history, use appendices for depth that would bloat the main document, and update the document as real readers respond.
