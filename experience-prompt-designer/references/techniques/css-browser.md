# CSS and browser APIs

Keep text, controls, and focus in semantic DOM. Separate the stable hit area from the surface that moves. Choose by what must change:

- **Space:** Transform a decorative surface when its layout slot stays fixed. If neighbors must reflow, change actual tracks or size. Where supported, `interpolate-size: allow-keywords` can transition a length to `auto` without measuring in JS; it still incurs layout. Fall back to immediate reflow. Use a fluid default and a container query where the content stops fitting.
- **Visibility:** Clip an inner layer to reveal content without scaling glyphs; use a mask for a soft edge. Keep focus rings outside. Move focus before making a subtree unavailable; `inert` can prevent interaction during exit. Opacity alone cannot. For entry from `display: none`, consider `@starting-style`; transitioning `display` itself also needs `allow-discrete`. Preserve the usable settled state without transitions.
- **Overlays:** Where supported, consider a native popover for nonmodal dismissal and CSS anchor positioning for placement before writing geometry observers. Check focus return, viewport edges, and fallback placement.
- **Direct manipulation:** Record the initial pointer offset in local CSS pixels, capture the active pointer, and preserve native scrolling on unclaimed axes through `touch-action`. Specify release, cancellation, and lost capture. A tap or keyboard action should be able to reach the same meaningful result.

## Reversal and interruption

Use CSS transitions on named properties for simple toggles. Use a view transition only when a snapshot represents the change and the update also works without it.

For exact reversal, share **elapsed time**, not just a start time. With the Web Animations API, synchronize start, playback rate, and total duration. Encode waits and holds with keyframe offsets on a linear timeline. For a 300 ms sequence where A finishes at 100 ms and B spans all 300 ms, give A offsets `[0, 1/3, 1]` and values `[start, end, end]`. Reverse at 220 ms: A must hold while B rewinds to 100 ms. Independently reversing an already finished 100 ms animation loses that hold. For scrubbing or seeking, derive all layers from one progress value.

Test reversal during both a hold and active movement. The last accepted input owns state and focus, even with stale callbacks or reduced motion. A press can change color immediately instead of moving the face; releasing outside must still reset it.
