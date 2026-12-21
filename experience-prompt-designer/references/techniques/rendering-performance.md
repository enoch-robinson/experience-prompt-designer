# Rendering performance

Identify what must stay responsive and what can degrade. Name a representative device, viewport, and costly moment when known. Ask the implementer to compare the same interaction before and after the change, separating input latency, frame pacing, and visual quality. Treat suspected bottlenecks as hypotheses.

- **Input and scheduling:** For a pointer follower, record the latest target and consume it once per visual frame in the existing render loop. For handwriting or a sampled trajectory, preserve intermediate samples. Keep high-frequency visual values out of unnecessary component rerenders. Batch geometry reads before writes.
- **CPU or allocation pressure:** Reuse typed arrays, vectors, paths, and static layers where profiling shows repeated work. For many repeated objects compare batching or instancing against the current draw cost. Avoid rebuilding the scene to change a uniform.
- **Pixel cost:** Compare the effect at two render scales while holding CSS dimensions fixed. Halving both dimensions quarters the pixel count, not necessarily the frame time. If fill cost dominates, reduce offscreen effect resolution, samples, or overdraw before softening type or hit targets. Keep the final capture resolution explicit.
- **Idle and lifecycle:** Redraw on demand when settled. Pause unnecessary work when hidden, reset elapsed-time bookkeeping on resume, and release owned resources on teardown. Decide whether the task clock keeps advancing independently of rendering.

Verify rapid input, resize, and return from an inactive tab. For replay or export, avoid wall-clock-dependent quality changes: choose a fixed quality tier and repeat the same frames. If target hardware is unavailable, prescribe measurements and a fallback rather than promising a frame rate.
