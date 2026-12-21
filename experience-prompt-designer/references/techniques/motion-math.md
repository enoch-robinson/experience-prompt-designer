# Motion math

Map a dragged handle or scrubber directly to input; reserve lag for trailing details. Use a timed transition for a fixed-duration change, a spring when release velocity matters, and an absolute time function for repeatable seeking without history.

## Mapping and local influence

- Map a nonzero input interval to `p = clamp((x - start) / (end - start), 0, 1)` and interpolate `a + (b - a) * p`. Give each endpoint a visible meaning. For a collapsed range, choose the appropriate settled state rather than dividing by zero.
- For a local dent, compute distance in one coordinate space. With normalized UVs and a rectangular surface, use `d = length((uv - pointerUV) * sizePx)`. For positive radius `r` in the same pixels, `1 - smoothstep(0, r, d)` falls from full influence to zero. Keep amplitude separate from radius. On a wide surface, a circular influence should still be circular.

## Following and release

For a non-overshooting follower, tune by time rather than a fixed blend per frame. With positive half-life `h` and elapsed time `dt`, both in seconds:

```js
function follow(current, target, dt, h) {
  return current + (target - current) * (1 - 2 ** (-dt / h))
}
```

At a fixed target, half the error remains after `h`. Try `h = 0.06` for a decorative follower; reduce it if reversals feel detached. For many followers sharing `dt` and `h`, compute the blend factor once per frame. Compare equal elapsed times at different refresh rates. Snap within a visually negligible tolerance and stop updating when idle.

If momentum matters, preserve both position and velocity on retargeting. Use an existing spring solver or a stable bounded-step integrator. For mass `m` and stiffness `k`, damping near `2 * sqrt(k * m)` is a starting point for a critically damped linear spring. Reduce damping only for deliberate overshoot. Test reversal at peak speed, interruption, and resume after a long pause. History-dependent motion needs replay from known state for deterministic capture.
