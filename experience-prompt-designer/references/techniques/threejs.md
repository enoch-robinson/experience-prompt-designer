# Three.js scenes

Use a scene graph when perspective, occlusion, lighting, or spatial picking carries the idea. A screen-space warp alone may only need a textured quad. Check the project's renderer, installed Three.js version, and existing render loop before suggesting APIs or a framework wrapper.

## Compose the shot

Specify the object's pivot, framing at rest, and what moves relative to the camera. For a centered bounding sphere of radius `r` and a symmetric perspective camera, a starting fit distance is `r / sin(theta)`, where `theta` is the smaller horizontal or vertical half field of view in radians. Add framing margin and set clipping planes to cover the motion. Refit on aspect changes and update the projection matrix. Use an orthographic camera when exact relative sizes matter more than perspective.

## Make materials readable

For a metal dial, give a physically based material a contrasting environment to reflect. Turning a rotationally symmetric bevel with uniform material under fixed lighting leaves its highlight stationary. For a traveling glint, specify what breaks that symmetry: for example, map dial progress to the azimuth of a strip light reflected in the bevel, or rotate a nonuniform surface normal pattern with the dial. Compare two angles with the indicator hidden to isolate the effect. Tune highlight width with roughness before adding bloom. Check color texture decoding, lighting, tone mapping, and final output conversion if colors look washed out. Inspect the unprocessed frame first. Keep labels readable when reflections cross them.

## Interact and scale

- Convert viewport pointer coordinates relative to the canvas client rectangle to normalized device coordinates: `(2u - 1, 1 - 2v)` for top-left normalized `(u, v)`. Use `Raycaster` against interactive targets; transform hits into object-local space for attached effects. Check picking after resize and camera motion.
- For repeated meshes sharing geometry and material, consider `InstancedMesh`. Update changed transforms, flag instance buffers for upload, and keep bounds valid. Compare draw calls and frame time before and after; instancing will not fix expensive shading.
- Reuse resources across frames. On teardown stop owned updates, detach handlers, and dispose of owned geometries, materials, textures, and render targets without destroying shared assets. Provide a representative still or simpler interactive control if rendering fails.
