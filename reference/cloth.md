### Cloth, ropes and cables (v0.1.70)

Real-time cloth (flags, banners, curtains, tarps, capes, clothing on skinned characters) and ropes, cables, chains and rods. The
solver is XPBD (`src/physics/ClothSolver.*`, no Jolt needed): many short substeps of one iteration each, constraints in colour
groups, physical compliance values (m/N; 0 = rigid). It runs in `Scene::Update` after animation and before drawing, on worker threads
(one job per cloth), and writes the simulated surface into a per-instance mesh the slot draws instead of its own.
Substeps have one fixed length and constraints one fixed order (v0.2.34): a still sheet or rope stands still at any frame rate and falls
asleep; time left over after the last whole substep waits for the next frame, and the drawing runs ahead by it.
- **Cloth component** (Inspector > Add Component > Cloth: cotton with the top edge pinned; MCP `cloth action=create kind=flag` or
  `update_entity cloth={...}`; saved as `"cloth"`): simulates one mesh slot. The simulation mesh is the slot's mesh welded, or decimated
  to `resolution` triangles, and drives the drawn mesh (bound per vertex; normals turn with the surface). On a skinned or moving mesh
  every particle's animated pose is its target. Material (presets silk, cotton, denim, leather, canvas, flag, rubber): stretch with
  warp / weft scales, shear, bend (distance or dihedral model), tethers (long-range limits against stretching), density, mass ratio
  clamp, `damping` (air), `inner_damping` (friction inside the cloth, m²/s, default 0.08, stronger in wind: ripples die out, 0 whips),
  aerodynamic drag and lift, thickness, friction, gravity scale, inertia scales (how much of the
  entity's own motion the cloth feels), max speed, self-collision.
- **Paint** (strokes in the mesh's own unscaled space, later strokes win): channels `max_distance` (0 pins a particle to its pose,
  larger lets it swing that far), `stretch`, `bend`, `mass`, `backstop` (a sphere behind the skin the cloth can't pass) and
  `self_collision`; regions all, sphere, box, above / below a height, border (open edges), top (the highest band along an axis).
- **Colliders**: sphere, capsule, box, plane and signed-distance field (from a mesh; High and Ultra) tied to the cloth's entity, a bone
  or another entity, moved with their pose over each frame. What is nearby collides by itself (`bodies`): Rigid Body components and,
  since v0.1.73, modeled meshes by their own triangles (static scenery, mesh and convex bodies; not terrain, water, skinned meshes or
  other cloth; up to 24 meshes per cloth; no Jolt needed; a mesh edit is felt at once). `world` adds sphere casts against the Jolt world
  (Jolt on, Medium and up; each particle keeps the surface it lies on, and moves with it); `layers` lets a cloth lie on other cloths.
- **Rope component** (Add Component > Rope; MCP `cloth action=create kind=rope|cable|chain|rod`; saved as `"rope"`): a 1D chain from
  this entity (or `start`) to `end` or `end_point`, or hanging loose (`end_free`). Kinds: rope, cable and chain (chain of particles),
  rod (Cosserat rod: bending and twist, for cables that keep their shape). Draws into its first mesh slot as a tube or chain links.
  `two_way` ropes pull the dynamic rigid bodies they are tied to (Jolt on, in Play), by the body's real mass in Jolt (v0.1.73),
  held inside each Jolt step (v0.2.34, `PhysicsSetLine`), so a load hangs still. Scripts winch them (`Rope::SetLength`).
- **Quality and cost** (`environment.cloth`, MCP `cloth action=settings`, scripts `Cloth::SetQuality(0..3)`): `quality` low (procedural sway, no solver) / medium (4
  substeps per 1/60 s) / high (8) / ultra (16, self-collision); `editor_preview` (simulate outside Play), `rate`, `lod_distance` (beyond
  it cloth blends to its pose and stops), `cull_distance`, `max_instances` (the nearest run), `teleport_distance` (a jump that far resets
  to the pose instead of flying after it), wind (`wind_scale`, `gust`, `turbulence`: the scene's wind with noise; cloth feels `wind_scale` 0.5 of it, so the default 10 m/s blows a
  cotton curtain well out of the vertical: lower the component's own `wind` indoors), `solver` xpbd|pbd.
  Cloth not drawn last frame steps at a quarter rate; still cloth sleeps until a collider near it moves.
- **Checks and debugging**: `cloth action=validate` (errors and warnings: nothing pinned, pieces with no pin, masses raised to keep the mass ratio, a rope shorter than the gap between its ends), `stats`,
  `debug_view` (particles, constraints by kind, strain, colliders, max distance; drawn over the Scene view), `particles`, `simulate`.
- **Drawn as simulated everywhere** (v0.1.73): shadows, the depth prepass, probes, ray-traced reflections and shadows (its BLAS
  is refitted each frame it moves), motion vectors (per vertex from last frame's positions: motion blur, TAA, DLSS), picking and
  bounds. Far cached sun shadows leave cloth out (it moves). Jolt's automatic static colliders leave simulated slots out, so cloth
  and ropes never block anything with their rest shape (the player walks through a curtain).
- Scripts read particles one frame late (they run before `Scene::Update`). A sheet is single-sided: `set_material cull=off` shows
  its back. Artifact: `physics.cloth`.
