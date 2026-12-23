### Fog, accessibility and GPU performance

- **Fog** (Window > Lighting > Fog, MCP `lighting fog=true ...`): volumetric height fog, densest at Base height and
  thinning above it, lit by the sky and by the sun through its shadow maps, so light shafts (god rays) form behind
  objects; Sun glow sets how strongly it brightens towards the sun. 32 jittered steps per pixel, dithered (no banding).
- **High Contrast mode** (accessibility, Window > Lighting > Accessibility, MCP `lighting high_contrast=true`, or
  `Lighting::SetHighContrast` from a game's options menu): entities with a Contrast Role (Inspector, `update_entity
  contrast_role`, `SetContrastRole`) render in flat role colors: player yellow, allies blue, enemies red, interactive
  light gray; children inherit their parent's role; everything else is dimmed to gray.
- **Direct3D 12**: the GPU's capabilities (DXR tier, mesh shaders, VRS, shader model) are logged at startup and
  shown in Window > Lighting and MCP `lighting` (`d3d12`).
- **GPU**: the editor and games pick the high-performance GPU on laptops. `screenshot measure_gpu=N` times N frames
  of the whole GPU frame (median, p95, min, max) and lists the lights: visible, shadowed, atlas tiles, dropped by the
  shadow atlas, cluster overflows; `measure_motion=orbit|lights` moves the camera or the local lights during the run.
  The shadow atlas holds 64 tiles (a point light takes 6): the nearest shadow-casting lights get them, the rest are
  lit without shadows. Window > Lighting shows the Scene/Game view GPU time.
- **Occlusion culling** (v0.1.90, on by default; `lighting occlusion_culling=0` or `Lighting::SetPost("occlusion_culling", 0)`
  turns it off): the player camera keeps a grid of the farthest depth it drew (8x8 px cells, read back without stalling)
  and the next frames skip whatever that grid hides: entities by their box, and big static meshes (1024+ triangles, 3 m+)
  by spatial chunks of their triangles (also frustum culled in shadow passes). A water body the player has not seen for
  3 frames (an occlusion query on its depth pass) stops simulating (FFT, wakes, local shore, spray, mist, fluid box) and
  is still drawn, so it never pops back. It culls for the player camera only: the Scene view in Play has a **Player
  culling** toggle (and `screenshot player_culling=true` for scene / orbit views) that leaves out what the player
  camera skips, to check it from outside (keep the Game view drawing beside it: a grid older than 5 s turns it off).
  `get_editor_state` reports `culling` (boxes tested / hidden, `water_off`, grid size and age, `off_reason`: 0 culling,
  2 view without it, 3 setting off, 4 no grid yet, 5 another scene's, 6 grid too old, 7 the camera moved or turned
  since; `check_view` = the last outside view) and `cpu_ms` (per system: average and peak ms of the last ~2 s: frame,
  render, present, scripts, physics with physics.sync / .jolt / .terrain, cloth, floaters, ...).
