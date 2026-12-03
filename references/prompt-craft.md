# Prompt craft: detail that makes the design buildable

Use detail to carry decisions from the brief to the implementation. Develop the defining view and its changes before expanding the rest of the prompt.

Consider a compact narrative when one defining view or a short sequence carries the experience. Establish the atmosphere through the focal object and its surroundings, then place the actual labels, values, and controls where they appear. Follow the user's action or the next scripted beat through its visible changes and settled state. Close with the implementation constraints and observable checks needed to preserve the result.

Use short connected paragraphs when they help the reader. Use sections instead when several workflows, failure paths, or technical contracts need to be easy to find. Follow the requested language and format; compactness is not a word limit or a reason to omit a material state.

- **Frame the view.** Start with what the viewer notices first, where it sits, and what supports it. Name the layers, alignments, spacing, or proportions that make the composition recognizable, then describe how typography, palette, material, and imagery reinforce it. Use exact values, project tokens, or relative rules for details that change the result. Identify material proposals as proposals; when a reference is incomplete, separate inferred choices from what it shows.

  For the defining view, use these cues selectively. Specify a detail when two plausible interpretations would materially change the hierarchy, legibility, or character of the result.

  - **Type and numbers:** Define the relative scale and weight of titles, body text, and labels; specify line height, tracking, or tabular numerals when they affect wrapping, rhythm, or alignment.
  - **Light and material:** Name where light falls, which edges or surfaces it reveals, and where texture stops so that content stays readable.
  - **Spacing and alignment:** Identify the shared edge, baseline, gap, or inset that holds the composition together, and which relationship must survive when space is tight.
  - **Small components:** When a badge, status mark, icon, or tooltip carries meaning, specify what it shows, where it sits, and how it changes in the relevant state.

- **Put actual content in the frame.** Write the heading, main action, and representative labels or values where they appear. Use enough distinct examples to show hierarchy, formatting, and meaningful variation; keep values consistent across states. Give a secondary detail such as a badge, tooltip, or focus cue a concrete shape and role when it supports the experience. Add specificity to the requested experience rather than adding features.
- **Trace what changes.** Name what moves or stays fixed and how visible content is retained, replaced, or restored. When motion defines the result, give the direction and properties, duration or progress range, easing or following behavior, and key overlaps or holds. Use scroll progress or input-relative rules for user-driven motion when fixed durations would misrepresent it.
- **State the constraints that affect the build.** Make the deliverable and its boundaries explicit: for example, scripted pointer versus real input, sample versus persisted data, or live preview versus deterministic capture. Specify baseline behavior and what to inspect at the defining moments. Leave interchangeable implementation choices open unless one affects the intended experience or a confirmed constraint.

## What under-specified looks like

Compare this vague brief with the calibration example below:

> Create a reel for a tide archive. Show two stations. The user selects one and a chart appears with readings.

It names the deliverable but leaves the frame, visual hierarchy, timing, data, capture contract, and reduced-motion outcome unspecified. A builder could produce dozens of different results without deviating from it. The calibration example below shows the same scene resolved to the detail needed to build once and check the result.

## Calibration example: a scripted tide-archive reel

This example shows the density of decisions for one view. Its dimensions, palette, motion, and recording contract are specific to this fictional brief.

> Create a 6-second browser reel for a fictional tide archive. Use a 1440 × 900 master frame and scale it proportionally in preview. On an ink-blue background (`#14232D`), center a 680 × 440 px cream chart case (`#F2E9D9`) with a recessed, ruled interior. Align `TIDE REGISTER` and `OCT 18 · FIELD RECORD` along its top edge. Give the title a compact serif; set dates, station codes, and measurements in a monospace face. Inside, stack two 48 px slips labeled `NORTH PIER · NP-03` and `BREAKWATER · BW-07`. A rust-colored notch and the word `SELECTED` mark North Pier, with `HIGH WATER · 1.84 m` visible on its slip.
>
> Hold that frame until 1.2 s. A scripted pointer selects Breakwater; switch the notch and `SELECTED` label on contact. Unfold a 160 px graph bay below the Breakwater heading, keeping the case and both station headings fixed. Use a 320 ms ease-out reveal; start tracing the graph from left to right 100 ms into the reveal and finish the trace 400 ms later. Plot three staged readings: 1.72 m at 15:30, 2.16 m at 16:42, and 1.93 m at 18:00. Once the trace completes, label the peak `16:42 · 2.16 m`. Hold the result until 4.6 s. Then the pointer selects North Pier again; restore its notch and reading immediately, and close the graph bay over 240 ms while clipping its contents to the shrinking area. End on the opening frame.
>
> Use HTML for type and SVG for the graph. The pointer and station data are staged; only playback controls are interactive. Place a labeled Play/Pause button outside the capture frame and derive animated state from one timeline. Once fonts are ready, `window.__render(t)` pauses playback and draws the requested time in seconds without relying on previous frames. Inspect the opening, peak, and reset frames, then seek back to the peak and confirm it matches. With reduced motion, open on the readable Breakwater peak without autoplay.
