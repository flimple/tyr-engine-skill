### Terrain (batch 7)

A terrain is a component (Create > Terrain, Inspector > Add Component > Terrain, MCP `create_entity kind=Terrain` then
`update_entity terrain={...}`, or `evoke terrain.procedural` with a preset: default, mountains, hills, desert, alpine,
flat). It is the spec's hybrid: a **heightmap surface** (cheap, streamed in 64-sample tiles with distance LODs and
skirts) plus a **density layer** (a signed distance per voxel, in 32^3-voxel chunks) under it for caves, overhangs and
digging. Tiles near the camera that hold caves, digs or authored cave work are meshed from the density layer
(marching tetrahedra: watertight, and their border meets the heightmap tiles exactly). A terrain is square (`size` m),
centred on its entity and world-aligned (rotation / scale stay 0 / 1); one sample and one voxel every `cell` m
(0.25..8; 1 m: 1025 x 1025 samples for 1 km). Its meshes are ordinary meshes in the entity's slots (runtime only, never
saved), so shadows, ray tracing, picking, the water's shore field and every view see it; each view picks its own LODs.

- **Generation** (a pure function of `seed` and the settings, spec 3): macro layer (continents and mountain ranges,
  `macro_scale` m, `height` m), regional layer (`regional_scale`: ridged mountains `ridged` 1 .. billowed hills 0,
  weight `regional`), `landform` (v0.1.21: `rolling` default; `alpine` sharp peaks, see **Peaks** below; `canyon` a table land cut
  by a branching canyon tree with banded walls, the big rivers opening wide (a water body at their level makes reservoirs);
  `monoliths` hill country with a few great domed rocks (bulging walls, scree aprons); `fjord` a high scoured plateau cut
  by a connected net of sheer-walled troughs whose floors sink under the water body toward the coast; `valley` a high
  massif with broad U valleys whose floors stay dry above the water (fields, a village); evocation presets glacial / canyon /
  monoliths / fjord / valley), domain `warp`, an optional coast (`edge_falloff` m: the border slopes down to `edge_height`), then **erosion** - landscape evolution (iterated stream-power incision along the drainage tree + hillslope diffusion: branching valleys and spurs) + hydraulic droplets for fine rills (`erosion`
  0..3) and thermal slides past the `talus` angle (`thermal` 0..3) - then **rock structure** (v0.1.21, every landform): steep
  faces and sparse outcrops get tilted, warped beds of uneven thickness (hard beds make ledges, soft ones stay sloped;
  canyons flat-lying and thick) split by joints into blocks a little proud or sunk (v0.1.24: each block a tilted slab, a finer
  5 m joint family inside fracture clusters with quiet faces between them, no cracks on crests; `structure` 0..2 scales it,
  0 = off) - then **detail** (`detail`, `detail_scale` m) on steep
  ground only, then **splines**: roads flatten the ground to their points' height, rivers carve a bed `depth` m under
  their points, **trails** (v0.1.24) are routed at bake from the first point to the last through the others no steeper than `grade`
  degrees (switchbacks up steep ground, water avoided) and cut / filled as a walkable bench (`splines [{kind road|river|trail, points
  [[x,y,z]...] world, width, depth, falloff, grade}]`; trails keep a route open whatever the seed: protected corridors). An artist's coarse
  height map (`sketch` image, white = `sketch_height` m) replaces the macro layer and the procedural pass erodes and
  details it (spec 3.4). The result is baked once per settings on a background thread (1-3 s for 1 km at 1 m) and cached
  in `Intermediate/Terrain/<hash>.tbake`; game builds bake it at build time and ship it, so games never run erosion.
  `caves` 0..1 (0 = landscape only): generated cave systems in the density layer (v0.1.20) - an entrance tunnel from a
  hillside, 2-6 irregular chambers with flat walkable floors linked by tunnels under ~35 deg (a spanning tree + a loop:
  every space reachable, the entrance is the way back), stalactites, stalagmites and columns, skylight shafts where the
  rock is thin, basins for pools (`terrain_query caves=true` lists entrances, chambers, pools, skylights and checks that
  every chamber is reachable through the final density - digs included; put a water body at a pool's level to fill it; every
  system has one). Light in caves: sky light from above where the rock is thin, and daylight in through the mouth fading with
  the distance down the passage (v0.1.25); the sun lights what it reaches through the openings.
- **Peaks** (v0.2.5, landform `alpine`; one call: `update_entity terrain={landform:"alpine"}` or `evoke terrain.procedural` preset
  mountains | alpine | glacial): the macro shape only says where the ground is pushed up and about how high; rivers cut into it
  (stream power along the drainage, coarse to fine) and no slope stands steeper than its rock holds, so summits are points, ridges
  aretes with teeth, faces have buttresses and couloirs. `height` is a ceiling: the summits reach what their footprint can carry at
  50-65 deg (~500-600 m on a 2 km island), so ask for more room (`size`, `regional_scale`) to get higher ones. Snow needs cold:
  `temperature` 0 or less puts it in the couloirs and on the shoulders. **From a picture:** draw a small grey `sketch` (128 px is
  enough: bright blobs where the summits stand, dark valleys), `terrain={landform:"alpine", sketch:"Assets/..png", sketch_height:700,
  temperature:-1}`; the peaks come up where the blobs are. `peaks` 0..1 (default 1) mixes in the rounded shape of versions before; a
  scene saved without the field loads with 0 and looks as it did, a tool call that sets `landform` without `peaks` sets it to 1.
- **Biomes and masks** (spec 3.3 / 4): from the same fields - slope, curvature, drainage flow, altitude, `moisture`,
  `temperature` (C at height 0, 6.5 C colder per km) and the water body over the terrain (beaches near its level; one under 5 % of the terrain's area, a pond, sets none):
  beach, grassland, forest, mountain, alpine, desert, wetland, blended smoothly (an artist's `biome_sketch` image paints
  biomes by colour: beach #EED98C, grassland #8CCC4D, forest #1A7326, mountain #80736B, alpine white, desert #F29940,
  wetland #40738C; alpha = strength). They give each sample's material layer weights (rock / grass / dirt / sand),
  permanent snow (alpine) and drainage wetness.
- **Texturing** (spec 4): four layers (`layers [{name rock|grass|dirt|sand, albedo, normal (image paths; "" = the built-in
  procedural texture), tiling m, tint, roughness}]`) blended by their texture heights (rock pokes through grass; height
  = the albedo's alpha, or its brightness for images without one), triplanar on steep faces only (`quality` medium and
  up), a macro variation against tiling, wet drainage lines and a wet band above the water level, permanent snow; the
  scene's rain wetness, puddles and snow cover apply as on any surface. Dug faces take their material from depth (soil,
  then rock below ~3 m) and their own slope (spec 5.2).
- **Digging and sculpting** (spec 5): `terrain_edit edits=[{op, center, radius, to (capsule), half_size (box), strength,
  target (flatten height; default: the centre's y), layer, roughness}]` / Inspector > Terrain > Brush (hold the left mouse button in the Scene panel; Ctrl+click picks the
  flatten height). Density ops `dig`, `fill`, `smooth`, `flatten` (holes, tunnels, caves, overhangs, ramps); heightmap
  ops `raise`, `lower`, `flatten`, `smooth_height`, `paint` (a layer) edit the **authored layers**. `roughness` 0..1 (v0.1.21)
  breaks a dig's or fill's surface into irregular rock (up to 0.35 x radius, 2.5 m at most) instead of a smooth bore; the
  terrain's `dig_roughness` is the default for edits that give none and for script digs (`Terrain::Set("dig_roughness", v)`). Only the touched chunks
  / tiles remesh, on worker threads, at most `remesh_per_frame` meshes uploaded a frame (a big blast spreads over
  frames); the old mesh stays until its replacement is ready. Outside Play edits are authored (saved with the scene
  into `Assets/Terrain/<name>.tterrain`, `terrain.data`; part of the game); in Play and games they are the player's digs
  (games: raise / lower / flatten / smooth act on the density layer; paint is editor-only). Authored edits are transactions
  (v0.1.24): every edit of a `terrain_edit` call is checked before any is applied (a bad one changes nothing), the call is one undo step
  ("Terrain edit #N", returned as `transaction` with the affected `bounds` and the height `change`), a brush stroke in the Scene view is one
  step, `reset_all` is undoable; `preview=true` applies, measures and takes the edits back (nothing stays).
- **Landform stamps** (spec 16, v0.1.24, authored): `terrain_edit edits=[{op: "stamp", stamp: peak | ridge | saddle | massif | terrace |
  valley, center, to (ridge / saddle / valley axis), radius (half the footprint), strength (height or depth, m), steps (terrace)}]`:
  a pointed summit with spurs and a crest along an axis (both eroded like the alpine landform since v0.2.5; the summit stands on `center`), a col lowering a crest line, a broad high block, the ground stepped into level
  benches, a U trough deepening toward `to`. Added to the authored height layer (saved with the scene, undoable, previewable);
  erosion is not re-run over them. Editor: Inspector > Terrain > Brush = Stamp (landform, axis length / heading, steps), one per click.
  **Detail features** (v0.1.25): `shelf` (a walkable bench along `center` -> `to` at that line's height: cut where the ground is
  above, filled up to `strength` m where below; `radius` = half its width), `talus` (a scree apron rising `strength` m toward the
  `center` -> `to` cliff foot, only raising), `boulders` (`steps` rocks up to `strength` m across (<= 30) within `radius`, half
  buried, built in the density layer: real rock, overhangs, walk-around). Fills built up over the ground are rock-coloured.
- **Terrain surface** (v0.1.43, terrain update; `update_entity terrain={...}`, Inspector > Terrain): `anti_tiling` off | hex | voronoi
  (default hex: each layer is read several times with random rotations and offsets blended across a triangle grid or voronoi cells,
  so no grid repeats; normals rotate with their sample), `tile_contrast` 0..1 (sharper blends keep the texture's contrast),
  `projection` planar | biplanar | triplanar (steep faces; biplanar = the two strongest of the three, 2 samples), `far_scale`
  (distance blend by the texel footprint: far away each layer repeats this many times wider across a noisy band, one scale outside
  the band; 1 = off; default 4), `macro_variation` 0..1 (brightness patches over tens of metres), `beyond` off | auto | land, `beyond_relief` 0..3, `beyond_mountains`, `beyond_water`, `beyond_woods`, `beyond_mist` 0..1 and `beyond_seed` (the land from the border to the horizon: **To the horizon** under Sky), `surface_detail` 0..1 (v0.1.86, default 1: layers over every
  texture - rock is read again ~6x wider and ~4x finer, with dark crevices, moss on damp upward faces and muted lichen; dirt gets
  gravel, grass ground straw and soil), `turf` 0..1 (default 0.6: grass and soil on the ledges and gentler slopes of mountain /
  alpine ground, so the grass blades grow there too; 0 = bare rock), `parallax_depth` m (relief of the
  two strongest layers within ~22 m on ground under ~40 deg, default 0.06; 0 = off; `lighting surface_quality=low` turns it off).
- **Trail map** (v0.1.44, spec E 7): prints pressed into soft ground round the camera (a 64 m window of 3 cm texels that
  follows it): dirt, sand and snow take them fully, grass less, rock not at all. The print's slope bends the lighting, its floor is
  compacted (darker; snow greyer), the displaced rim stands up. Characters moved by `Character::Move` leave footprints by
  themselves (left / right every stride); scripts press anything else with `Terrain::Imprint(from, to, radius, depth)` (a wheel:
  last frame's contact to this one; `Imprint(at, radius, depth)` = one print; API v27); MCP `terrain_edit action=imprint
  points=[[x,y,z], ...] radius= depth=`. `update_entity terrain={trail_depth: m (deepest print, 0 = off, default 0.1),
  trail_recovery: s (until a print fills back in, 0 = stays; default 240)}`, Inspector > Terrain > Trail Depth / Recovery,
  `Terrain::Set("trail_depth", v)`. Prints are shading, not geometry (deep ruts: dig the density layer); outside the window
  they are gone.
- **Terrain overlays** (v0.1.25, `lighting debug_view=terrain_slope | terrain_contours | terrain_drainage`, Window > Lighting >
  Debug): slope on clay (green walkable .. red over 45 deg, the character controller's limit), contour lines every 5 m (strong
  every 25 m, the same pixel width at any distance), drainage (the flow lines the erosion carved, blue).
- **Lakes from basins** (spec 16, v0.1.24): `terrain_edit action=lake center=[x,y,z] level=` (level left out: filled to the pour
  point, the basin's lowest rim) floods the hollow from the point, refuses a level whose water would run off the terrain or a point
  that is not in a hollow, warns when other ground under the level falls inside the water's rectangle, and adds a Water body (lake,
  or pool under 4 ha) sized to it: area, volume, max depth, bounds and the pour point returned; `preview=true` only measures; undoable.
- **Persistence** (spec 5.4): untouched terrain is never saved (it is regenerated from the seed). The player's digs are
  deltas per chunk, run-length compressed, in region files of 8^3 chunks (`Saved/<scene>/<terrain>/r.X.Y.Z.tregion` next
  to the project / a development game, `%LOCALAPPDATA%/<game>/Saved/...` for release games), written whole on a
  background thread (temp file + rename). Every file has a format version, the generator version and the seed; a file
  from another version / seed / cell size is skipped with a warning (never applied wrongly). With `autosave` (default) a
  terrain loads its digs when Play / the game starts (once it is ready) and saves them when it stops; scripts call
  `Terrain::Save/Load/Reset`. **Policies** (spec 5.4 step 5): `policy` persistent | reset_on_leave | reset_on_timer
  (`reset_timer` s) for digs outside zones; a **Terrain Zone** component (`update_entity terrain_zone={radius, policy,
  timer}`, `evoke terrain.zone`) gives the digs inside its radius its own policy (smaller zones win):
  reset_on_leave reverts them once the main camera is 1.5 radii away, reset_on_timer `timer` game seconds after a
  chunk's last dig. Show the player what will stay with `Terrain::PolicyAt(p)`. **Locked regions** (spec 16, v0.1.24):
  `terrain_zone={locked: true}` (Inspector: Locked) - no edit reaching into the circle changes anything (brushes, stamps,
  digs; editor and game; `terrain_edit` names the zone and applies none of the batch); scripts ask `Terrain::IsLocked(p)` (API v22).
- **Replication** (spec 5.4: the server is authoritative and sends chunk deltas, not dig events): the server takes
  `Terrain::ChangedChunks()`, sends `ChunkBytes(chunk)`; clients `ApplyChunkBytes(bytes)` (same seed + generator = the
  same terrain); `StateHash()` compares two instances. The order two players' digs land in is the server's.
- **Queries** (gameplay, MCP `terrain_query`): `Terrain::At(p)` -> height over (x, z), normal, slope, biome, layer
  weights, moisture, temperature, flow, curvature, density at p, `flooded`; `HeightAt(x, z)`, `IsSolid(p)` (digs and caves
  count), `Raycast(origin, dir, max)` against the density layer. MCP points also report `water {depth, surface, flow}` where a
  water body covers them.
- **Player controller** (v0.1.42, artifact `player.controller`, a first version to grow): evoking it adds `Assets/Scripts/PlayerController.cpp`
  (copied from `bin/sdk/templates`, yours to change), a Player entity (its position = the feet) with the script and a child Player Camera
  with camera `priority` 10 (the game shows the active camera with the highest priority). It walks with `Character::Move` (Shift
  runs, Space jumps, right mouse looks), swims where the water at the feet is deeper than `swimDepth` (the eyes ride 25 cm over the
  surface and never lag under a rising swell and follow the swell, the view rolls with the wave face; Ctrl / C dives, letting go floats back up, Space lifts the head) and
  boards vehicles with E. Vehicles: `#include <Tyr/Player.h>`, call `player::AddSeat(entity, offset, reach)` in OnStart (offset in the
  vehicle's space, x right / y up / z forward) and, while `player::riding == entity`, steer from `player::drive` (x steer, z throttle,
  y = Space); the player sits at the seat with the vehicle's pitch and roll, so a boat's camera sways with the waves. Drive a floating
  hull with forces (`Water::Push` thrust and keel drag, `Water::Spin` rudder) so buoyancy keeps moving it. Other scripts walk the
  player with `player::steer` (a world velocity used while no move key is held: routes, cutscenes) and read `player::state`
  (the last `Character::Move`: grounded, slope, blocked). A test controller can make any camera the player's head: parent it under a
  Player entity, then `AddScript("PlayerController")` (batch 7's G does this). In the Project Graph the artifact card links to the
  Player entity (instance_of) and to `PlayerController.cpp` (generates): click either to configure it.
- **Routes and the character controller** (v0.1.24, batch 7 review): `Character::Move(entity, velocity, jump, settings)` walks a
  capsule (radius, height, step height, max slope, gravity, jump speed) over the terrain's density - digs, caves and overhangs, the
  same surface that is drawn - and static meshes (water bodies, floaters and the terrain's scatter are not collided with): it slides
  along walls, steps up ledges up to `stepHeight`, follows the ground down, slides off slopes steeper than `maxSlope` and falls
  under gravity. `Character::FindRoute(from, to, settings, spacing, speed, maxWade, margin)` / MCP `terrain_query route={from, to,
  ...}` plans a path over standing places (A* on a `spacing` grid; a column can hold several floors, so routes run from the surface
  into caves and back; slope, step, headroom, capsule width, wading depth and `avoid` discs are honoured) and then walks it with the
  controller at 60 Hz, reporting reached, lengths, time, max slope / step underfoot, min clearance / headroom, water crossings,
  chunk borders crossed and where it stuck (obstructions).
- **Water and clouds around terrain** (spec 14): the water's shore field, depth colour, foam, caustics and wet sand read the
  terrain like any mesh; the terrain's own wet band follows the water body over it and beaches form at its level. Under a
  water level, open space in the density layer is flooded only if it connects to the water (a flood fill): a dry cave
  dug under a lake has no underwater look and `Terrain::At(p).flooded` is false; a tunnel opened to the lake floods it.
  Clouds stop at the terrain and thin out just before it (a peak inside a cloud is wrapped in it, no cut line); cloud
  shadows and the fog's light shafts fall on it.
- **Streaming and cost**: tile meshes are made on worker threads nearest-first (coarsest LOD for every tile first, so
  nothing is missing); full-detail meshes nobody drew for 20 s are released. `lod_distance` (m, default 160): full detail
  and the voxel range; each further LOD doubles it; `quality` low / medium / high / ultra scales it (x0.5 / 0.75 / 1 / 1.5)
  and low drops the triplanar sampling. Past 0.9 to 1.5 times the triplanar range (some 150 to 240 m) the light, bare rock and hollows come from a picture of the whole map's shape
  (one texel a sample, every second one above 2600 samples; made on a worker, 5.6 MB for 1025 samples a side) and no longer from the tile's coarse corners, so far ridges keep their edges. State: `get_entity` -> terrain.state (tiles by LOD, voxel tiles, chunk meshes, dug
  chunks, bake ms, save folder). A continuous flythrough (streaming live, as a player sees it): `screenshot measure_gpu=N
  measure_motion=path path=[[x,y,z], ...] speed=20` flies the camera along the points at 60 fps and adds wall-clock frame times
  (median / p95 / max) and the spikes over twice the median to the GPU numbers; frames end as a game's do (paced by the GPU,
  D3D12), and the worst three are listed with where they were (m along the path) and their GPU time (CPU hitch or GPU), plus
  the pipelines created on the way. A water body's shore field follows the terrain's shape, not its LODs (v0.1.24).
