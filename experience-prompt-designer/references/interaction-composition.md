# Compose a continuous experience

Use for changes whose meaning depends on another moment, object, or view. Start with the relationship a builder could break even if every component looked right. Follow just that path; these are design decisions, not sections to append to a prompt.

## What drives the change?

Identify what advances each part and what can interrupt it. In a mixed interaction, name the handoff: a click might start a timed illustration while only an external event can confirm the underlying task.

- **User navigation:** Follow the task into detail and back. Reveal information at the decision that needs it. Identify what remains in view, what is still operable, and how the user finds the same item on return.
- **Direct manipulation:** Map contact and movement to an observable property. Account for limits, reversal, release, or cancellation when they affect the result. Continue from the current position rather than replaying an entrance.
- **Scripted time:** Follow the ordered phases. For each meaningful handoff, distinguish what starts together, what follows, and what settles before the next phase takes attention. Use the [reel guidance](product-reel.md) for timing and pacing.
- **Events and data:** Identify which update authorizes each visible claim. A newer selection can change what is shown without cancelling work on the earlier item. Keep late results associated with their source. For real tasks, follow the [production contract](production-interface.md).

For a gesture that crosses a transition, follow the contact as well as the object. If the user keeps holding while a control unfolds, does movement count immediately or is a new press needed? Match the invitation to that choice. For uninterrupted use, preserve the grab offset or map displacement from contact so the moving layout cannot create progress. When a user catches a returning handle, stop the return and measure further movement from the current value. Check a release during the handoff.

## What stays recognizable?

Trace one object across the change. Name its identifying detail, the surrounding context that must survive, and which parts may move, change scale, appear, or retire. Distinguish a fixed screen coordinate from a stable relationship inside a moving container. If a layout must reflow, preserve the relationship, not an impossible position.

For a continuous transformation, pair the source with its destination. Describe the anchor, path and treatment of content at the point where two plausible implementations differ. For instance, as a large image becomes a row thumbnail, its crop may tighten while the title moves alongside it; the title should not shrink with the image. Object identity need not require a particular rendering technique.

When a detail in a still becomes an independent object, account for the original pixels, including any baked-in shadow. Say what fills the gap, what occludes the object, and which version remains at rest. Anchor the object to the displayed image feature through resizing and cropping. If the necessary clean background is unavailable, identify what the stand-in cannot demonstrate.

## What changes together?

Take one consequential input or event. Write what now deserves attention, then the supporting responses in the same passage. When a selection changes, its image, caption, value, units, marker, and actions must describe the same item wherever present. Specify which cues track continuous progress, which switch at a boundary, and which persist after activity stops. Synchronization means agreement, not identical motion.

For linked motion, name the common driver once and describe how each part responds. A handle can move linearly while a fold tightens only near the end. For directly scrubbed properties, pause, reverse, and revisit the same position at a different speed: the fold should agree with the handle each time. Separate any intentional inertia, accumulated marks, or one-shot events from this check.

Give repeated changes consistent meanings. A value updating within one scale can move continuously; switching to an unrelated unit may need an immediate relabel rather than counting through meaningless intermediate values. Keep the current operation distinct from accumulated work: a scan can leave an outline behind without keeping that region active.

## If sound or haptics carry feedback

Use them only when requested or when they serve an open design goal. Tie each cue to an action, boundary crossing, or confirmed result. For repeated crossings, decide what happens in reverse, at high speed, and during automatic return. For instance, tick on deliberate detent crossings in either direction, combine rapid ticks rather than queuing them, and stop on release. Check that interruption leaves no stale cues. Respect platform activation and mute settings; keep the result understandable without the cue.

## Where does each path settle?

Compare only the exits the brief calls for. Name the fact established, what remains unresolved, and what the user can do next. Collapsing a view changes the space available; it need not undo work. Cancelling an action depends on what can still be stopped. Resetting a staged replay can clear its history without implying a real transaction was reversed.

If another input can arrive mid-change, try it once at the vulnerable point. Specify which state takes precedence, where feedback resumes, and what must no longer update. Keep focus with the task when a control moves or disappears.

## Pick the check that separates the outcomes

- If two implementations have identical endpoints, give the builder an intermediate frame to inspect and a feature to track through it, or reverse before the transition settles.
- If views can drift, compare the active object, data and available action at the same instant, then switch objects before a delayed response.
- If different exits look alike, take both from the same starting point and compare the retained result, next action, and focus.

For a full worked brief, choose only the example that resolves the open question:

- [Layered diagnosis](examples/layered-interaction.md): spatial drill-down and retained facts.
- [Phased deployment](examples/phased-interaction.md): a user-triggered sequence with timed handoffs and cancellation.
- [Expressive interaction](examples/expressive-interaction.md): one gesture carries a subject-specific object across a layout change, with linked material and sound cues.
