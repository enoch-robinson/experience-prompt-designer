# Compose a continuous experience

Use for changes whose meaning depends on another moment, object, or view. Start with the relationship a builder could break even if every component looked right. Follow just that path; these are design decisions, not sections to append to a prompt.

## What drives the change?

Identify what advances each part and what can interrupt it. In a mixed interaction, name the handoff: a click might start a timed illustration while only an external event can confirm the underlying task.

- **User navigation:** Follow the task into detail and back. Reveal information at the decision that needs it. Identify what remains in view, what is still operable, and how the user finds the same item on return.
- **Direct manipulation:** Map contact and movement to an observable property. Account for limits, reversal, release, or cancellation when they affect the result. Continue from the current position rather than replaying an entrance.
- **Scripted time:** Follow the ordered phases. For each meaningful handoff, distinguish what starts together, what follows, and what settles before the next phase takes attention. Use the [reel guidance](product-reel.md) for timing and pacing.
- **Events and data:** Identify which update authorizes each visible claim. A newer selection can change what is shown without cancelling work on the earlier item. Keep late results associated with their source. For real tasks, follow the [production contract](production-interface.md).

## What stays recognizable?

Trace one object across the change. Name its identifying detail, the surrounding context that must survive, and which parts may move, change scale, appear, or retire. Distinguish a fixed screen coordinate from a stable relationship inside a moving container. If a layout must reflow, preserve the relationship, not an impossible position.

For a continuous transformation, pair the source with its destination. Describe the anchor, path and treatment of content at the point where two plausible implementations differ. For instance, as a large image becomes a row thumbnail, its crop may tighten while the title moves alongside it; the title should not shrink with the image. Object identity need not require a particular rendering technique.

## What changes together?

Take one consequential input or event. Write what now deserves attention, then the supporting responses in the same passage. When a selection changes, its image, caption, value, units, marker, and actions must describe the same item wherever present. Specify which cues track continuous progress, which switch at a boundary, and which persist after activity stops. Synchronization means agreement, not identical motion.

Give repeated changes consistent meanings. A value updating within one scale can move continuously; switching to an unrelated unit may need an immediate relabel rather than counting through meaningless intermediate values. Keep the current operation distinct from accumulated work: a scan can leave an outline behind without keeping that region active.

## Where does each path settle?

Compare only the exits the brief calls for. Name the fact established, what remains unresolved, and what the user can do next. Collapsing a view changes the space available; it need not undo work. Cancelling an action depends on what can still be stopped. Resetting a staged replay can clear its history without implying a real transaction was reversed.

If another input can arrive mid-change, try it once at the vulnerable point. Specify which state takes precedence, where feedback resumes, and what must no longer update. Keep focus with the task when a control moves or disappears.

## Pick the check that separates the outcomes

- If two implementations have identical endpoints, give the builder an intermediate frame to inspect and a feature to track through it, or reverse before the transition settles.
- If views can drift, compare the active object, data and available action at the same instant, then switch objects before a delayed response.
- If different exits look alike, take both from the same starting point and compare the retained result, next action, and focus.

For a full worked brief, consult [layered diagnosis](examples/layered-interaction.md) for spatial drill-down and retained facts, or [phased deployment](examples/phased-interaction.md) for a user-triggered sequence with timed handoffs and cancellation. Use only the example that resolves the open question.
