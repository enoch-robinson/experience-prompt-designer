# Rendering performance

Identify what must stay responsive and what can degrade. Name a representative device, viewport, and costly moment when known. Ask the implementer to compare the same interaction before and after the change, separating input latency, frame pacing, and visual quality. Treat suspected bottlenecks as hypotheses.

## Schedule only necessary work

Use the existing renderer's invalidation mechanism. Otherwise, for an on-demand canvas, let input, resize, asset readiness, and state changes request a frame only if none is pending. Clear the pending handle on entry, update from elapsed time, draw even the final settled state, and request another frame only while work remains. Coalesce pointer-following targets, but preserve intermediate handwriting or trajectory samples.

Pause unnecessary work while hidden. Clear cancelled handles, reset the frame clock on resume, and request a fresh draw. Decide separately whether the task clock keeps advancing. Release owned resources on teardown. Verify idle frames stop and one new input wakes the renderer.

## Isolate the bottleneck

Change one variable at a time on the same interaction:

| Symptom | Check first | If confirmed |
| --- | --- | --- |
| Input lags or frames stall | Trace long tasks, forced layout, component rerenders, and allocation spikes | Batch geometry reads before writes, isolate hot values, or reuse frequently allocated buffers as indicated |
| Only the first interaction stalls | Compare cold and warm traces for decoding, initialization, or shader compilation | Prepare the needed resource before use without blocking unrelated work |
| Cost grows with object count | Separate CPU traversal and picking from draw submissions and uploads | Narrow candidates, batch compatible geometry, or update only changed data |
| Lower resolution helps | Hold CSS dimensions fixed and compare two render scales | If pixel work dominates, reduce effect resolution, samples, or overdraw before sacrificing type or hit targets |

Halving both dimensions quarters pixel count, not necessarily frame time. Keep final capture resolution explicit.

Verify rapid input, resize, and return from an inactive tab. For replay or export, avoid wall-clock-dependent quality changes: choose a fixed quality tier and repeat the same frames. If target hardware is unavailable, prescribe measurements and a fallback rather than promising a frame rate.
