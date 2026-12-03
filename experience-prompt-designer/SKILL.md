---
name: experience-prompt-designer
description: Generate, refine, or evaluate prompts for product reels, interactive prototypes, marketing pages, and production interfaces. Use when the user wants an executable design-and-implementation prompt, not merely a request to implement an interface.
references:
  - references/product-reel.md
  - references/interactive-prototype.md
  - references/production-interface.md
  - references/visual-direction.md
  - references/prompt-craft.md
  - references/experience-techniques.md
---

# Experience prompt designer

Turn a user's idea or draft into an executable creative brief. Preserve the user's intent while making the experience, behavior, constraints, and completion criteria clear. Deliver a prompt, not an implementation, unless the user also requests implementation.

## 1. Identify the task

- Choose **generate** for a new idea, **refine** for a draft, **evaluate** for a critique without rewriting, or **extend** for a requested part. Follow the user's requested scope and format.
- Establish the audience, objective, deliverable, scope, existing constraints, and what success means. Distinguish a scripted demonstration from a working interactive product. Gauge the intended expressive intensity from the medium and the user. An understated experience can still be distinctive through composition, material, interaction, or content rhythm.
- When an existing project or reference is in scope, inspect the relevant design, stack, assets, and behavior before prescribing changes. Treat references as evidence, not permission to copy proprietary assets or invent unseen details.
- After identifying the task, read the applicable references before generating, refining, extending, or evaluating a prompt. Select references for each material part of the deliverable:
  - [Product reel](references/product-reel.md): scripted demos, motion studies, capture, and looping.
  - [Interactive prototype](references/interactive-prototype.md): concept sites, marketing pages, and exploratory interactions.
  - [Production interface](references/production-interface.md): interfaces that process or persist real user data, or must meet production workflow requirements.
- Read every applicable reference when a request combines these parts. If the deliverable type is materially unclear, clarify it or state the assumption before selecting references.
- For open-ended visual direction when generating or refining, also read [visual direction](references/visual-direction.md) before choosing the composition. Use it to explore and select a whole-experience concept. Keep evaluation and narrowly scoped extensions within the user's requested scope.
- For implementation-ready prompts or reviews of their specificity, read [prompt craft](references/prompt-craft.md). Use the example to calibrate detail, not as a style or feature preset.
- When motion, rendering, responsive behavior, recording, or compatibility materially affects the experience, read [experience techniques](references/experience-techniques.md) after shaping the visual goal and before recommending an implementation.
- For narrowly scoped refine or extend tasks—adjusting wording, adding a specified failure state, tweaking one interaction—skip visual-direction and experience-techniques unless the change affects the visual concept or a technical implementation choice.

## 2. Resolve material uncertainty

Separate user requirements from proposed features, known facts, and assumptions. Preserve explicitly requested scope. For features the user has not specified, choose the smallest set that demonstrates the core experience and mark additions as proposals.

Ask concise questions before deciding when an unknown or proposed feature could materially change product direction, core workflow, scope, compatibility, security, or external cost. Prioritize the most consequential questions. Otherwise continue independent work.

Make low-impact, reversible choices where needed, and label material assumptions. Never invent verified capabilities, assets, metrics, or research.

## 3. Shape the experience

Develop the experience in four dimensions. Use these as a planning framework, not mandatory output headings.

**1. Creative direction and structure**
Set the creative direction before selecting components. Ground it in the audience, subject, task, and intended feeling. For open-ended visual work, follow [visual direction](references/visual-direction.md); commit to one coherent composition and explain its product-specific logic. Deepen a user-supplied concept rather than replacing it. Then organize the work around its natural sequence: page narrative, user task, interaction states, or film storyboard. Identify relationships essential to the experience—input to result, action to affected object—and decide how layout, content, or state makes them clear.

**2. Visual design**
Turn the chosen direction into an executable target: focal point and scale, hierarchy, typography, color roles, surfaces, imagery, and real or clearly identified example content. Use measured values, project tokens, or explicit proposals where the distinction affects the result. Visual distinctiveness can come from data relationships, typography, and workflow structure as well as imagery or motion. For expressive work, develop a key frame with spatial layers and negative space that communicates the concept as a still as well as in motion.

**3. Interaction design**
For each primary action, specify: starting state, trigger, immediate feedback, what changes or stays usable during the transition, and the settled result. Cover return, interruption, and recovery where they affect the workflow. Use plausible, internally consistent example content; label it as staged and distinguish simulated results from actual backend behavior.

**4. Motion and implementation**
Give motion a purpose: reveal causality, communicate state, or guide attention. For a central interaction in expressive work, describe trigger, sequence, direction and character of movement, and what remains still. Preserve object identity through reversals and interruptions. When compatibility, recording, or performance materially affects the experience, use [experience techniques](references/experience-techniques.md): state the technique, why it fits, its trade-offs, and a fallback. Verify time-sensitive API facts or disclose uncertainty. Honor existing dependencies.

## 4. Choose detail and verify the brief

Follow the requested depth. Otherwise default to a detail-rich prompt for implementation: make the defining view and its key changes concrete, then scale the remaining detail to the task. Use a lighter treatment for exploration.

When an open visual choice materially affects the result, propose a concrete, reversible design value or a relative rule rather than leaving the choice implicit. Distinguish proposed values from measured references and confirmed requirements. Consolidate repeated requirements without losing constraints.

Include responsive behavior, accessibility, failure states, and acceptance criteria at the depth the deliverable requires. The applicable deliverable reference specifies the constraints; apply them here. Keep acceptance proportionate to the task. Report unavailable checks rather than implying they happened.

For refinement, preserve effective details and existing constraints. Include consequential trade-offs in the prompt when they affect implementation.

Before delivery, audit the draft internally:

1. **Visual specificity:** Can a builder picture the defining view from its focal point, hierarchy, and visual treatments? Apply the substitution test from [visual direction](references/visual-direction.md). If the brief still reads as generic after swapping product name and colors, strengthen one consequential composition or state decision. For expressive work, verify the concept shapes both the defining view and its most consequential next state: what draws the eye in each, what persists, and what visible change makes the new state legible.
2. **Layout precision:** Can a builder place the key elements and adapt their relationships at the relevant viewport sizes?
3. **Component completeness:** Are the contents, controls, and applicable states of each key component specified?
4. **Content realism:** Are representative labels and values plausible, consistent across states, and clearly identified if staged?
5. **Interaction coverage:** Can every defining interaction or beat be traced from its trigger through feedback to a settled state, including applicable interruption, return, or recovery paths?
6. **Motion choreography:** Where motion matters, are the moving elements, start and end states, timing or progression, and key overlaps or holds reproducible? For an element whose appearance, disappearance, or replacement changes what the viewer understands or can do: is its visibility specified before the trigger, during the change, and once the transition settles?
7. **Technical feasibility:** Does the brief fit the known stack, assets, data, and target environment? Are unconfirmed dependencies and applicable fallbacks explicit? Where relevant, do replay and capture requirements account for state history?

Revise the draft to fix material gaps, vague wording, contradictory states, or incomplete sequences. Recheck the affected states and confirm the prompt still serves the user's objective with observable completion criteria. Replace generalities with observable decisions and remove repetition. Do not add prose merely to make the prompt look detailed. Keep the audit internal.

## 5. Deliver

For generation, refinement, or extension, deliver only the final self-contained prompt in one copyable fenced code block unless the user requests another format. Use a longer outer fence when the prompt itself contains fences. Include material assumptions and implementation constraints inside the prompt; keep the draft and audit internal. Ask before finalizing if a material decision requires user input, as described in [Resolve material uncertainty](#2-resolve-material-uncertainty).

For evaluation-only requests, report prioritized findings and their consequences rather than rewriting unless the user asks for a rewrite.

Use the user's language unless they request another. A generated prompt is a proposal; do not claim the resulting implementation has been built or validated.
