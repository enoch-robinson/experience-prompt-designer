# Shader-driven surfaces

Describe the input textures, coordinate spaces, field, and final composition. Use a fragment shader for pixel sampling; if the silhouette must bend, change the coverage mask or deform sufficiently subdivided geometry too. A highlight alone does not change the outline.

## Example: a transparent film that dents locally

1. Render a controlled backdrop texture with the same crop and UV mapping inside and outside the film. Keep foreground text in a separate DOM layer. Arbitrary DOM pixels are not directly available to a shader. Verify the two backgrounds align with displacement disabled.
2. Form a continuous height field from broad, low-frequency variation plus a localized pointer influence. Smooth the input over elapsed time and decay the influence on exit. Use consistent aspect-correct coordinates. Add finer noise only if needed; static noise should not regenerate every frame.
3. Approximate the gradient by sampling height on both sides of each axis and dividing each difference by twice the step in that axis. For a screen-space refraction approximation, scale the gradient into a bounded pixel offset and divide by the displayed backdrop size to obtain a UV offset before applying the crop transform. Start with a maximum around 1% of the shorter display dimension; tune against visible features. Fade distortion near texture bounds or supply overscan to prevent stretched borders.
4. Derive highlight normals from the same gradient. For a visible rim on a nearly front-facing plane, use distance to the silhouette rather than viewing angle alone. With signed distance `d` negative inside, coverage can be `1 - smoothstep(-w, w, d)` for positive edge width `w` in the same units. Perturb the boundary with the same input if the outline should flex.
5. Check the resting frame, a quick reversal, and exit. Background details should bend locally while text and distant pixels stay fixed. If the result looks like a moving sticker, inspect the displacement field and texture alignment separately. Reduce noise layers or pass resolution before sacrificing the primary deformation. On failure, retain composition and readable text with a static film.

For feedback effects, read the previous state and write the next into separate render targets, then swap. Define initialization, resize, and reset. Prefer a direct function of time for seekable effects that need no history.
