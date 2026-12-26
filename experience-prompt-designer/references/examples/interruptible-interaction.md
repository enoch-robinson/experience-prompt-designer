# From an impression to a mechanism

“Make the record button unfold like a soft capsule” gives a direction. “Use an animation library” still leaves the hard part open. For a simulated prototype, a proposed implementation could read:

> Keep one 56 px stop/start hit area anchored at the left of a 56 px high capsule. Expand the surface to the right, up to 248 px or the available width. Keep the end radius at 28 px. Reveal the timer and waveform through a clipping layer; do not stretch the glyphs. The button, focus ring, and accessible name belong to the control, outside the clip.
>
> Toggle simulated recording immediately. Drive the visible width and reveal from the same progress `p` in `[0, 1]`: `width = 56 + (expandedWidth - 56) * p` in CSS pixels. Try a 240 ms ease-out expansion. Reverse from the current progress on an early stop; derive elapsed time from the recording start, not animation completion. With reduced motion, switch straight to the requested state.
>
> Stop halfway through expansion. The timer must stop on input, the surface must close without first jumping to full width, and focus must stay on the same button. If digits appear squeezed, check the clip and text layers before tuning easing.

The numbers are proposals for this example. Carry over the connection between state, geometry, and a failure-revealing test, not the dimensions or effect.
