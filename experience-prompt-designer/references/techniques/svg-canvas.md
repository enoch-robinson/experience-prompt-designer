# SVG and Canvas 2D

Use SVG for a manageable set of individually styled shapes and Canvas for dense redraws. Keep meaningful data and interaction available outside a purely visual canvas. Choose from measured complexity, not a universal point-count threshold.

## Geometry with a visible relationship

- For a connector, convert both anchors into the SVG's coordinate system using the inverse screen transform. A cubic Bézier with handles parallel to the departure and arrival directions can leave labels cleanly. Recompute anchors on relevant layout changes, not on every paint. Check alignment after scrolling, zooming, and resizing.
- For a single continuous stroke, set `pathLength="1"`, `stroke-dasharray="1 1"`, and animate the unitless dash offset from `1` to `0`. No length measurement is needed. For a moving tip, cache `L = path.getTotalLength()` until geometry changes and use `path.getPointAtLength(p * L)` for progress `p` in `[0, 1]`. These methods still use actual user units. Check that the tip meets the trace halfway.
- If x represents elapsed time, clip at the time-mapped x instead. A constant path speed slows horizontal progress on steep sections. Position any marker by the same time mapping.
- For a waveform overview, draw each displayed column's sample minimum and maximum to preserve brief peaks. Update only changed buckets for live input. For repeated zooms on long recordings, consider cached multiresolution peaks if rescanning dominates. Use repeatable, labeled input for simulations.

## Drawing cost and sharpness

Keep layout and pointer coordinates in CSS pixels. For positive CSS dimensions, round each dimension times the render scale to get backing pixels. Assign `canvas.width` and `canvas.height` only when each differs: even a same-value assignment clears the bitmap and resets 2D state. After sizing, restore any reset drawing state and use `setTransform` with the actual backing-to-CSS ratios before redrawing from retained data. Refresh the transform even when fractional CSS sizes change the ratios but not the rounded dimensions.

Cache costly static artwork separately. Check repeated same-size notifications and actual resizes: selection, playback time, and sample identity must survive. With motion disabled, show the settled trace or an equivalent labeled view.
