# Prompt craft: detail that makes the design buildable

Use detail to carry decisions from the brief to the implementation. Develop the defining view and its changes before expanding the rest of the prompt.

Write for the person implementing the design. Open with the deliverable, its defining idea, and the scope. Then pair each key visual or behavioral decision with the mechanism that produces it. For a complex brief, make the implementation path and acceptance checks easy to locate. For a single change, keep them beside the change. Follow the requested language and format.

Spend precision where a plausible implementation could look or behave wrong. Specify the adjustable parameter, a starting value or relative rule, and what to look for when tuning it. Preserve the user's imagery without making the builder interpret it as an algorithm.

- **Frame the view.** Start with what the viewer notices first, where it sits, and what supports it. Name the layers, alignments, spacing, or proportions that make the composition recognizable, then describe how typography, palette, material, and imagery reinforce it. Use exact values, project tokens, or relative rules for details that change the result. Identify material proposals as proposals; when a reference is incomplete, separate inferred choices from what it shows.

  Use these cues to invent details as well as resolve ambiguity. Give the most attention to what creates recognition, delight, trust, or fluency in this particular experience. Describe the visible result precisely enough that a builder can reproduce it.

  - **Type and numbers:** Define the relative scale and weight of titles, body text, and labels; specify line height, tracking, or tabular numerals when they affect wrapping, rhythm, or alignment.
  - **Light and material:** Name where light falls, which edges or surfaces it reveals, and where texture stops so that content stays readable.
  - **Spacing and alignment:** Identify the shared edge, baseline, gap, or inset that holds the composition together, and which relationship must survive when space is tight.
  - **Small components:** When a badge, status mark, icon, or tooltip carries meaning, specify what it shows, where it sits, and how it changes in the relevant state.

- **Put actual content in the frame.** Write the heading, main action, and representative labels or values where they appear. Use enough distinct examples to show hierarchy, formatting, and meaningful variation; keep values consistent across states. Give a secondary detail such as a badge, tooltip, or focus cue a concrete shape and role when it supports the experience. Add specificity to the requested experience rather than adding features.
- **Trace what changes.** Name what moves or stays fixed and how visible content is retained, replaced, or restored. When motion defines the result, give the direction and properties, duration or progress range, easing or following behavior, and key overlaps or holds. Use scroll progress or input-relative rules for user-driven motion when fixed durations would misrepresent it.
- **State the constraints that affect the build.** Make the deliverable and its boundaries explicit: for example, scripted pointer versus real input, sample versus persisted data, or live preview versus deterministic capture. Specify baseline behavior and what to inspect at the defining moments.

## Preserve intent through implementation

Lead with the experience the builder must protect. Place the details that give it character beside the moment they shape. Explain the reason for a choice when it helps the builder adapt it. Distinguish a required outcome from a suggested technique through wording rather than giving every instruction equal weight or adding mandatory priority headings.

For example: “Keep the selected passage and its extracted value visibly paired so the reader can verify the source. On wide screens, a fine connecting line can trace the pair. When the panes stack, repeat the same field label beside both and retain the selection. Check that the correspondence is clear without the line.” The relationship survives even if the drawing technique changes.

## From an impression to a mechanism

“Make the record button unfold like a soft capsule” gives a direction. “Use an animation library” still leaves the hard part open. For a simulated prototype, a proposed implementation could read:

> Keep one 56 px stop/start hit area anchored at the left of a 56 px high capsule. Expand the surface to the right, up to 248 px or the available width. Keep the end radius at 28 px. Reveal the timer and waveform through a clipping layer; do not stretch the glyphs. The button, focus ring, and accessible name belong to the control, outside the clip.
>
> Toggle simulated recording immediately. Drive the visible width and reveal from the same progress `p` in `[0, 1]`: `width = 56 + (expandedWidth - 56) * p` in CSS pixels. Try a 240 ms ease-out expansion. Reverse from the current progress on an early stop; derive elapsed time from the recording start, not animation completion. With reduced motion, switch straight to the requested state.
>
> Stop halfway through expansion. The timer must stop on input, the surface must close without first jumping to full width, and focus must stay on the same button. If digits appear squeezed, check the clip and text layers before tuning easing.

The numbers are proposals for this example. Carry over the connection between state, geometry, and a failure-revealing test, not the dimensions or effect.

## Beyond a correct but ordinary prompt

> Build a type specimen with a large word, a weight slider from 300 to 800, and a live numeric readout.

This is buildable. The opportunity is that changing weight can also change the word's width: if the text continually recenters, the reader has to chase the letter they are studying. Borrow the registration principle from print proofing. Here is how that observation can shape a prompt for the same feature set:

> Make the first letter the point of comparison. Set the sample word `Gauge` in a variable face with a verified continuous 300–800 weight range. Begin at 400. Let the word fill roughly three quarters of the available width at its widest setting. Reserve that space from the start so the type never shrinks to compensate for added weight.
>
> On a warm white field, set the black `G` against a small vermilion registration mark just outside its lower-left corner. Align the left end of the slider below with the type origin. Place the weight value at the right end in fixed-width digits; echo the mark's red in the slider thumb. Keep the supporting type at a constant weight so the eye has a stable reference.
>
> As the thumb moves, update the glyphs and number together, with no easing behind the hand. Hold the baseline and first glyph origin fixed. Let the changing width show at the free right edge. On release, leave the exact weight in place. At narrow widths size the sample for the widest setting again, not the current value. Sweep from 300 to 800 and back by pointer and keyboard: the mark, baseline, slider track, and readout position should stay still, and the final `e` should never clip.

The distinctive choice is what stays still. The mark, alignment, sizing rule, and interaction all help the viewer see the letterforms change. Borrow the way the details support one another, not the visual motif.

## From a suggested effect to a testable interaction

> I lose my place when I close a photo. Maybe zoom it back? It should feel like sliding a print back into its slot.

The goal is to keep the viewer oriented. The print metaphor describes the intended continuity; zoom is a suggestion. A prompt could say:

> Closing a photo should feel like sliding a print back into its slot. Return to the same gallery position with the source thumbnail visible and keyboard focus restored to it. Proposed motion: shrink the photo toward that thumbnail. With reduced motion, restore the same view and focus immediately. Open a photo several rows down and close it with Escape; verify that the next Tab continues from that thumbnail rather than the top of the gallery.

If the user explicitly requires the zoom, keep it as a requirement. If they only say “no zoom,” preserve that constraint without choosing another effect on their behalf.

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
