### Water

- **Water bodies** (Create > Water, Inspector > Add Component > Water, MCP `create_entity kind=Water` then
  `update_entity water={type, size, wave_scale, wind_override, seed, depth, absorption, scatter, turbidity, foam,
  roughness, swell_height, swell_direction, behind_color, phase, shading, deep_color, subsurface_color, subsurface,
  sea_preset, cascade_gain, chop, fetch_km, spread, peak, roll, curls, horizon}`):
  a rectangle of water (`size` m in x / z) whose still level is the entity's height. `type` = ocean,
  coastal, lake, river, pool or swamp sets a look and wave preset (fields given with it override it).
  **Sea presets** (ocean / coastal, Inspector "Sea", MCP `water={sea_preset}`): `globby_calm` (long round swells, the
  look before v0.0.63; scenes saved before then load with it), `lively` (default for new seas: a young wind sea with crest
  lines and sharp tops), `choppy`, `storm` (22 m/s, big ~130 m storm waves), `heavy_storm` (22 m/s, a young steep
  ~12 m sea, dark water), `long_swell` (4 m/s), `glassy` (2 m/s), `trade_winds`; lively, choppy and trade winds keep the
  scene's wind. Games switch them at runtime: `Water::SetSeaPreset(water, "heavy_storm")`, `Water::SeaPreset(water)`
  (and `Water::SetSurf(water, 0..2)`: the waves breaking on its shores and reefs; `Water::SetCurls(water, true)`: curling waves, bugged and off by default) (the sea changes at once; blend the wind for a gradual change). A preset sets the wave recipe - `cascade_gain` [swell 391 m, wind sea
  67 m, chop 15 m], `chop` (horizontal displacement x the wind's), `fetch_km` (short = shorter, steeper waves),
  `spread` (cos^2s directional spread at the spectrum's peak; shorter waves spread wider by themselves. Higher = longer crest
  lines: presets 24-55), `peak` (0..0.4: crests higher and narrower than the troughs are deep, limited to ~4 std like a real sea; Globby
  calm 0, Lively 0.22, Heavy storm 0.4), `roll` (0..1: how many crests break. A breaker travels with its crest for ~2 wave periods: its
  front builds into a wall (slowly, then steepening fast), a thick lip is thrown off it, slows at the top of its arc and falls faster and faster (gravity: for
  as long as a drop from the crest to the trough takes, ~1.5 s in Heavy storm) over a dark hollow, and lands in a burst of white water (the thrown lip stays clear water, a little lighter where it is thin: white only from the crash on, v0.0.93); harder wind (8 m/s spills ..
  22 m/s plunges) throws it farther and from higher (v0.0.91); waves shorter than ~85 m
  spill instead of curling (so boats ride them smoothly), and the lip is drawn within ~1.5 wavelengths of the camera. A thrown lip is a thin sheet: clear water (low `absorption` / `turbidity`) lets the sky through, murky water turns it green; Globby calm / Glassy 0, Lively 0.35, Storm 0.8,
  Heavy storm 1; buoyancy follows the wave's body, not the lip in the air). The curl (v0.0.98) is one sheet that rolls over without stretching: the front stands
  up, the lip is thrown, curls round a tube and plunges. Since v0.2.14 each breaker is a set wave: a swell of its own (~1.6 x the sea's height std, only over deep
  water) that comes in, breaks at one point and peels along its crest at 0.85 of the wave's speed, open face ahead, white water behind (since v0.2.24 it throws once: ~2.5 s after the lip lands the roll is gone, a period later it is a low bore, then nothing; crests bend and break in sections since v0.2.17; `WaterBreakEventAt`,
  `WaterSetWave` in Water.h = `BreakEventAt`, `SetWaveAt` in Shaders.h: keep the two in step); buoyancy and `Water::HeightAt` have the wave, not the lip (the crest surges forward ~2 amplitudes as it does; the trough ahead stays flat). `curls` (**bugged**, so false by default since v0.2.37, in older scenes too;
  Inspector "Curling Waves"; not part of the recipe, presets keep it): false = no curls at sea or in this body's surf - the same tall seas (e.g. `heavy_storm`) with
  their whitecaps and foam, no lip or tube. In hard wind (8 m/s up, full at 22 m/s) wave faces are veined with thin foam lines that ride
  the water, stretched downwind, and the finest ripples step back so the big waves carry the look (v0.0.96) - plus the swell, a wind override
  and the foam (oceans: also the deep / sub-surface colours; Heavy storm: dark grey-teal water, thin crests glowing green,
  Hs ~11.6 m at 22 m/s); editing a recipe field makes it "custom". `get_entity` reports the sea's `significant_height`;
  spray off the crests grows with the wind above 12 m/s. The scene's sea takes its recipe from its first ocean body;
  gameplay heights (`Water::HeightAt`, buoyancy) use the same recipe. Waves: a
  deterministic set of 8 Gerstner waves from the body's `seed`, the scene's wind (Lighting > Clouds wind speed /
  direction, or `wind_override` m/s) and `wave_scale`, with Pierson-Moskowitz wavelengths and heights shortened by the
  body's fetch (ocean long swells, lakes short chop, pools flat) and finite-depth speed; they move on the weather clock
  (Play). Shading: Fresnel (F0 0.02) between the sky reflection (the sky capture, clouds included) and the light the
  water volume scatters back (absorption per channel down to `depth`, scattering, `turbidity`), sun glitter (GGX at
  `roughness`), crest translucency, whitecap foam where crests fold. **Colour model** (`shading`): `stylised` (default,
  water spec v4.2 5.1, the Sea of Thieves direction) - the light the water body sends back is an art-directed blend of
  `deep_color` (looking into deep water) and `subsurface_color` (thin water) by view angle (grazing views lighter), a
  crest mask (height + the long waves' folding) and the sun through the crests (`subsurface` strength, shadowed by
  sun and clouds), all times the daylight on the water; `realistic` - the single-layer medium (absorption / scatter /
  phase / turbidity) for it. Both keep refraction and absorption of what is seen through, reflections, glitter, foam.
  Each type's preset sets its colours (ocean blue troughs / cyan crests, lake dark green-blue, swamp olive...);
  Inspector > Water > Shading. **Gameplay**: `Water::At(p)` / `HeightAt(x, z)` /
  `IsUnderwater(p)` evaluate the same waves on the CPU (height over a point within 1 mm of the drawn surface, normal,
  depth, foam, type), so boats float on what is drawn; it is a pure function of (seed, wind, wave time), the same on
  every machine. **Every body uses one global FFT wave field** instead (anchored at the world origin, so bodies share
  it, each at its `wave_scale` and with cascade weights for its type: lakes, rivers and swamps show only the shorter
  waves, oceans (coastal less) raise the long cascades x1.6 / x1.15 for steep readable swells; the short chop is
  less choppy than the long crests and its slope fades with distance, so wave faces stay smooth; light comes through
  the wave tops (sun and sky, tinted by the water it crosses: deep blue in the troughs, clear teal at thin crests, seen
  at grazing views); glints stay sharp near the camera; the Gerstner set is the fallback without compute): 3 cascades of 256² on 390.7 / 67.1 / 15.3 m tiles, a JONSWAP wind sea from
  the wind (fetch 300 km) plus a swell (`swell_height` m significant height, `swell_direction` degrees, long period,
  narrow spread; Inspector > Swell), inverted on the GPU every frame; seed / wind / swell come from the first ocean or
  coastal body (else the first body). Spectra are built per whole m/s of wind and blended, so weather changes the sea
  smoothly. The water writes its own motion vectors (TAA / DLSS keep moving waves sharp). The FFT costs ~0.4 ms on an
  RTX 4050 Laptop: `screenshot measure_gpu=N` reports it on its own; `measure_motion=waves` runs the wave clock during
  the timed frames. Whitecap foam is born where the long waves fold their crests (the Jacobian of the two longer
  cascades: the short ripples don't make foam; calibrated to ~2.5 % coverage at 12 m/s, near the ~2 % seen at sea),
  spreads into soft patches, lingers ~3 s and thins into streaks downwind; up close it is drawn as bubbles thresholded
  by its density (dense: white with small holes, thin: only the bubble walls), it makes the surface matte (no glints
  through foam) and lightens the water around it to the sub-surface colour (aerated water)
  as it drifts; no whitecaps below 4 m/s wind. `Water::At(...).foam` reports the same birth. **Spray**: GPU droplets
  (and a few mist puffs) thrown up where crests fold hard and stand high, from the rims of moving floaters, and where a rising wave
  front meets a rock, post or pier (a burst along the side the sea runs into, by the wave's height: metres high in a storm; a beach is no wall), torn
  downwind, falling back into the sea; each view simulates its own around its camera (120 m), in wave time, so a
  screenshot after `advance_time` shows it. Cosmetic; automatic on ocean / coastal water with whitecaps. Gameplay queries over FFT water sum the 512 strongest components (within ~10 % of the drawn height; see
  the `water_error` debug view). Debug views (`lighting debug_view=`): `water_cascades`, `water_foam`, `water_error`.
  **Geometry**: each body is a camera-centered clipmap (rings of 128 x 128 cells doubling in spacing, the finest from
  the camera's height, morphing into the next ring at their edges; clamped to the body's rectangle), so a 2 km ocean
  costs about what a pond does. **Shoreline field**: the static meshes under a body (not scripted / animated ones) are
  baked from above into its bottom depth and the signed distance to the shore (256 texels along the longer side;
  rebaked automatically when the body or those meshes change); waves fade over shallow water (long swell first),
  absorption uses the real depth, and `Water::At` reports `bottom` and `shoreDistance` (script API v7; MCP
  `get_entity` shows `bottom_at_center`, `shore_distance_at_center`). Debug view `water_shore`.
  **Single-layer water**: water is drawn after the lit opaque scene and shades over a copy of it: what is under the
  surface is refracted (with rejection of things in front of the water), absorbed over the real path through the water
  plus the light's way down, with in-scattering on top (`phase`: Schlick anisotropy, > 0 glows towards the sun);
  `behind_color` tints what is seen through. Shoreline foam: a band along the shore that washes in and out, plus
  contact foam where the water is thin over anything (posts, rocks).
  **Reflections** follow the lighting ladder: the sky capture with its clouds, reflection probes inside their boxes,
  then screen-space reflections where a ray finds something (long water rays, fading to the sky instead of cutting off;
  needs `lighting ssr=true`); debug view `water_reflection`. Debug views `water_displacement` / `water_normals` light the wave geometry alone / the shading normals alone in the same gray, to tell which one makes the sea look rough; `water_roll` shows breaking crests (red: the curl drawn, green: its stage, blue: a breaker event). Ray-traced reflections come with the BVH.
  **Buoyancy** (Inspector > Add Component > Buoyancy, MCP `update_entity buoyancy={size [w, h, l], density, drag,
  wake, clip_water, clip_shape, hull, hull_slot, hull_proxy}`; **mesh hulls** (v0.1.59, `hull` "mesh", Inspector "Hull" > Mesh): the hull is the
  entity's mesh in slot `hull_slot` (default 0) instead of the box - the water's pressure (rho g x depth under the local surface, along its
  slope) is summed over the submerged triangles, clipped at the waterline, each at its centre of pressure, so any shape floats at its true
  waterline and finds its own stable pose (a cylinder falls onto its side, a cone floats point down, a deep keel rights the hull). The mass
  is `density` x the mesh's volume, its bounds replace `size`. The mesh should be closed (welded at 1 mm; `get_entity` buoyancy.hull_mesh
  reports triangles / closed / volume_m3 / mass_kg; an open mesh is right only while its openings stay above the water): for a boat with
  an interior give `hull_proxy` (v0.1.63, Inspector "Hull Proxy": drop a model on it) a `.tmesh` / model file holding the closed outside of the
  hull, decked over at the sheer (its first mesh, in the entity's own frame): simulated instead of the entity's meshes and never drawn, so the
  drawn boat can be child entities (hull, seats, rudder, propeller); "" clears it. Since v0.1.60 the drag acts on the same wet faces (pressure drag on a face
  pushing into the water, Cd 1, suction 0.4 behind one leaving it, ITTC 1957 skin friction along them), and the radiation damping uses the
  rotated hull's projected areas: a slab dropped flat slams and stops 0.16 m down, edge first it knifes to 0.83 m; a keel resists sideways
  drift. Since v0.1.61 the inertia is the solid mesh's own (second moments of its volume, turned with the hull), so a long hull pitches
  slowly and rolls quickly whichever way it faces. **Thrusters and foils** (v0.1.62, MCP `buoyancy={thrusters: [{point, dir, force}],
  foils: [{point, normal, axis, area, angle}]}` - up to 4 each, index = slot, null keeps a slot, {} clears it; Inspector "+ Thruster" /
  "+ Rudder" / "+ Keel", then the throttle / angle; API `Water::SetThruster` / `SetThrust` / `SetFoil` / `SetFoilAngle` / `ClearThruster` /
  `ClearFoil`, API v30): points and directions in the hull's own frame (metres from its origin). A thruster pushes `force` N along `dir`
  only while its point is under the water (a propeller thrown clear by a wave spins free). A foil is a flat plate (rudder, keel, fin,
  dive plane) of `area` m2 with `normal`, turned `angle` degrees about `axis`: under water it gives lift across the flow (CL = 2 pi alpha,
  stalling past ~15 degrees towards a flat plate) and drag along it (0.02 + 1.2 sin^2 alpha), so a rudder steers only while the hull moves
  through the water and a keel stops sideways drift. A positive rudder angle about +y turns the bow towards negative yaw. Core test: a
  2 x 1 x 4 m mesh-hull barge, 2 kN at the stern: 1.71 m/s after 20 s, a 0.3 m2 rudder at 20 degrees turns it 46 degrees in 20 s, the
  thruster lifted out of the water: no motion. Box hulls take them too, but the box's generic linear drag (0.6 x mass x speed) holds a
  driven box back: driven boats want a mesh hull. The centre of mass is the entity's origin; `clip_water` / Inspector "Clip Water": no water drawn inside the hull box - open boats stay dry
  inside; the box must fit inside the hull, up to 8 hulls; `clip_shape` "boat" (v0.1.42, Inspector "Clip Shape"): the clip is
  boat-shaped - its plan narrows to a point at both ends (|x| < 1 - z^2 of the box), its section to the keel (a round bilge) - so the
  box can be the whole hull (width x depth x length) without cutting holes in the sea beside it when the boat rolls): a root entity floats on the water under it. Its hull box feels the water pressure in 27 voxels along the
  water's normal (at each voxel's wet part: it rights itself) (the same CPU waves gameplay queries use, asked once per
  hull column - 9 per step - with the voxels above and below following the surface's slope: ~0.4 ms per hull step
  on the FFT ocean), so it heaves, pitches, rolls and drifts with the waves;
  `density` (vs water) sets how deep it sits (0.5 = half under, above 1 it sinks). A fixed 60 Hz step in game time:
  the same inputs float the same way on every machine. Scripts can steer it (position x / z, yaw) and read or push it:
  `Water::SetSeaPreset(water, name)` / `Water::SeaPreset(water)` (above); `Water::SetFloating(e, hullSize, density, drag, wake)` /
  `StopFloating(e)` give a spawned entity a Buoyancy component at runtime (v0.0.71); `Water::Floating(e)` returns a `FloatState` (floating, submerged 0..1, velocity), `Water::Push(e, dv)` adds to its
  velocity (script API v8), `Water::Spin(e, dw)` to its angular velocity (rad/s about world axes, y = yaw: rudders; v26). Replication: the steps run on their own 60 Hz clock (each step sees the sea at its own
  time), so clients at any frame rate float a hull bit-identically from the same start; the bodies' baked shore fields
  (bottom depth and shore distance, which damp the waves gameplay sees) are saved in the scene file (`shoreFields`, 16 bits
  a value) so a machine that never draws the body - a server - gets the same sea. `get_entity` shows `buoyancy.submerged`, `splash` (0..1: how hard it is hitting the water
  now), `stir` (0..1: how hard it slams down into the water, faster than the water rises; riding the swell is 0), `lip` (0..1: how much of the hull a breaking lip covered last step) and
  `velocity`. The shown pose is interpolated between the 60 Hz steps (smooth at any frame rate). Water damps a hull only where it is wet (per column, against that column's water speed): a bow thrown clear of a crest flies, falls, plunges and is buoyed back up.
  **Wakes**: floaters (with `wake` on) move a wave layer around the camera (fine: 128 m, up to 1.5 m high; coarse: 512 m) by the water they
  displace: a dropped object pushes its own volume out as a ring (bigger and heavier: bigger), a hull under way presses on the
  water as it passes: bow wave and a ship's V at any speed (deep-water waves: long ones run faster); steep wake waves break;
  the water can't rise over a hull. **Surf and lips on hulls**: near the camera floaters ride the surf, white water carries them
  shoreward, and a breaking wave's thrown lip hits them and falls apart over them (read back from the renderer: a server without
  one, and hulls over 300 m from every camera, float on the open-sea waves only, so don't replicate hulls in surf by parameters). Foam:
  where a hull plunges in, the stern churn (~3 s) and breaking wake waves. **Splashes**: an impact (`splash` > 0.3,
  e.g. a crate dropped from a few metres) throws a crown of water lumps from the hull's rim; under way only the bow
  throws a little spray. Lumps are drawn as one liquid (screen-space fluid at half resolution: overlapping lumps merge
  into a sheet that breaks up as they spread, and melt into the sea as they come down); unusually high crests folding
  hard (crests running into each other) throw jets of lumps straight up.
  **Mist and splash foam** (automatic, medium quality up): drops in the air feed a thin mist round the camera (128 m) that the
  wind carries off; it is lit like fog (glows against a low sun), also with the scene's fog off. Where drops land, foam stays for ~2 s.
  **Fluid box** (Inspector > Add Component > Fluid Box, MCP `update_entity fluid_box=16`, scripts `Water::SetFluidBox(e, size)`,
  0 = off; script API v12): a real 3D fluid simulation (FLIP, 64 x 40 x 64 cells, up to 196 000 particles) in the sea round the
  entity, 6-48 m wide (16 m: 25 cm cells). Waves climb, wrap and run off rocks, posts and floaters, dropped things punch a hole
  and throw a crown; the open sea drives it at its sides and from below, and the water's surface takes its shape, blended in a rounded square (its corners stay the open sea), so no edge shows.
  In ocean / coastal bodies, high water quality, one at a time: the nearest to the camera within 120 m. Put it where the
  camera looks closely and switch it off elsewhere (a few ms of GPU). Walls are what the shore field sees from above (0.5 m: no
  overhangs, no thin rails) and hull boxes. Floaters feel it (v0.0.91): its water round each hull (height and slope, read back from
  the GPU a frame or two late, only while a view draws the box) lifts and tilts them (centre it on the rock or post itself: in open water it only adds ripples); `Water::HeightAt`, medium / low quality and a
  server have the ordinary sea there.
  **Caustics and underwater** (automatic, every body): the bottom and anything under the surface seen through the water
  carries moving caustics (brighter in the shallows, fading with depth and distance; part of the sun's light in the mesh shading: smooth normals, soft shadows; from the sea nearest the camera, within 80 m). With the camera under a body's
  surface (CPU waves at the camera) the view is the water: distance fog in the body's colours (darker deeper down),
  sun shafts broken by the waves, caustics on the submerged scene, and the surface from below - the sky through
  Snell's window overhead, total internal reflection outside it. ~1.1 ms at 720p under water (RTX 4050 Laptop).
  **Quality tiers** (graphics option, `lighting water_quality=low|medium|high`, Window > Lighting > Camera > Water
  Quality, `Lighting::SetWaterQuality`): high = everything; medium = no water SSR (sky capture + probes), splash lumps as
  sprites, 6 underwater shaft steps, 96-cell clipmap rings; low (low-end fallback) = also no spray, wakes, surf / wet
  sand / camera-local shore field (the coarse shore band stays), caustics or shafts, 64-cell rings, two FFT cascades.
  720p, RTX 4050 Laptop, 12 m/s sea: open sea from 20 m 5.0 / 3.7 / 3.4 ms, beach 5.5 / 4.5 / 3.7 ms, under water
  5.1 / 4.2 / 3.0 ms (high / medium / low). Gameplay heights (CPU sea) are the same at every tier.
  **Rain and storms**: rain lands on the water near the camera (the body's still level is a floor for the drops): each
  drop splashes and rings the surface (the same ripple grid puddles use). The sea follows the weather's wind (a storm
  preset's 20 m/s builds a heavy sea, blended like the wind). **Surf** (ocean / coastal, `water={surf: 0..2}`, default 1, Inspector "Surf"): near the camera a fine shore field (256 m at 0.5 m, rebuilt when the camera moves 32 m or every ~5 s; farther out the body's coarse field) drives a swell train that runs in to the shore, steepens (its shoreward face steeper than its back) and breaks where it gets too high for the depth - white on the face and the pitching lip, a lace of foam in the bore behind - then runs up the sand as a clear sheet netted with foam and a foam front; shore foam is persistent (v0.0.56): the swash front, the swash sheet and the breakers write into a foam / wetness texture over the shore field that the surf's flow carries and that fades (~1.6 s; wetness dries over ~8 s), drawn as bubbles thresholded by its density; the sand the water covered is drawn wet and dries; over shallow bottoms the water is clear and lighter (the sand and caustics show through), crests are capped by the depth (0.45 x) and whiten where they reach the cap, and the waterline fades into the sand with a thin meniscus; its height grows with `swell_height` and the wind. The swell keeps part of the sea's wind heading and turns to the shore as the water shoals (refraction), crests wander, waves come in sets (bigger and smaller in turn, at different times along a beach), and shores facing away from the wind get a smaller, sheltered surf (v0.0.74). Shores beyond the fine field get the same surf on the body's coarse field (waves, breaking, swash, wet sand run-up; no persistent foam there), and far away the break zone and swash are drawn as bands of white water. **Breakers** (v0.0.82, quality medium and up): where a wave starts to break its crest rolls over in the sea's own mesh - wall, overhang, the tip coming down in white water with spray - then runs on as a bore, its whole front ragged white water (v0.0.83; also on reefs and bars up to 90 m off the shore); out at sea the same roll is the recipe's `roll`. **Gusts and slicks** (v0.0.82, every FFT water): patches ~140 x 60 m drifting downwind carry strong sharp ripples, between them the same swell runs smooth. Static meshes that cut the water level are walls the wake waves reflect off and wrap around (surf where they hit). Floaters ride the wake waves around them (read back from the GPU a frame or two late: with wakes on, buoyancy is no longer bit-identical run to run). `get_entity` buoyancy shows `wake_height`. Each view (Scene panel, Game view) runs its own grid around its own camera.
  Cosmetic: gameplay queries don't see it. Wakes build up over rendered frames (a single screenshot has none unless
  it runs the wave clock: `measure_motion=waves`).
  Batch 5 adds caustics, underwater and rain on water next.
  Gameplay can ask the field anywhere: `Weather::PrecipitationAt(pos)`, `CoverageAt`, `PresetAt`. Each state also
  carries `temperature` (C) and `humidity` (0..1). Only `fog` turns on height fog (it is the expensive pass); the others use haze. **Audio hooks**:
  scripts poll `Weather::StrikeCount()` (flash) and `Weather::ThunderCount()` (the thunder,
  `LastStrikeDistance()` / 343 m/s later) and play their sounds with `Audio::PlayAt` (rain beds: an Audio Zone's ambience).
