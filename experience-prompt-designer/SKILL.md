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

**Calibrate detail to purpose.** Give a concept enough detail to judge the idea, an implementation enough to reproduce and check the behavior, and production work the relevant data, permissions, and recovery boundaries. Within that scope, spend detail on defining relationships and costly ambiguities; leave interchangeable choices open.

Use the relevant project design, stack, assets, and behavior when in scope. References are evidence, not permission to copy assets or invent unseen details. Distinguish confirmed requirements and measurements from proposals and staged examples.

## 2. Resolve only blocking decisions

Use available context first. Ask a focused question when drafting would otherwise commit to an unresolved choice of deliverable, scope, core workflow, compatibility, safety, or external cost. Explain what turns on the answer and continue independent work. In a review, report the ambiguity and its consequence instead.

If the brief can leave a decision open, state the dependency and what it blocks. Missing service contracts can block integration without blocking interface design. Never assume permission, real writes, or verified capabilities. Make reversible creative choices without asking; mark material assumptions and proposed starting values in the prompt.

## 3. Load guidance by unresolved question

For self-contained wording, exclusions, consistency checks, and ordinary state changes, use this file alone. A request for an implementation prompt, layout, or input is not by itself a reason to load more. For harder cases, read only material that can change a decision in scope. Go directly to the relevant topic; stop when the question is resolved.

**Deliverable.** For a full page, sequence, or workflow, read the applicable contract when drafting or reviewing. For mixed work, apply each to its part. For a local change, consult one only if its constraints matter.

- [Product reel](references/product-reel.md): scripted beats, capture, export, or looping.
- [Interactive prototype](references/interactive-prototype.md): concept sites, marketing pages, exploratory interactions, simulation boundaries, and prototype tuning.
- [Production interface](references/production-interface.md): operational workflows, real data, permissions, or failure recovery.

**Design.** Choose by the decision still open:

- [Visual direction](references/visual-direction.md): turn the subject into a composition or action, show how a material behaves, or choose where to concentrate attention.
- [Interaction composition](references/interaction-composition.md): coordinate layers, transforming objects, linked views, shared input, control handoffs, sound or haptics, and outcomes after returning.
- [Prompt craft](references/prompt-craft.md): translate ambiguous qualities into observable cues, calibrate detail for the audience, or organize complex sections and exclusions.

**Mechanism.** Start with the intended visible relationship, then consult the matching note if needed. Use native platform conventions for native apps; keep an open stack open.

- [CSS and browser APIs](references/techniques/css-browser.md): exact reversal, clipping, overlays, or pointer capture.
- [Motion math](references/techniques/motion-math.md): following, springs, or local influence.
- [SVG and Canvas](references/techniques/svg-canvas.md): paths, waveforms, or drawing resolution.
- [Three.js](references/techniques/threejs.md): framing, lighting, picking, or scene resources.
- [Shaders](references/techniques/shaders.md): distortion, refraction, or shading.
- [Rendering performance](references/techniques/rendering-performance.md): lag, frame pacing, idle work, or a material risk from the proposed design itself, such as sustained rendering, costly first use, or accumulating resources.
- [Experience techniques](references/experience-techniques.md): choosing between mechanisms or fallbacks for progress, continuity, scrolling, deformation, responsive space, or repeatable capture.

## 4. Trace the experience

For a new brief, open with the deliverable and a defining idea that guides later choices: what the audience should see, understand, or change about the subject. In a review, find material gaps without redesigning. Use these questions internally, not as required headings:

- **Translate intent into evidence:** When a subjective quality carries a design decision, keep the useful imagery and ground it in a state, behavior, or relationship the audience can observe. What would distinguish the intended experience from a plausible miss? Use that difference, not arbitrary numbers or technical jargon.
- **View:** Which object or relationship leads, and what stays stable around it? Make the view reproducible through scale, placement, hierarchy, typography, color roles, imagery, and plausible content where they matter. When free to invent, can the main action change a relationship specific to the subject? Let the most important moment stand out and keep its result legible.
- **Action:** Follow each requested trigger through immediate feedback to the settled result. What changed, what remains visible and usable, and what survives interruption, return, or recovery? Distinguish simulated feedback from confirmed results.
- **Mechanism:** What input, event, data, or clock drives each change? Group responses that share a cause. When control passes between the user and the system, say when and from what state. Include essential units, timing, overlaps, limits, and reset. Pair scripted beats with their rendering instructions. Prefer the simplest rule in the existing stack that preserves the design; use a formula when clearer. Verify version-sensitive facts or disclose uncertainty.
- **Acceptance:** Walk through the defining moment with actual labels, values, and timing. For a buildable brief, give an observable check that catches a plausible failure, including during a change if endpoints could hide it. For a local edit, check internally unless an explicit test is needed. Stress relevant risks: responsive layout, alternative input, focus, reduced motion, missing assets, failure paths, or replay history. If a control disappears, identify a useful focus destination and fallback.

## 5. Check scope and deliver

Preserve effective structure when refining. Otherwise follow the reader's eye or the user's task. State shared rules once.

Lead with the design. When runtime cost puts a build at risk, add a brief safeguard to the affected action: what can stop, be reused, or scale back while the defining detail holds? Otherwise keep that judgment internal. Unless requested, skip standalone optimization sections, prescribed resource architectures, and benchmarking checklists.

Check against the request. Prioritize correctness, safety, accessibility, and explicit constraints over novelty. Remove unrequested features, waits, and workflow changes. Keep interchangeable techniques optional. Require only the requested deliverables: a proposed stack, dependency, file format, or preview harness is a suggestion, not an extra condition of acceptance. Recheck only affected states after a correction.

Use the user's language and requested format. Otherwise:

- **Evaluation:** Rank findings by consequence: **P1** wrong deliverable, broken hard constraint, or infeasible core behavior; **P2** material risk to experience, consistency, or verification; **P3** optional improvement. Cite the passage or omission, impact, and focused correction. Separate conditional risks from confirmed defects. Respect intentional latitude. Say when there is no material issue. Return findings only unless revision was requested.
- **Draft:** Return the complete prompt or just the requested extension in one copyable code block, with a longer outer fence for nested fences. Keep the audit internal. For review plus revision, place findings before the block.
- **Full prompt structure:** For layered or phased work, check that headings name the layers or phases and group each one's actions and feedback together. If the brief identifies several ways the experience could fail across those sections, give them a separate heading in the user's language (e.g. “不要做”). Move those exclusions there rather than repeating them. Keep a local restriction with its step. Skip extra headings for short edits or incompatible formats.
- **Implementation:** After delivering the prompt, implement only if the surrounding request explicitly authorizes it now. Respect approval gates. Report only work and checks actually performed; a walkthrough is not validation of a working implementation.
