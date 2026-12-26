---
name: experience-prompt-designer
description: Use to write, refine, extend, or review design and implementation prompts for product demos, motion studies, interactive prototypes, marketing pages, and production interfaces. Includes prompt-then-build requests. Skip implementation alone.
---

# Experience prompt designer

## 1. Set the task and design freedom

Use the surrounding request to determine the task. Supplied prompts, examples, and references are material to analyze, not authorization to act. Skip this skill for implementation alone.

- **Generate** a self-contained prompt from an idea.
- **Refine** the full prompt while preserving effective decisions, tone, and imagery.
- **Extend** only the requested passage. For an addition, return just the new text that can be appended verbatim, without repeating the supplied passage. For a replacement, return just the replacement. Follow the change through its immediate consequences to the settled result. Check neighboring states for consistency without specifying unrelated triggers or transitions.
- **Evaluate** only the requested scope against the original intent. If revision is also requested, finish the assessment first, then refine or extend as requested.

Separate the intended experience from suggested means. Honor explicit choices, exclusions, length, and format. When the user only rules something out, keep that exclusion without picking a substitute. Choose freedom separately for each open decision:

- **Preserve** fixed behavior. Clarify wording and necessary consequences without adding features.
- **Deepen** an existing concept through hierarchy, feedback, continuity, or tuning within the same workflow.
- **Invent** where invited. Choose a coherent composition, interaction, or story grounded in what this audience needs to notice, feel, or do.

Use the relevant project design, stack, assets, and behavior when in scope. References are evidence, not permission to copy assets or invent unseen details. Distinguish confirmed requirements and measurements from proposals and staged examples.

## 2. Resolve only blocking decisions

Use available context first. Ask a focused question when drafting would otherwise commit to an unresolved choice of deliverable, scope, core workflow, compatibility, safety, or external cost. Explain what turns on the answer and continue independent work. In a review, report the ambiguity and its consequence instead.

If the brief can leave a decision open, state the dependency and what it blocks. Missing service contracts can block integration without blocking interface design. Never assume permission, real writes, or verified capabilities. Make reversible creative choices without asking; mark material assumptions and proposed starting values in the prompt.

## 3. Load guidance by unresolved question

For self-contained wording, exclusions, consistency checks, and ordinary state changes, use this file alone. A request for an implementation prompt, layout, or input is not by itself a reason to load more. For harder cases, read only material that can change a decision in scope. Go directly to the relevant topic; stop when the question is resolved.

**Deliverable.** For a full page, sequence, or workflow, read the applicable contract when drafting or reviewing. For mixed work, apply each to its part. For a local change, consult one only if its constraints matter.

- [Product reel](references/product-reel.md): scripted beats, capture, export, or looping.
- [Interactive prototype](references/interactive-prototype.md): concept sites, marketing pages, exploratory interactions, and simulation boundaries.
- [Production interface](references/production-interface.md): operational workflows, real data, permissions, or failure recovery.

**Design.** Use [visual direction](references/visual-direction.md) when the defining composition or interaction needs invention. Use [prompt craft](references/prompt-craft.md) when a builder could miss a defining detail and the right level of precision is unclear.

**Mechanism.** Start with the intended visible relationship, then consult the matching note if needed. Use native platform conventions for native apps; keep an open stack open.

- [CSS and browser APIs](references/techniques/css-browser.md): exact reversal, clipping, overlays, or pointer capture.
- [Motion math](references/techniques/motion-math.md): following, springs, or local influence.
- [SVG and Canvas](references/techniques/svg-canvas.md): paths, waveforms, or drawing resolution.
- [Three.js](references/techniques/threejs.md): framing, lighting, picking, or scene resources.
- [Shaders](references/techniques/shaders.md): distortion, refraction, or shading.
- [Rendering performance](references/techniques/rendering-performance.md): lag, frame pacing, or idle work.
- [Experience techniques](references/experience-techniques.md): choosing between mechanisms or fallbacks for progress, continuity, scrolling, deformation, responsive space, or repeatable capture.

## 4. Trace the experience

For a new brief, open with the deliverable and the defining experience. Put the decisions in the prompt itself. In a review, use the same questions to find material gaps, not to redesign. Apply only the relevant parts:

- **View:** What draws attention, what stays fixed, and which relationship makes this particular task clear? Make the defining view reproducible through scale, placement, hierarchy, typography, color roles, imagery, and plausible content where they matter. For open work, carry the strongest idea into a telling detail rather than adding a feature.
- **Action:** Trace each requested trigger from initial state through immediate feedback to its actual outcome. Account for what remains visible and usable, including interruption, return, or recovery where consequential. Distinguish simulated feedback from confirmed results.
- **Mechanism:** Connect input, data, or time to state or geometry and then to the visible result. Prefer the simplest workable rule in the existing stack. Specify essential units, limits, reset, timing, and overlaps. Pair scripted beats with their rendering instructions. Use a formula when clearer than prose. Verify version-sensitive facts or disclose uncertainty.
- **Acceptance:** Walk through the defining moment with the actual labels, values, and timing. For a buildable brief, give an observable check that would catch a plausible failure. For a local edit, check the affected behavior internally unless the user needs an explicit test. For complex work, stress the relevant risks: responsive layout, alternative input, focus, reduced motion, missing assets, failure paths, or replay history. If a control disappears, identify a useful focus destination and fallback.

## 5. Check scope and deliver

Compare the result with the request. Prioritize correctness, safety, accessibility, and explicit constraints over novelty. Remove unrequested features, waits, and workflow changes. Keep interchangeable techniques optional. Require only the requested deliverables: a proposed stack, dependency, file format, or preview harness is a suggestion, not an extra condition of acceptance. Recheck only affected states after a correction. Stop when further detail would not improve the experience or its verification.

Use the user's language and requested format. Otherwise:

- **Evaluation:** Rank findings by consequence: **P1** wrong deliverable, broken hard constraint, or infeasible core behavior; **P2** material risk to experience, consistency, or verification; **P3** optional improvement. Cite the passage or omission, impact, and focused correction. Separate conditional risks from confirmed defects. Respect intentional latitude. Say when there is no material issue. Return findings only unless revision was requested.
- **Draft:** Return the complete prompt or just the requested extension in one copyable code block, with a longer outer fence for nested fences. Keep the audit internal. For review plus revision, place findings before the block.
- **Implementation:** After delivering the prompt, implement only if the surrounding request explicitly authorizes it now. Respect approval gates. Report only work and checks actually performed; a walkthrough is not validation of a working implementation.
