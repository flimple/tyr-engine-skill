### Particles, VFX and decals (v0.1.91)

GPU particles and projected decals (`src/scene/Vfx.*`, `src/render/VfxRender.inl`, the editor in `src/editor/VfxEditor.cpp`;
research: `docs/specs/Particles, VFX and Decals Feature Research.pdf`).
- **Effects** (`.tvfx`, JSON, usually `Assets/VFX/`, or `"preset:<name>"`): `name`, `duration`, `loop` and `emitters`, each with
  the modules spawn (`rate`, `max_particles`, `delay`, `duration`, `bursts` [{time, count, cycles, interval}]), shape (its place `offset`; `point`,
  `sphere`, `box`, `cone`, `disc`, `ring`; `radius`, `angle`, `size`, `surface`), initial ranges (`lifetime`, `speed`, `size`,
  `rotation`, `spin`, `color`, `direction`, `spread`, `inherit_velocity`), forces (`gravity`, `drag`, `wind`, `turbulence`,
  `turbulence_scale`, `orbit`, `attract`, `attract_point`), collision (`depth`: against the depth buffer, `plane`
  with `plane_height`, or none; `bounce`, `friction`, `kill_on_collide`), over life (`size_over_life`, `speed_over_life`
  curves, `color_over_life` gradient) and render (`texture` (built-in or a project texture), flip-book `cols` / `rows` / `fps` /
  `frame_blend`, `blend` alpha | additive | premultiplied, `align` camera | velocity (+ `stretch`) | horizontal, `softness`
  (soft particles), `camera_fade`, `lit`, `emissive`, `cast_shadows`, `motion_vectors`, `sort`, `world_space`,
  `cull_distance`). Presets: campfire, torch, smoke, sparks, explosion, dust, magic, rain_splash, snow, leaves, mist,
  muzzle_flash. A file that changes on disk reloads in the editor and every instance follows.
- **The VFX Editor tab** (Window > VFX Editor, double-click a `.tvfx`, or Edit Effect on a VFX Emitter): New (empty or from a
  preset), Open, Save / Save As, undo / redo, Play Here (at the scene view's pivot, optionally repeating), Use On Selected; the
  emitter list (add from scratch or from a preset's emitter, duplicate, move, remove) and one section per module with curve and
  gradient editors. Edits preview live on every emitter that uses the effect, before saving. Ctrl+Z / Ctrl+Y / Ctrl+S.
- **VFX Emitter component** (`vfx_emitter`; Create > Effects, Inspector > Add Component; MCP `update_entity vfx_emitter={...}`,
  null removes; keys `effect`, `enabled`, `play_on_start`, `time_scale`, `size_scale`, `rate_scale`, `tint` [r,g,b,a]): plays
  the effect at the entity and follows it. Inspector: Restart, Stop, Burst and the live count.
- **Decal component** (`decal`; Create > Effects > Decal; keys `size` [x,y,z] m, `color` (`builtin:scorch|bullet_hole|blood|
  crack|puddle|footprint|dirt|paint` or a project texture), `normal`, `tint`, `normal_strength`, `roughness` / `metallic` (-1
  keeps the surface's), `emissive`, `angle_fade` deg, `edge_fade`, `priority`, `dynamic`): projects down the box's local -Y onto
  every opaque lit surface inside it, in the mesh shader itself (clustered like lights), so decals are lit with the surface and show in
  every pass that shades meshes (reflection probes, SSR). Static meshes only unless `dynamic`. The scene view draws its box
  and projection line.
- **Gameplay effects**: `Vfx::Spawn` plays a one-shot effect that removes itself when done; `Decal::Spawn` stamps a transient
  decal that fades over its last `fade` seconds, within the quality's decal budget (the oldest go first).
- **In every pass**: soft particles against depth, lit by sky and sun (Low unshadowed, Medium the sun's shadow, High / Ultra also
  clustered local lights), sorted with the scene's other transparent items, writing velocity for motion blur and TAA, and casting sun
  shadows from Medium up (smoke darkens what is under it). On High and Ultra, alpha emitters of up to 4096 particles are sorted back to front on the GPU.
- **Quality** (`environment.vfx`, Lighting > Environment > VFX, MCP `vfx action=settings`, scripts `Vfx::SetQuality`): `quality`
  low | medium | high (default) | ultra (pool 16k / 64k / 128k / 256k particles; decal budget 64 / 128 / 256 / 512),
  `particles`, `decals`, `editor_preview` (effects play outside Play), `sim_distance` m. Wind comes from the artifact link
  `vfx.particles` / `wind`, else the environment's wind.
- **Builds** pack every `.tvfx` and the textures effects and decals use. Artifacts: `vfx.particles`, `vfx.decals`.
