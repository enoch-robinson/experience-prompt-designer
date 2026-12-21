# Shader-driven surfaces

Describe the input textures, coordinate spaces, field, and final composition. Use a fragment shader for pixel sampling; if the silhouette must bend, change the coverage mask or deform sufficiently subdivided geometry too. A highlight alone does not change the outline.

## Example: a transparent film that dents locally

1. Sample a cheap procedural background directly at original and displaced coordinates. For expensive reusable imagery, compare a cached texture against recomputation and extra pass costs. Match crop and UVs with displacement off. A shader cannot directly sample arbitrary DOM pixels; keep text in a separate foreground layer.
2. For a local warp, use `q = pixel - pointer` in one pixel space, `k = 1 / (radius * radius)` for positive radius, and `h = exp(-dot(q, q) * k)`. An offset proportional to `q * h` needs no normal map. Smooth decorative input over elapsed time and decay strength on exit.
3. Bound offset magnitude (try 1% of the shorter displayed side), divide by displayed backdrop dimensions to obtain UV offsets, then apply the crop transform. Fade near texture bounds or supply overscan. Tune against visible features.
4. For a nearly front-facing rim, use distance to the silhouette. With signed distance `d` negative inside, coverage is `1.0 - smoothstep(-w, w, d)` for positive `w` in the same units. Where fragment derivatives are available, try `max(0.5 * fwidth(d), 1e-6)` for `w` and inspect edges at different scales. Perturb the boundary too if the outline should flex.
5. Check rest, rapid reversal, and exit. Background details should bend locally while text and distant pixels stay fixed. If the result looks like a moving sticker, inspect displacement and alignment separately. On failure retain readable text and a static film.

## When shading must follow the slope

Reuse one gradient for refraction and highlights. For the Gaussian above, `-2.0 * k * q * h` is its analytic gradient. For screen-space slopes, `vec2(dFdx(h), dFdy(h))` estimates change per framebuffer pixel, not per UV unit. Evaluate derivatives in uniform control flow. For an arbitrary field requiring explicit offsets, use central differences: sample both sides of each axis and divide each difference by twice its step. Budget four field evaluations; avoid repeating costly noise unnecessarily.

## History

For feedback effects, read the previous state and write the next into separate render targets, then swap. Define initialization, resize, and reset. Prefer a direct function of time for seekable effects that need no history.
