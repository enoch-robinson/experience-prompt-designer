# CSS and browser APIs

Keep text, controls, and focus in semantic DOM. Separate the stable hit area from the surface that moves. Choose by what must change:

- **Space:** If neighbors must move, describe the actual grid tracks or intrinsic size change. For a component that reflows independently of the viewport, use a container query with a fluid default. Set the breakpoint where real content stops fitting, not at an arbitrary device name.
- **Visibility:** Use a clipped inner layer for a hard reveal or a gradient mask for a soft edge. Keep the focus ring outside it. Visually hidden controls must not remain reachable while unavailable; settle focus before hiding an active subtree. Without the enhancement, show readable content.
- **Reversal:** Use CSS transitions for simple state changes. For a reversible sequence, keep one Web Animations API animation per moving layer, align their timelines, and reverse from the current playhead. Keep application state authoritative; an obsolete completion callback must not overwrite a later action. Use a view transition only if a snapshot can represent the change and the same update works without it.
- **Direct manipulation:** Record the initial pointer offset in local CSS pixels, capture the active pointer, and preserve native scrolling on unclaimed axes through `touch-action`. Specify release, cancellation, and lost capture. A tap or keyboard action should be able to reach the same meaningful result.

For a soft press, for example, move the face down 2 CSS px while shortening its lower shadow by the same amount. Keep the hit area fixed. Release outside, interrupt with another press, and check that the surface settles once, focus stays visible, and adjacent content never shifts. Reduced motion can use an immediate color or border change.
