# Experience techniques

Use this reference when an experience depends on a material technical choice. Start with the ideal experience: identify what the audience must perceive or do, what must remain continuous, and the acceptable simpler experience. Then propose a mechanism only where it helps achieve that outcome. The options below are candidates, not a stack or style preset; combine them only when their responsibilities fit.

For each material choice in a prompt, state the intended result, a suitable technique and why, the baseline and failure fallback, and an observable check. Respect the existing stack and user constraints. Select fonts, visual style, dependencies, and APIs for the brief, not by default; a library such as GSAP is an option only when its capabilities justify its cost and fit the project.

## Choose by experience goal

### Continuous relationships

Keep the identity and context of an object clear as it moves, changes, or connects to a result—for example, a selected source passage and its corresponding extracted field. A stable layout, explicit selection, and labels can provide the baseline without motion.

- **Options:** CSS transitions or the Web Animations API for interruptible changes; SVG paths for connections; a view-transition mechanism for a change between views when its capture and lifecycle fit. A shared timeline can coordinate related effects.
- **Fit and fallback:** Use motion only where it clarifies continuity. If a transition or capture is unavailable or interrupted, show the correct final state and preserve selection, context, and focus; do not make meaning depend on a drawn line or animation completing.
- **Performance and verification:** Avoid repeatedly measuring and changing layout during animation where practical. Check the relationship before, during, and after rapid reversal, resizing, and keyboard navigation; verify the final state without the effect.

### Scroll narrative

Let the reader control the pace while content remains understandable in ordinary document order. The baseline is a readable page with all essential content available without scroll-linked effects.

- **Options:** CSS scroll-driven animation where supported; an intersection observer for discrete entrance or active-section state; JavaScript driven by scroll position when precise continuous coordination is necessary.
- **Fit and fallback:** Use continuous progress only when it contributes to the story; discrete section changes may suffice. If the mechanism is unavailable, retain normal scrolling and visible content. Avoid trapping scroll or making reading dependent on exact scroll positions.
- **Performance and verification:** Minimize work on scroll, especially layout reads and writes; profile on a representative device. Check fast and reverse scrolling, deep links, resize, keyboard scrolling, and the baseline with the enhancement disabled.

### Material deformation

Make a surface appear to bend, refract, or respond to an action while keeping its content legible. A static or simply animated surface that retains hierarchy is the baseline.

- **Options:** CSS gradients, masks, filters, and transforms for restrained treatments; SVG filters or paths for shaped distortion; Canvas 2D for drawn effects; WebGL shaders for per-pixel deformation or refraction when their complexity is justified.
- **Fit and fallback:** Choose the least costly method that achieves the visual target. Supply a clear static or simpler surface for unsupported rendering, initialization failure, or context loss; it must not hide controls or essential information.
- **Performance and verification:** Filters, blur, large translucent areas, pixel density, and shader work can be expensive; measure paint and GPU cost on target devices. Inspect text contrast and the effect at representative sizes, and test the fallback explicitly.

### Responsive space

Make composition and behavior adapt to available space and input without losing the focal relationship. The baseline is a fluid, readable layout in normal document flow.

- **Options:** CSS grid, flexbox, intrinsic sizing, and media or container queries for layout; resize observation only when rendering genuinely needs measured dimensions; pointer input as an optional enhancement rather than a requirement.
- **Fit and fallback:** Reflow or simplify spatial layers when space is constrained; retain access to content and controls without hover, precise pointing, or decorative depth. Canvas and WebGL scenes need an equivalent accessible content and control layer where they carry meaningful information.
- **Performance and verification:** Bound canvas resolution and redraw work to the device and effect. Check narrow and wide viewports, zoom, touch, keyboard, content growth, and the non-pointer experience; check resizing does not reset meaningful state.

### Deterministic recording

Make repeated capture yield the intended same visual state for the same requested frame. Use the reel reference for the capture contract; the technical decision here is how to produce that state.

- **Options:** Derive visual state from an explicit time parameter for direct seeking; use a seeded, fixed-step simulation with defined inputs and reset when history is essential. A normal real-time animation loop is suitable for preview but does not alone guarantee frame-exact capture.
- **Fit and fallback:** Choose direct seeking when state can be computed independently; use simulation only when history matters and its replay cost is acceptable. If deterministic export cannot be established, describe the limitation and offer a real-time preview or explicitly non-frame-exact recording instead of claiming equivalence.
- **Performance and verification:** Account for asset readiness, font fallback, randomness, browser rendering differences, and simulation stepping. Render selected frames in and out of order, reset and repeat, and compare outputs under the stated capture environment; investigate differences rather than assuming cross-browser pixel identity.

## Cross-cutting constraints

- **Compatibility:** Establish target browsers and devices before prescribing a browser feature. Check current first-party documentation and compatibility information, plus installed versions and project configuration when relevant; feature-detect where possible and specify the baseline. Do not infer current support from this reference. Obtain user agreement before relying on experimental or unstable features, and identify the consequences and fallback.
- **Real interaction:** Keep controls and meaningful content in semantic HTML, with labels, keyboard operation, visible focus, and appropriate focus management. When a dismissal, navigation, view change, or refresh removes the focused control, specify where focus returns—a destination that supports the next task—and name a fallback if that destination is no longer present. Visual layers must not intercept or obscure interaction. A scripted reel or a canvas rendering does not establish that interaction works.
- **Motion and control:** Honor reduced-motion preferences with an alternative that preserves essential information and any required interaction. Match it to the medium: a finished still may suit an autoplay reel, while an interactive product still needs usable feedback. Provide pause or stop controls when needed for moving or auto-updating content; test interruption and resumption where applicable.
- **Effect mechanisms:** When an advanced effect is central, suggest a mechanism suited to it: semantic HTML and CSS for ordinary controls, SVG for drawn paths and gauges, Canvas 2D for many drawn elements, WebGL for pixel-level deformation or refraction, CSS 3D transforms for interface perspective. Explain the trade-offs, separate the required result from the suggestion, and include a fallback if the technique may be unavailable.
- **Rendering cost:** `transform` and `opacity` can sometimes be composited, but do not guarantee compositor-only rendering or smoothness. Large layers, blending, filters, and surrounding work still cost resources. Profile the actual implementation and target hardware; avoid prescribing optimization hints without evidence.
- **Prompt acceptance:** Require checks of the intended experience and its baseline or failure path, not just API availability. State the environment and any checks that could not be performed; a suggested technique is not evidence of compatibility, performance, or a working result.
