# Layered interaction: stay with the vehicle

Starting request: “Write a prompt for a dark fleet prototype. Let a dispatcher inspect a moving truck, diagnose a soft tyre, notify the driver, and see a reply without losing the map.”

The design decision is what survives each return. The truck is both the way into diagnosis and the place to leave evidence of a fault. Notifying the driver changes communication status, not tyre pressure. The routes, readings, controls, and timings below are proposed for this fictional prototype.

## Example prompt

```text
Build a clickable fleet dispatch prototype. Keep the map in view while the dispatcher moves from a trip to one physical part of its truck and back. All fleet data, motion, messages, and replies are local simulations. Use fictional drivers and generated assets; send nothing.

Start on the route
Inside a rounded charcoal window, draw a quiet street map with low-contrast roads, dark blue water, and small legible place names. Mark the travelled route in solid green and the remaining route in dashed green. Put a white overhead truck where they meet and use white-centred green rings for stops. A translucent route label reads “East Dock · 24 min left · ETA 10:24 · On time”. Keep the initial view free of instruments and permanent sidebars.

At top right, open the dark “● Live trips” control. Turn its chevron up and reveal a compact list beneath it. Show a truck with a driver portrait overlapping it, vehicle ID and name, then right-aligned arrival and remaining time. Use “V-482 · Alex Chen · 10:24 · 24 min” and “V-105 · Jo Bell · 10:12 · 12 min”. Give hover and keyboard focus a quiet but visible highlight. Selecting a row closes the list and updates the route, label, and detail together.

Follow the selected truck
Slide one card in through the right edge, clipped by the window. Show the vehicle ID, route, and a square close button. For V-482 use “West Yard › East Dock”, departure 09:24 and arrival 10:24. At the staged time of 10:00 the trip is 60% complete. For V-105 use “North Yard › Pier 2”, 09:42 to 10:12, also 60% complete. Keep this trip snapshot stable during inspection.

Follow the van from high behind. Headlights pick out the road, subdued red tail lamps belong to the vehicle, lane dashes slip backwards and an occasional car passes. At right, roll the speed gently around 52 MPH, move the thin green arc with the same reading, and brighten D in the vertical P / N / D / R stack. Reserve red interface warnings for actual faults.

Keep the trip footer intact: ON TIME, time remaining, a green route line with a tiny truck at 60%, and the two endpoint times. The card stays aligned at the top right. Its footer moves smoothly with the lower edge as the card grows; changing a reading never rebuilds the footer.

Inspect the vehicle
Make the rendered van the “Inspect vehicle” control with a hand cursor, focus outline, and keyboard activation. Grow the card in place and shift the same van into translucent wireframe. Open on Engine. Keep a Back control and show Engine, Fuel, Tyres below the model, with the selected tab on a lighter rounded surface.

With each selection, move the camera and component highlight together. Briefly scramble only the visible reading and status, then settle to the selected values. Announce only the settled text. A new selection supersedes any unfinished camera move or text reveal. Under the reading, use closely spaced thin ticks and one taller white marker, not a filled bar.

• Engine: look down diagonally onto the glowing green engine. Show 90 °C · Normal. On a 40–140 °C scale, light the normal band from 80 to 105 in green. Label Cold / Normal / Hot.
• Fuel: turn to the side and light the tank. Show 62% · 186 mi left. On a 0–100% scale, light ticks through 62%. Label Empty / Half / Full.
• Tyres: show the right side with a soft green halo around the rear wheel. On V-482 show 28 PSI and a red “↓ Rear right”. On the illustrative 20–50 PSI scale, mark 20–31 amber and 32–38 green. Put the white marker at 28, left of the 35 PSI target. Label Low / 35 PSI / High. V-105 reads 35 PSI · Normal, with a green normal band and no warning or driver action.

Notify without clearing the fault
Only the low reading expands a row beneath the ticks: Alex Chen, portrait, Driver, and Inform. One activation changes the button in place to a spinner and Informing, then after a simulated second to a green check and Informed. Prevent duplicates. Hold the acknowledgement briefly, then return to the driving view if the dispatcher is still on that diagnosis. Back returns immediately. Never pull the dispatcher away from a new selection.

Once informed, keep a soft red spot on the road beneath the right rear wheel. Returning to Tyres still shows 28 PSI and Informed. After the automatic return, slide a separate card in below the details: Alex’s portrait with a green check, “I’ll check it at the next safe stop.” and “Now”. Let it slide out after a few seconds. The reply is a separate staged event, not proof of repair.

Close slides the card out through the same edge, clears temporary notices, and restores focus to Live trips. Keep the selected route and per-vehicle notification status for this session. Closing or switching trucks suppresses pending automatic navigation and reply banners for the old view; a pending notification can finish only against its original truck.

On a narrow screen fit the card to the available width, keep the header and trip footer reachable, and let the middle scroll. With reduced motion, switch views directly, pause road motion and show stable readings. If the 3D scene is unavailable, use selectable illustrated views of the same parts; preserve diagnosis and messaging without claiming the illustrations demonstrate camera motion.

Check the path
Select V-482, switch quickly from Fuel to Tyres and confirm the wheel, 28 PSI marker, warning, and Alex’s action agree. Complete the notification and return: the trip stays at 60%, the red spot remains and reopening shows the unresolved reading. In a fresh run, close during Informing and select V-105 before the reply. No banner, warning, or delayed view change from V-482 may appear there. Verify the same path by keyboard.
```

## What to carry over

The footer stays attached to the card, not to a screen coordinate. The result belongs to a vehicle, not to whichever panel happens to be open. The second trip makes that distinction testable. Borrow those relationships, not the right-hand layout, diagnostic thresholds, color scheme, or simulated timing.
