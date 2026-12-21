# SVG and Canvas 2D

Use SVG for a manageable set of individually styled shapes and Canvas for dense redraws. Keep meaningful data and interaction available outside a purely visual canvas. Choose from measured complexity, not a universal point-count threshold.

## Geometry with a visible relationship

- For a connector, convert both anchors into the SVG's coordinate system using the inverse screen transform. A cubic Bézier with handles parallel to the departure and arrival directions can leave labels cleanly. Recompute anchors on relevant layout changes, not on every paint. Check alignment after scrolling, zooming, and resizing.
- For a trace, derive `L` from the path length and use dash array `L L` and offset `L * (1 - p)` for progress `p` from 0 to 1. Put a leading marker at path distance `p * L`. If the horizontal axis represents elapsed time, reveal by clipping at the time-mapped x position instead: arc length accelerates through flat sections and slows on steep ones relative to x.
- For a waveform overview, bucket samples by displayed column and draw each bucket's minimum and maximum about the same baseline. This preserves brief peaks that averaging hides. For a simulated trace use repeatable input and identify it as staged.

## Drawing cost and sharpness

Size the canvas in CSS pixels and its backing store in rounded CSS dimensions times the chosen render scale. After resizing, restore the drawing transform using the actual backing-to-CSS ratios; keep pointer coordinates in CSS pixels. Cache static artwork separately when redrawing it is expensive. Resizing must preserve selection, playback time, and sample identity. With animation disabled, render the meaningful settled trace or an equivalent labeled view.
