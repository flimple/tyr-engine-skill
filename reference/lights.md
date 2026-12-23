### Lights, shadows and reflection probes

- **Lights** (entity components): Directional (up to 4; the first is also the sun in the sky), Point, Spot (spot
  angle = full cone), Area (rectangle of Size along the entity's right/up axes, emitting along its forward axis;
  physically based via linearly transformed cosines). Intensity 1 = a white surface facing the light at 1 m shows
  its own color; Range fades the light smoothly to zero. Point/spot/area lights are clustered (16x9x24 froxels), so
  hundreds of them stay cheap: 304 point lights at 1080p cost ~4.4 ms (whole frame, TAA on) on an RTX 4050 Laptop GPU.
- **Shadows**: the sun (first directional light with Shadows on) has 4 stable cascades up to Shadow Distance
  (Window > Lighting: distance, 1024/2048/4096 resolution, Softness). Penumbras are contact-hardening: sharp where
  an object touches the ground, softer further away. Point, spot and area lights with Shadows on share a 4096
  shadow atlas (64 tiles of 512px; a point light uses 6, spot and area 1), handed each frame to the visible lights
  nearest the camera, so lights don't leak through walls; the rest are lit without shadows (MCP `screenshot
  measure_gpu` reports the split). Area-light shadows soften with the emitter's size: a small panel casts crisp
  shadows, a large one wide soft penumbras, both sharp where the blocker touches. Entities with Cast Shadows off are skipped; transparent and glass don't cast.
  **Far shadows** (v0.1.47): `lighting shadow_far_distance=2000` (Window > Lighting > Sun Shadows > Far Distance;
  0 = off, the default) adds two cached shadow levels round the camera past the cascades (a quarter of the far distance, then
  all of it), so mountains, cliffs and buildings shade the landscape kilometres away. They are not redrawn every frame:
  a level is rebuilt only when the camera leaves an eighth of it, the sun turns ~0.5 deg or a static object moves, one level
  at a time and spread over 8 frames into a back buffer (the old one keeps shading meanwhile). Floaters, animated and skinned
  objects stay in the cascades only; objects under two of a level's texels are skipped. The cascades fade into the far
  levels, which fade out at the far distance. `screenshot measure_gpu` counts the rebuilds.
- **Reflection probes** (GameObject > Reflection Probe, or a component): a box (Size) whose surroundings are
  captured into a prefiltered cubemap. Inside the box, surfaces reflect it (box-projected, so walls line up) and
  take their ambient light from it: use one per room or interior, else metals indoors reflect only the sky. Probes
  bake when added, moved or resized; "Bake Now" (Inspector) re-captures after the room changed. Up to 8 per scene.
- **Quality**: specular anti-aliasing (no sparkling highlights), each MSAA sample tonemapped before averaging (clean
  edges against very bright light), alpha-to-coverage + mip-preserved alpha for Cutout materials (fences and foliage
  stay solid at a distance), glass refracts the scene behind it, dithered output (no banding).
