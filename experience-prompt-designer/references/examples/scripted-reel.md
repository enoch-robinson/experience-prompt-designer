# What under-specified looks like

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
