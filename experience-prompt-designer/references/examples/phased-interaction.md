# Phased interaction: a page takes shape

Starting request: “Write a prompt for a self-contained browser demo. A Deploy bar opens into five timed steps with a dotted page preview, then folds back. Let me cancel and try again.”

The page doubles as the progress display. One moving region identifies the current step; the finished image records the work. The challenge is to keep the scene, copy, and timer together without confusing a successful collapse with cancellation. The figures and extra timing choices below are staged design values.

## Example prompt

```text
Deliver a single HTML file that opens locally with CSS and vanilla JavaScript. Build a clickable deployment simulation, not a video or a live service. One horizontal bar grows into a workspace; a page takes shape inside it and becomes the thumbnail of the finished deployment. No network calls, sound, or external assets.

Resting frame
Centre the composition on a square, off-white stage with generous margins. Reserve headroom for the expanded panel. Use a white rounded surface with a fine border and faint shadow. Set the title in sans serif and identifiers, status lines, and times in readable grey monospace. Show “Add new hero section #482” above “business-hero-e81b04d” and a black Deploy pill at right. Keep the page and steps hidden.

Open on click
Turn Deploy into an outlined Cancel immediately. Keep the bottom edge and width fixed. Over a proposed 320 ms, ease the top edge upward and adjust the corner radius continuously. Reveal content inside the growing surface rather than fading between two cards. Keep the title and action in the bottom strip. Show “Deploying · 0:00” during opening. Start the 9.6 s clock when the workspace is open, so the first sweep is visible. Opening, the final hold, and collapse are outside that clock.

At left, draw a portrait page on pale grey from small, close-set but visibly separate dots: navigation, a large hero, three cards, body lines, and footer. At right, connect the five step rows with a fine vertical rule. Give waiting rows quiet grey dot squares. Each active row gets a moving blue dot square, dark title, process text, and elapsed time at right. On completion, freeze its duration, replace the square with a green check and leave the result text. Advance the blue line towards each successive row as work progresses.

Run one sequence
Derive the active row, line, preview, row duration and overall clock from the same elapsed time. Show whole elapsed seconds in the bottom strip and tenths in the rows. Where two process phrases are given, switch halfway through that step. Only the current preview region moves. Blue motion means work in progress; the completed hero can retain still blue dots as image content. Green indicates completed steps.

1. Install · 0.0–1.4 s (1.4 s). Sweep the navigation left to right. Show “resolving deps”, then “linking from cache”. Settle to “412 packages” and return the navigation to grey.
2. Build · 1.4–4.2 s (2.8 s). Spread dots in varying blue tones from the hero’s upper left, revealing a circular dotted graphic on the right. Show “compiling 38 routes”, then “optimizing images”. Settle to “182 kB” and keep the blue hero still.
3. Check · 4.2–6.0 s (1.8 s). Darken the three dotted card outlines. Pass one blue band across them from left to right in order. Show “lighthouse”, then “checking links”. Remove the band, retain the outlines and show “98 · 100 · 100”.
4. Upload · 6.0–7.4 s (1.4 s). Trace the body lines one after another, left to right, as if copying text. Show “copying to edge”, then leave still grey lines and “18 regions”.
5. Go live · 7.4–9.6 s (2.2 s). Light the footer dots, then sweep across the three cards once more. Show “shifting traffic”. As the sweep clears, leave the page still and settle to “100% on e81b04d”.

Two ways back
At 9.6 s show five checks, “Live · deployed in 9.6s” and a black “Visit ↗” button. Hold for a proposed 1.2 s. Ease the top edge down over 320 ms. As the rows clip away, shrink the preview into a thumbnail to the left of the title. Keep its blue hero recognizable throughout. Move the title and result into place without scaling the letters. Keep Visit usable; it opens the finished mock page locally, never an external deployment. Leave this successful bar visible. For repeat viewing, provide Replay outside the stage to restore the initial bar.

Cancel works during opening or execution. Stop the current run immediately, retract from the current geometry and restore the original identifier and Deploy button, without a thumbnail or success state. A new run starts at zero. Old callbacks must never advance a later run. Keep keyboard focus on the changing primary action; restore it to Deploy on reset. With reduced motion, switch layouts directly and indicate the current region with a static outline while retaining the steps, timing, and controls. At smaller sizes preserve readable labels, allowing the preview and steps to stack if necessary.

Check at normal speed and in intermediate frames
At 4.1 s the hero is still forming with Build active. At 4.3 s the hero is still blue but only Check and the card scan are active. Verify the five durations total 9.6 s and the result appears only after Go live. Inspect the bottom edge during opening and track the same preview through collapse. Cancel halfway through Build, start again, and check that the old completion time cannot finish the new run. Compare the cancelled bar with the successful one.
```

## What to carry over

Each beat names a region, action, text, and visible handoff. Checks on either side of a boundary catch drift that an end frame hides. Use this structure when a real control starts a staged sequence. Dots, fixed durations, the local Visit destination, and replay policy belong to this demo; real deployment success requires evidence from the service.
