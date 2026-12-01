---
name: experience-prompt-designer
description: Generate, refine, or evaluate prompts for product reels, interactive prototypes, marketing pages, and production interfaces. Use when the user wants an executable design-and-implementation prompt, not merely a request to implement an interface.
---

# Experience prompt designer

Turn a user's idea or draft into an executable creative brief. Preserve the user's intent while making the experience, behavior, constraints, and completion criteria clear. Deliver a prompt, not an implementation, unless the user also requests implementation.

## 1. Identify the task

- Choose **generate** for a new idea, **refine** for a draft, **evaluate** for a critique without rewriting, or **extend** for a requested part. Follow the user's requested scope and format.
- Establish the audience, objective, deliverable, scope, existing constraints, and what success means. Distinguish a scripted demonstration from a working interactive product. Determine the intended expressive intensity from the medium and user: an understated experience can still have a distinctive composition, material, interaction, or content rhythm.
- When an existing project or reference is in scope, inspect the relevant design, stack, assets, and behavior before prescribing changes. Treat references as evidence, not permission to copy proprietary assets or invent unseen details.
- After identifying the task, read the applicable references before generating, refining, extending, or evaluating a prompt. Select references for each material part of the deliverable:
  - [Product reel](references/product-reel.md): scripted demos, motion studies, capture, and looping.
  - [Interactive prototype](references/interactive-prototype.md): concept sites, marketing pages, and exploratory interactions.
  - [Production interface](references/production-interface.md): interfaces that process or persist real user data, or must meet production workflow requirements.
- Read every applicable reference when a request combines these parts. If the deliverable type is materially unclear, clarify it or state the assumption before selecting references.
- For open-ended visual direction when generating or refining, also read [visual direction](references/visual-direction.md) before choosing the composition. Use it to explore and select a whole-experience concept; keep evaluation and narrowly scoped extensions within the user's requested scope.
- For implementation-ready prompts or reviews of their specificity, read [prompt craft](references/prompt-craft.md). Use the example to calibrate detail, not as a style or feature preset.
- When motion, rendering, responsive behavior, recording, or compatibility materially affects the experience, read [experience techniques](references/experience-techniques.md) after shaping the visual goal and before recommending an implementation.

## 2. Resolve material uncertainty

Separate user requirements from proposed features, known facts, and assumptions. Preserve explicitly requested scope; for features the user has not specified, choose the smallest set that can demonstrate the core experience and identify additions as proposals. If an unknown or proposed feature could materially change product direction, core workflow, scope, compatibility, security, or external cost, ask concise questions before deciding; prioritize the most consequential ones. Continue independent work when possible. Make low-impact, reversible choices where needed and label material assumptions. Never invent verified capabilities, assets, metrics, or research.

## 3. Shape the experience

For an implementation-ready prompt, cover four dimensions at the depth the deliverable needs. Use them to plan the content, not as mandatory output headings.

- **Visual design:** Specify the focal point, visual hierarchy, typography, palette, imagery, and material treatment that define the experience. Use measured values, project tokens, or explicit design proposals where the distinction affects the result.
- **Interface structure:** Define the composition, proportions, alignments, and responsive changes. Place actual labels, values, and controls in the key components, and show how those components are organized in their defining states.
- **Interaction design:** For each primary action, specify the starting state, trigger, immediate feedback, what changes or stays usable during the transition, and the settled result. Cover return, interruption, and recovery where they affect the workflow.
- **Motion and implementation:** When motion defines the experience, specify what moves, direction, order, duration and easing or input progression. State the rendering, state, data, and platform constraints that affect the build, along with applicable fallbacks. Use immediate feedback where motion would not help.

1. Set the creative direction before selecting components or visual polish. Ground it in the audience, subject, task, content, and intended feeling. For open-ended visual work, follow the exploration and selection in [visual direction](references/visual-direction.md); commit to a coherent overall composition and explain its product-specific logic. Deepen a user-supplied concept rather than replacing it. Present alternatives only when requested or when a consequential choice requires the user. Honor existing product conventions and authorized scope; explore freely only along axes the brief leaves open.
2. Organize the work around its natural sequence: page narrative, user task, interaction states, or film storyboard. For each defining interaction, specify the initial state, trigger, immediate feedback, what changes or remains available during the transition, the settled result, and any relevant interruption or return path. Identify relationships essential to understanding the experience, such as input to result or action to affected object; specify how layout, content, interaction, or state makes them clear.
3. Turn the chosen direction into an executable visual target: composition, focal point and scale, hierarchy, typography, color roles, surfaces, imagery, and real or clearly identified example content. Explain how these decisions work together across the main view and relevant states. Visual distinctiveness can come from data relationships, typography, and workflow structure as well as imagery or motion. For expressive work, develop a key frame with spatial layers and negative space that communicates the direction as a still as well as in motion. Define material or graphic rules when they support the concept.
4. Give motion a purpose: reveal causality, communicate state, guide attention, or support the narrative. For a central interaction in expressive work, develop how its object changes form, position, or relationship before, during, and after the action. Describe trigger, sequence, character of movement, and what remains still. Preserve context or object identity through consequential transitions, reversals, and interruptions; give important content time to be read. Match motion to the medium and task.
5. Use plausible, internally consistent example content; identify it as example content. When content drives the experience, provide a concrete, replaceable content plan with enough themes, differences, and representative details to shape the layout and narrative. Distinguish a simulated result from actual processing or backend behavior.
6. Set the intended experience before evaluating implementation and compatibility; preserve its defining visual idea while choosing an achievable baseline and enhancement. When a high-expression effect, synchronization, recording, compatibility, or performance depends materially on implementation, use [experience techniques](references/experience-techniques.md) to propose a concrete candidate, why it fits, its trade-offs, and a fallback. Distinguish outcomes, suggestions, and user-imposed constraints. Establish target environments; verify material time-sensitive support and API facts against current primary sources and installed project evidence, or disclose uncertainty. Obtain user agreement before relying on experimental or unstable features. Honor existing dependencies and user constraints.

## 4. Choose detail and verify the brief

Follow the requested depth. Otherwise, default to a detail-rich prompt for implementation: make the defining view and its key changes concrete, then scale the remaining detail to the task. Use a lighter treatment for exploration. When an open visual choice materially affects the result, propose a concrete, reversible design value or relative rule rather than leaving the choice implicit. Distinguish proposed values from measured references and confirmed requirements. Consolidate repeated requirements without losing constraints.

Include relevant responsive behavior, accessibility, failure states, and acceptance criteria appropriate to the deliverable. For reduced motion, choose an alternative suited to the medium that preserves essential information and any required interaction; a finished still may suit an autoplay reel, while an interactive product still needs usable feedback. For key criteria state the conditions and observable outcomes; for expressive work include the key frame's focal hierarchy and the intended visual relationship or transition. When the prompt requests implementation, ask the implementer to inspect rendered initial, key interaction, and final states at representative sizes and refine material mismatches in hierarchy, proportions, asset crops, font fallback, and motion rhythm where applicable. For implementation briefs where visual expression matters, name what to compare in the rendered key states and what mismatch warrants revision even if the feature works. Report any unavailable visual check instead of implying it happened. Use representative interaction or viewport checks when relevant rather than vague claims of quality. Keep acceptance proportionate to the task. A demonstration's frame rendering requirements do not substitute for real interaction or product testing.

For refinement, preserve effective details and existing constraints. Include consequential trade-offs in the prompt when they affect implementation.

Before delivery, audit the draft internally:

1. **Visual specificity:** Can a builder picture the defining view from its focal point, hierarchy, and visual treatments? When the brief leaves visual or interaction direction open, does a product-specific object, action, or data relationship shape the composition, primary interaction, or narrative? Apply the substitution test from [visual direction](references/visual-direction.md) to the finished brief. If it still reads as generic, strengthen one consequential design decision while preserving familiar patterns that serve the task. When visual expression is a goal, check that the idea shapes both the defining view and its most consequential next state, if any. Specify what draws the eye in each, what visual relationship persists, and what visible change makes the new state legible. If the concept is evident only from its name, palette, or ornament, revise the composition or state treatment before adding detail.
2. **Layout precision:** Can a builder place the key elements and adapt their relationships at the relevant viewport sizes?
3. **Component completeness:** Are the contents, controls, and applicable states of each key component specified?
4. **Content realism:** Are representative labels and values plausible, consistent across states, and clearly identified if staged?
5. **Interaction coverage:** Can every defining interaction or beat be traced from its trigger through feedback to a settled state, including applicable interruption, return, or recovery paths?
6. **Motion choreography:** Where motion matters, are the moving elements, start and end states, timing or progression, and key overlaps or holds reproducible? When an element's appearance, disappearance, or replacement changes what the viewer understands or can do, specify its visibility before the trigger, when it changes, what remains stable, and what is visible when the transition settles.
7. **Technical feasibility:** Does the brief fit the known stack, assets, data, and target environment? Are unconfirmed dependencies and applicable fallbacks explicit? Where relevant, do replay and capture requirements account for state history?

Revise the draft to fix material gaps, vague wording, contradictory states, or incomplete sequences. Recheck the affected states and confirm the prompt still serves the user's objective with observable completion criteria. Replace generalities with observable decisions and remove repetition. Do not add prose merely to make the prompt look detailed. Keep the audit internal.

## 5. Deliver

For generation, refinement, or extension, deliver only the final self-contained prompt in one copyable fenced code block unless the user requests another format. Use a longer outer fence when the prompt itself contains fences. Include material assumptions and implementation constraints inside the prompt; keep the draft and audit internal. Ask before finalizing if a material decision requires user input, as described in [Resolve material uncertainty](#2-resolve-material-uncertainty).

For evaluation-only requests, report prioritized findings and their consequences rather than rewriting unless the user asks for a rewrite.

Use the user's language unless they request another. A generated prompt is a proposal; do not claim the resulting implementation has been built or validated.
