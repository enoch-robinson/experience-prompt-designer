# Prompt craft: make the defining decision buildable

## Choose the depth before the structure

Ask what the recipient must be able to do with the prompt. The same subject can call for very different detail. For a ticket exchange, for example:

- **Judge a concept or still:** Show how the original and proposed journeys can be compared at a glance. Describe the focal arrangement and representative content; leave the submission flow open.
- **Build a prototype:** Trace one exchange through selection, price difference, confirmation, and the resulting ticket. Identify what is simulated. For a scripted demonstration, specify when those changes become visible and how long the comparison can be read instead of inventing extra controls.
- **Specify production behavior:** Establish what confirms the exchange, which ticket remains valid while waiting, and how to recover if the answer is unknown. Flag missing business rules rather than deciding them by analogy.

Within any one brief, vary the precision. A standard back icon may need only a name; whether Back discards a proposed exchange may need an explicit outcome. For a local change, follow only its immediate consequences. Under a length limit, cut routine styling and implementation suggestions before defining behavior or hard constraints.

## Choose the reading order

Preserve a useful existing structure and the user's voice. For a still, lead the eye from the focal relationship to supporting details. For direct manipulation, follow contact through release. For longer journeys, let headings show where the reader is:

- **Spatial layers:** Start with the persistent view, then name each deeper task and the return, e.g. “Route overview → Inspect a stop → Back to the route”. Introduce controls when first needed and say what remains available behind each layer.
- **Interaction sequence:** Name the trigger, meaningful phases, and settled result, e.g. “Start transfer → Copy files → Verify receipt”. Keep each phase's imagery, copy, and feedback together rather than splitting them into component inventories.

For mixed work, use the dominant path for headings and describe short sequences inside the relevant layer. A short edit needs no section scaffolding.

State the required result first, then any proposed technique. Give a shared rule once and name local exceptions where they occur. For example, a color reserved for active controls can also appear in a finished illustration if those roles are clearly distinct.

## Translate intent into evidence

Find the phrase doing the design work. Imagine two plausible implementations that both claim the quality. If one loses the intent, describe the smallest observable difference in the user's terms. If both work, leave the choice open. Preserve evocative language where it guides the design; a mood word is not a defect by itself.

The same word can mean different things. Choose the cue from the task, not a fixed dictionary of effects:

- **“Quiet” in a still:** “Let the map sit quietly behind the route. Keep roads and place names legible but lower in contrast than the route; the current stop stands out even where streets crowd together.” Check the busiest area, not an empty corner.
- **“Quiet” during editing:** “When autosave finishes, update the status beside the title. Keep the caret, selection, and scroll position in the document.” Try saving while typing; a subtle toast that steals focus still fails.
- **“Responsive” while dragging:** “Keep the point grabbed on the photo under the pointer. Reverse direction mid-drag and the photo follows immediately, without finishing the previous move first.” Check the reversal, not just the drop position.

A duration, frame rate, or library alone cannot establish those relationships. Keep supplied constraints. When tuning needs a number, label it as a proposed starting value and say what to watch for. Check the cue, not a claim that everyone will feel the same way.

## Spend precision where interpretations diverge

- **Frame the view.** Identify the focal object, its scale, and the alignment, spacing, or layering that holds the composition together. Say which relationship must survive on a narrow screen. Use project tokens, measured values, or proposed relative rules as appropriate.
- **Make content concrete.** Place the heading, action, and representative labels or values in the layout. Include enough variation to expose wrapping, precision, or alignment problems. If a small component carries meaning, specify its content, location, and applicable states.
- **Describe the telling detail.** A stable baseline can keep changing digits readable; a moving highlight can reveal a material edge.
- **Describe the movement.** Replace “smoothly expands” with what a viewer could track: “The bottom edge stays put as the top rises; reveal the rows inside the growing space without stretching their type.” Add direction, rhythm, clipping, or intermediate positions only where they change the result.
- **Write through the result.** Give the operation and the evidence it leaves, not just a success adjective. For staged examples, “Indexing pages” might settle to “24 pages indexed.” Check names, totals, units, elapsed time, and marker positions against the same underlying fact. Clearing a field does not itself rerun a query.
- **Separate promise from technique.** For example, a selected passage and its extracted value must remain visibly paired. A connecting line might help on wide screens. When panes stack, repeated labels and preserved selection could maintain the pairing. Check that correspondence is clear without the line.

## Test a plausible shortcut

Imagine a builder satisfying every noun in the brief while losing the experience. Could they animate two unrelated previews when one should become the other? Specify the missing correspondence first. Add an exclusion only when a likely shortcut would still defeat the intent. Preserve user-supplied exclusions without inventing substitutes.

A restriction on one transition belongs there, even if other transitions have their own limits. When several risks cut across phases or views, collect them once under a short heading in the user's language, such as “Do not” or “不要做”. Name concrete mistakes: “Do not reset the selection when switching views” or “Do not mark a transfer complete on local submission.” Omit the section when there is no shared risk or the requested format precludes it. Avoid generic bans and negative restatements of every positive instruction.

## Optional calibration

Only if a specific decision is still unclear, read the matching example. Borrow its reasoning, not its features, dimensions, or style.

- [Interruptible interaction](examples/interruptible-interaction.md): link logical state to animated geometry and test a reversal.
- [Visual comparison](examples/visual-comparison.md): make a distinctive choice without adding a feature.
- [Spatial continuity](examples/spatial-continuity.md): distinguish a user goal from a suggested effect.
- [Scripted reel](examples/scripted-reel.md): calibrate detail across a key frame, timeline, and repeatable playback.
- [Layered interaction](examples/layered-interaction.md): group details by task depth while preserving the object and unresolved condition.
- [Phased interaction](examples/phased-interaction.md): write a clickable demo with synchronized phases and distinct success and cancellation paths.
