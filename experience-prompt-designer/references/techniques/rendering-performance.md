# Rendering performance

Start with the moment the design must deliver. What would someone notice losing? Choose the relevant trade-off below, not a checklist. In a design prompt, stop once the intended result and how to protect it are clear. Reserve bottleneck diagnosis for a performance question.

## Protect the defining detail

- **First use:** If decoding or initialization could delay the first action, separate what must appear immediately from what can be prepared ahead of use. Compare the first interaction with a repeat; moving all preparation to the first press can simply move the stall.
- **Continuous input:** Shared input need not mean shared redraws. Keep the manipulated object current, reuse unchanged artwork, and update discrete cues only on their events. Preserve trajectory samples when the path itself matters.
- **Limited capacity:** Remove invisible work first. If needed, simplify a secondary detail and check the original composition and response on the target device. If reflections reveal a contour, preserve that cue even if the surroundings use a cheaper approximation. Respect fixed requirements; surface a real conflict instead of silently cutting an effect.

## Schedule only necessary work

Use the existing renderer's invalidation mechanism. Otherwise, for an on-demand canvas, let input, resize, asset readiness, and state changes request a frame only if none is pending. Clear the pending handle on entry, update from elapsed time, draw even the final settled state, and request another frame only while work remains. Coalesce pointer-following targets when only the latest position matters.

Pause unnecessary work while hidden or offscreen. Clear cancelled handles, reset the frame clock on resume, and request a fresh draw. Decide separately whether the task clock keeps advancing. For a static resting state, verify that frame requests stop and one new input wakes the renderer.

For repeated use, distinguish reset from disposal. On reset, cancel the previous run's callbacks and sounds while retaining reusable assets. On teardown, release resources the instance owns, leaving shared assets usable. Repeat the cycle after warm-up: check that active loops, listeners, or retained resources relevant to the effect stabilize rather than grow with each run. A single memory snapshot cannot establish a leak.

## Isolate the bottleneck

Treat suspected bottlenecks as hypotheses. Compare the same interaction on a representative device and viewport, separating input latency, frame pacing, and visual quality. Change one variable at a time:

| Symptom | Check first | If confirmed |
| --- | --- | --- |
| Input lags or frames stall | Trace long tasks, forced layout, component rerenders, and allocation spikes | Batch geometry reads before writes, isolate hot values, or reuse frequently allocated buffers as indicated |
| Only the first interaction stalls | Compare cold and warm traces for decoding, initialization, or shader compilation | Prepare the needed resource before use without blocking unrelated work |
| Cost grows with object count | Separate CPU traversal and picking from draw submissions and uploads | Narrow candidates, batch compatible geometry, or update only changed data |
| Lower resolution helps | Hold CSS dimensions fixed and compare two render scales | If pixel work dominates, reduce effect resolution, samples, or overdraw before sacrificing type or hit targets |

Halving both dimensions quarters pixel count, not necessarily frame time. Keep final capture resolution explicit.

Verify rapid input, resize, and return from an inactive tab. For replay or export, avoid wall-clock-dependent quality changes: choose a fixed quality tier and repeat the same frames. If target hardware is unavailable, prescribe measurements and a fallback rather than promising a frame rate.
