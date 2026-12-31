### Sky, clouds, weather and time of day

- **Time of day** (Window > Lighting > Time of Day, MCP `lighting time_of_day=true time=`, `Lighting::SetTimeOfDay`;
  off by default): the sun (the first directional light) is placed by a clock instead of its rotation: local solar
  time, latitude and day of year, with north = +Z and east = +X (noon sun due south at northern latitudes). Its
  light fades out as it sets, and the sky dims through twilight to night. The clock runs only while playing (Play,
  `advance_time` in Play, shipped games) at Day Length real minutes per game day (default 48; 0 = stopped), so it
  never changes the saved scene; set `time` to jump. The read-back includes `sun_direction`, `moon_direction` and
  `moon_phase`. **Moon**: it follows the date on a 29.5-day cycle (phases, rising later each day); after twilight the
  sun light (and its shadows) becomes the moon: full-moon brightness = `moon_intensity` (default 0.05) x the sun
  light's intensity, scaled by the lit fraction, colored by the air it crosses (physical sky). **Night vision**
  (`night_vision` 0..1, default 1; `Lighting::SetNight(glow, vision)`): after dusk the image responds like the eye in
  low light: dark and moonlit areas lose their color and shift blue, bright lights (lamps, the moon) keep theirs.
- **Physical sky** (Window > Lighting > Sky > Physical sky, MCP `lighting physical_sky=true`, `Lighting::SetPhysicalSky`;
  off by default): a simulated atmosphere (Rayleigh air, Mie haze, ozone; Hillaire 2020 lookup tables, 16-bit float,
  re-made every frame) replaces the gradient colors. The sky color, the sun's color (white at noon, orange at sunset,
  gone below the horizon), twilight, the sky light on surfaces (diffuse and reflections, so shade turns blue and
  sunsets tint everything) and reflections of the sky all come from it, in the same units as the sun light. Also:
  a limb-darkened sun disk, the moon disk with its phase, stars (~9000, twinkling, only where they outshine the sky:
  gone by day, few at blue hour or under a full moon) and the Milky Way, turning with the clock. **Aerial
  perspective**: distant geometry fades into the air's blue haze (`aerial_scale` > 1 exaggerates it for small scenes).
  `night_glow` (airglow, default 1) is the faint light of a moonless sky, brighter toward the horizon, so nights stay
  readable without raising the exposure. `haze` (aerosols, default 1) washes the sky out and widens the sun's glow; `ground_color` is the albedo of the
  land below the horizon; `sun_disk_size` scales the sun and moon (1 = Tyr's look: the sun 5.5 and the moon 9 times
  as wide as the real half degree, which a camera shows as a dot). World units are meters. Use it with auto exposure
  for day-night cycles. Cost on an RX 580 at 1080p: +0.7 ms by day, +1.3 ms at night (moon sky + stars).
- **Night sky, planets and wonders** (Window > Lighting > Moon, Stars and Space; needs the physical sky). **One word** in the same
  `lighting sky_preset`; each sets the hour it belongs to unless `time` is given, and picking another sky takes the last one's things away:
  `starry_night`, `clear_moon`, `full_moon`, `blood_moon`, `aurora`, `meteor_shower`, `asteroid_shower`, `comet`, `galaxies`, `nebula`,
  `ringed_giant`, `gas_giant_day`, `ocean_world`, `lava_world`, `alien_day` (teal air, a desert planet), `twin_suns`, `ring_arch` (the ring of one's own
  world), `black_hole`, `warped_black_hole`, `supernova`, `supernova_remnant`, `eclipse`, `dream` (many at once). They look best to the south
  (azimuth 180). **Every part is a setting of its own**, on any sky, saved with the scene, in post volumes, sagas, links and `Post::Set(key, value)`:
  `moon_size`, `moon_phase_set` (-1 = the calendar's, 0.5 = full), `blood_moon`, `eclipse` (animate 0 -> 1), `second_sun`, `milky_way`, `nebula` + `nebula_hue`,
  `galaxies`, `aurora` + `aurora_hue`, `meteors` (a minute), `fireballs` (0..1, needs meteors), `comet`, `planet` (none | gas_giant | rocky | ocean | lava | ice | desert) with `planet_size`
  (degrees), `planet_azimuth`, `planet_elevation`, `planet_tilt`, `planet_rings`, `planet_moons`, `planet_seed`; `black_hole` (degrees) with `black_hole_azimuth`,
  `black_hole_elevation`, `black_hole_tilt`, `black_hole_warp` (1 = as light really bends, 2 - 3 = the whole sky swirls); `supernova` with `supernova_age` (0 the flash, 1 a wide shell; animate it),
  `supernova_azimuth`, `supernova_elevation`; `sky_ring`, `air_color` [r, g, b] (another world's air). Aurora, planets and the rest light the ground and show in water through the
  sky capture. With `night_vision` high their colours fade as the eye's do: the presets lower it. They are drawn at infinity: for something one can fly to, `sky_model`.
- **Sky models** (MCP `sky_model kind= size= seed= detail= options={}`, evocation `sky.model`): finished 3D models with their own procedural surfaces, no textures needed.
  `floating_island` (grass, crag, pond, a stream that falls over the edge, trees, hanging roots, islets; options `waterfall`, `fall`, `trees`, `style` blossom | pine | broadleaf, `islets`),
  `cloud_castle` (walls, gatehouse, great towers, hall, bridge to a watch tower, on soft cloud; windows light up after dusk; `towers`, `bridge`, `cloud`), `asteroid` (`style` rock | iron | ice | molten,
  `count` up to 400 = a swarm), `moon`, `broken_moon` (torn open, glowing inside), `planet` (`style` gas | rocky | ocean | lava, `rings` = a ring of real ice blocks), `black_hole` (its hot disc bent round it from every
  side), `supernova` (a star's torn shell). One entity with a child per material and, under a waterfall, two mist emitters; meshes in `Assets/SkyModels/<name>`. The same name again rebuilds it in place.
  About 0.1 - 1 million triangles (`detail` 0.4 on weak machines). Example: `sky_model kind=floating_island position=[0,60,160] options={"style":"pine"}`; `sky_model kind=cloud_castle` with its foot in the cloud layer.
  First use compiles the surfaces for minutes (white until done; `screenshot` says NOT FINAL). Close under the castle's cloud a frame takes 19 ms at 720p (RTX 4050).
- **Volumetric clouds** (Window > Lighting > Clouds, MCP `lighting`, `Lighting::SetSkyPreset`; off by default). **A whole sky in one
  call:** `lighting sky_preset=broken_deck time=18.5`. Presets: `clear` (blue, a few ice streaks), `fair` (small scattered puffs),
  `cumulus` (big white heaps), `broken_deck` (grey-based banks, bright edges, gaps), `overcast` (one closed deck), `storm` (low, dark, rolling),
  `towering` (a few thunderheads far apart), `torn` (windblown scraps), `mares_tails` (combed ice streaks), `mackerel` (fields of small high
  cells), `veil` (milky sheet, halo round the sun), `god_rays` (broken deck with beams under it), `stratosphere` (a dome of clouds round a small planet, dark sky from high up). They set the clouds, the ice sheet, haze and
  wind (god_rays also light fog and shafts), not the hour or the rain. To match a picture: pick the nearest, set the time, then change one
  or two of the values below; `cloud_seed` gives another arrangement of the same sky.
  The layer (`cloud_layer` base/top, default 1500-4000 m, following the planet's curve to the horizon) is an outline from a cloud map (heaps,
  banks, how tall) eroded by 3D noise and lit by the sun (or by night the moon) through four orders of scattering, the sky and the ground:
  dark bases, bright rims, sunset colour that stays on high clouds after the sun has set below. `cloud_size` (default 1) scales the clouds,
  `cloud_detail` (default 1, 0..3) how torn their edges are, `cloud_quality` low | medium | high (default) | ultra (clouds + their shadow map at 720p on an RTX 4050: 1.1 / 1.4 / 2.6 / 3.9 ms; the map follows the wind and is redrawn an eighth a frame, whole with `taa` off or when the sky or sun jumps). Design and limits:
  `docs/specs/Volumetric Clouds v2 - Design.md`.
  `cloud_coverage` 0 clear .. 1 overcast (overcast also grays the sky light; flat types are one closed deck from about 0.85, and the ground then gets 15 to 30 % of a
  clear day's light, less under `cloud_density`; the storm 10 to 15 %), `cloud_type` 0 flat stratus .. 0.5
  cumulus .. 1 towering, `cloud_density`. Artist controls (on top of the physics): `cloud_scatter` scales the light
  they scatter (default 1), `cloud_bounce` the sunlight the ground reflects onto their undersides (its albedo; white
  under `snow_cover`), `cloud_fade` [start, distance] m how far clouds fade into the sky (default 0, 60000). **Cloud-gap shafts** (`cloud_shafts` 0..3, default 1; with fog light shafts and cloud shadows on): sunlight streams through openings in the deck and fans away from the sun through the haze, dense cloud leaves darker lanes, a closed deck none (screen space, 24-48 taps by post tier). Closed decks (coverage over ~0.7: overcast, storm) have a rolling base and thick / thin regions. **Cloud shadows** (`cloud_shadows`, default on) darken the sun light on
  the ground over 8 km around the camera (coarser to 64 km) and the fog's light shafts. **Cirrus** (`cirrus` 0..1, default 0.3): thin
  streaks at ~9 km along the wind, also without the volumetric layer. **Wind** (`wind_speed` m/s, `wind_direction`
  degrees toward, 0 = +Z north) moves the clouds in game time (Play / shipped games; MCP `weather_time` steps it).
  The sea follows a change of direction over time in Play (20 s + 40 s per 180 deg: the old wind sea fades as the new
  one builds, the swell keeps its own direction; one turn at a time); while editing it follows at once.
  Drawn at half resolution (full on ultra) and refined over frames; low and medium march a quarter of it each frame. Best with the physical sky: then the sky and the
  clouds around the camera are captured every frame into a small cube (64 px faces) that lights and is reflected by
  every surface, so overcast days get the cloud deck's soft gray light, mirrors / water / puddles reflect the clouds,
  and a lightning flash inside them lights the whole scene (no scene geometry in the capture: use reflection probes
  indoors). Cost: v0.2.4's clouds are not measured yet (the ones before: +1.9 ms on an RX 580 at 1080p, coverage 0.4).
  **Clouds as entities** (v0.1.46): volumetric clouds always have a **Clouds** entity in the hierarchy (made when clouds
  turn on anywhere: `lighting clouds=true`, a weather preset, the artifact, an older scene loading; Create > Clouds; MCP
  `create_entity kind=Clouds`). It stands for the scene's cloud settings: its Inspector section (and `update_entity
  cloud_layer={coverage, type, density, base, top, size, detail, scatter, shadows, shafts, radius}`, `get_entity` returns them) edits the same
  values `lighting cloud_*` and the weather change; deactivating it hides the clouds, deleting it turns them off. A **Cloud
  Sheet** entity (Create > Cloud Sheet, `create_entity kind="Cloud Sheet"`, `cloud_layer={kind:"sheet", coverage, height,
  style, horizon}`) stands for the high 2D layer the same way (without one, `cirrus` draws as before). **Weather as an entity**
  (v0.1.52): the weather has a **Weather** entity the same way (made when a preset, rain or the scheduler is in use; Create >
  Weather; `create_entity kind=Weather`); its Inspector section and `update_entity weather={preset, seconds, precipitation,
  snowfall, lightning, wetness, snow_cover, auto_surfaces, schedule, seed}` edit the scene's weather; deleting it stops the weather.
  Entities holding an artifact (Weather, Clouds, the Player with its PlayerController, an ocean...) show the artifact's glyph in
  the hierarchy. **On a sphere** (spec A):
  every cloud layer lies on a sphere of `cloud_radius` km (default 6360, the Earth; smaller = a small world whose decks dip toward
  the horizon within a few km, larger = flatter); `cirrus_height` m (default 9000), `cirrus_style` streaks (mares' tails) | patches
  (mackerel sky) | veil (a milky sheet with a halo round the sun), `cirrus_horizon` degrees (where the sheet is fully drawn, default 2; it thins below). Debug view
  `cloud_sphere`: a 2 km checkerboard on the cloud base's sphere (its curve toward the horizon).
- **To the horizon** (v0.2.28; Window > Lighting > Sky > To the horizon, MCP `lighting horizon=true|false`, default on, older scenes too; scripts
  `Lighting::SetPost("horizon", 0 or 1)`): nothing ends in sight, from any height. Past a handover distance (3 km, or the terrain's
  farthest corner; at most 0.85 of the camera's far plane) the world is drawn apart from the near one. The **sea** (`water.horizon`: ocean / coastal from 150 m a side, any
  body from 8 km; one body, the nearest) is a sphere each sky pixel's ray meets: no mesh, waves under a pixel become roughness, the
  water near the camera turns into it before the handover. The **land** past a terrain's border (`terrain.beyond` off | auto | land,
  `beyond_relief` 0..3) is a fixed mesh of rings 48 km out that meets the border exactly, with a depth range of its own, drawn first.
  It is a landscape of its own, made after the map's landform and climate: gentle and high country gets ranges behind ranges with snow by
  height, deserts get banded mesas or bare domes, sea maps get islands on the horizon and a coast at the land's far end. Same keys as the terrain:
  `beyond_mountains` 0..1 (how many ranges and how high, default 0.6), `beyond_water` 0..1 (rivers, lakes, islands; 0.6), `beyond_woods` 0..1
  (forests and lone trees; 0.6; never in dry land), `beyond_mist` 0..1 (haze lying in the valleys; 0.5) and `beyond_seed` (another far world for the same
  map; 0 = the terrain's own). Made once on a worker thread when the terrain or one of these changes (seconds), then it only costs its drawing;
  `quality` low makes coarser maps and mesh. **Sharp at any distance:** its shape, light and ground cover come from four nested maps (a texel is 7 m by the border, then 17, 39
  and 98 m), each worn by water again at its own scale, whose mips keep the strength of their slopes; two tiling pictures add broken ground and tree crowns below a
  texel, down to the size of a pixel and no further, so it holds still when the camera moves. It gives way to what else is in the scene: it sinks under other water, other terrains and meshes outside
  the square (read again when they move in the editor, not in Play), and opens into a coast round a separate sea. **Clouds** are marched to 160 km and end behind mountains and the sea's edge. All lie on the `cloud_radius` sphere and fade
  through the air into the sky. The far land is lit as the terrain is, gleam of the sun and sky included, with its `layers`' roughness (v0.2.32). Lakes out there stay clear of the terrain: where the country
  round it is higher, its water runs off onto the terrain. What to expect: an **island** (its border under the sea) gets sea all round; a **coast** gets land
  where its border is dry and sea where it is under water; an **inland** map gets land all round. Scenery only: no collision, no
  digging, no plants, no shadows cast by it. Floating bodies do float on the sea past its rectangle (`WaterAt`). Not drawn under water, in
  orthographic views and in probe captures. Judge it from a hill and from 1-3 km up, and at sunset.
- **A round world** (v0.2.28; Window > Lighting > Sky > Planet curve, `lighting sky_curve=0..1`, `Lighting::SetPost("sky_curve", 0.7f)`; needs
  `horizon`): 0 is the Earth, 0.3 a hint, 0.7 a stylised small planet, 1 a tiny one (its radius shrinks from `cloud_radius` by up to 80 times). Clouds come down
  round one like a dome, sea and far land bend by the same amount, and the sky turns darker with height over a thin blue band. The near world
  stays flat, so play, physics and heights do not change. `sky_preset=stratosphere` sets it with a cloud sea for looking down on; best from 3 km up. It costs nothing extra.
#### Kinds of world
- **What a scene stands on** (v0.2.39; Window > Lighting > World, MCP `lighting world=`, `Lighting::SetWorld(WorldKind::Ring)`; needs `horizon`). One choice, kept with the scene:
  `earth` (default: all of the above, unchanged, by the same shaders), `ocean` (nothing but sea: a terrain is an island whose shores fall away under it, no land is ever made), `alien` (another
  planet: methane air, tinted clouds, spires and crimson woods), `sky` (no ground: an endless floor of cloud below), `ring` (the inside of a great ring: the land climbs away on two sides and
  meets overhead, walls stand at its rims), `space` (no planet: stars on every side, below too, no air, a sun that never sets; a ship, a station).
  Any of them takes any of the settings under it, so a dusty ring or an Earth with violet air works:
  - `world_air` auto | earth | dust | methane | sulfur | iodine | hydrogen, `world_air_density` (1): the gas makes the colour of the sky, the sun, dusk, haze and clouds by how it scatters and swallows
    light. Dust is Mars (butterscotch days, a blue sunset), methane teal, sulfur a yellow murk, iodine violet, hydrogen pale blue over cream cloud. `air_color` tints it further, `cloud_color` [r, g, b] the clouds.
  - `world_land` auto | ranges | mesas | domes | dunes | craters | spires: the landforms past a terrain's border, instead of what its own climate asks for. `world_plants` [r, g, b] tints the woods there.
  - `world_level` m: the sea of `ocean` when the scene has no Water that reaches the horizon; the tops of the `sky` floor lie 700 m under it.
  - `ring_radius` km (60; 5000 is a thin line that takes the whole sky to climb), `ring_width` km (24), `ring_heading` degrees (which way it climbs), `ring_water` 0..1. The ring's middle line runs through the terrain.
  Planets, black holes, nebulae and more hang in any of these skies (`planet`, `black_hole` ..; their `_elevation` goes down to -90, for below a station). Scripts set colours one channel at a time:
  `Lighting::SetPost("cloud_color.r", 0.8f)` or `Lighting::SetCloudColor`. Every kind but `earth` and a plain `ocean` has sky shaders of its own: the first scene that asks for them compiles them in the background
  (the plain sky shows meanwhile, a screenshot says NOT FINAL), then they come from the shader cache; a built game takes them along. All of it is scenery, as the far land is: nobody can walk there, and gravity, sound and
  breathing are the game's own. Not made: a cloud floor one can fall into (it is a picture of one; put a trigger under the map), a shadow of the ring on itself, a second near terrain bent up the ring.
- **Weather** (Window > Lighting > Weather, MCP `lighting weather=rain weather_transition=30`, `Weather::Set`): presets
  `clear, partly_cloudy, cloudy, overcast, rain, storm, snow, fog` set clouds, wind, haze, precipitation and lightning
  together; with a transition time (Play) they blend over it. **Rain / snow** (`precipitation` 0..1, `snowfall` 0 rain
  .. 1 snow): GPU particles (up to 24 576 per view) simulated around the camera: they fall at their terminal speed
  (rain 6.5-9 m/s, snow ~1 m/s with flutter), follow the wind and collide with the scene's top surfaces and walls
  through a top-down depth map of 80 m around the camera (roofs keep the ground dry). Rain that hits hard splashes back
  up as droplets (bounce height and spread grow with the impact speed); every drop that lands leaves a ring ripple on
  puddles (a 12.5 cm grid). Snow settles where it lands and melts away. Drops are lit by the sun (shadowed), the sky
  and local lights (they glint near lamps). Particles keep simulating ~4 s after the precipitation stops so the last
  drops land. Cost ~0.1 ms at 1080p. **Surfaces**: `wetness` darkens porous materials, adds a glossy film and puddles on flat
  ground; `snow_cover` whitens faces turned up; both only where rain reaches. With `auto_surfaces` (default) rain wets
  in ~1 min and dries in ~5, snow settles in ~2 and melts in ~10 (Play). **Lightning** (`lightning` strikes/min,
  needs clouds; `strike=true` for one now, held at its first flash outside Play for screenshots): a bolt, a flickering
  flash lighting the clouds from inside and the scene. **Weather field** (Play): the weather is a map, not one
  global state. Layers, bottom to top: the global weather (the last preset / transition, or the **scheduler**:
  `weather_schedule=true` + `weather_table` `{weights: {clear: 3, rain: 1}, interval: 600, transition: 60}`); **Weather
  Zone** components (Create > Weather Zone, MCP `update_entity weather_zone={radius, table}`): their own weather from
  their table, blended in over the outer quarter of the radius (horizontal), smaller zones on top; **Weather Front**
  components (Create > Weather Front, `weather_front={preset, radius, edge, speed, direction}`): a preset over a disc
  that starts at the entity and drifts with weather time (storm bands crossing the map); **overrides** from scripts
  (`Weather::PushOverride(preset, priority, seconds)` / `ReleaseOverride`: story weather that blends in and out above
  everything, higher priority wins). The camera's weather (rain, fog, wind, lightning, surfaces) is the field where it
  stands, so walking or driving between regions changes it continuously; the clouds read the field everywhere within
  24 km (a storm front's dark, raining clouds on the horizon), and rain under distant clouds shows as gray curtains.
  **Deterministic**: the scheduler's picks are a pure function of (`weather_seed`, weather time, zone): give two
  machines the same seed and `weather_time` and they see the same weather (multiplayer, saves, bug reports).
#### Weather events
- **Weather that comes over** (v0.2.44; Create > Weather Events, artifact `weather.events`, MCP `create_entity kind="Weather Events"` + `update_entity weather_events={...}`). One entity
  in the scene links the weather and the clouds: showers and storms get a place, a size, a path and a life. They form far off, show on the horizon, travel over the world and pass, or never come
  near. Everything follows from where each one is: the clouds (a storm towers to 9.5 km with its flat top carried ahead), rain hanging under it, the light, a gust before it, lightning, thunder
  that is late and quieter by its distance. Without the entity (and without an event sent by a script) nothing of this runs: the scene looks and costs what it did, with the same shaders.
  - By themselves (`generate`, default on): `every` minutes between two over any one place (120; most only pass in the distance), `weights` {rain: 3, storm: 2, cloudy: 0.5 ..: any preset; clear is a gap},
    `size` [4000, 12000] m radius, `life` 90 min, `speed` 20 m/s (which way the wind points; the clouds ride along), `calm` 15000 m round the entity where none forms, so nothing starts on top of the
    player, `storm_top` m, `seed`. A pure function of the seed and weather time: the same for every machine. Large sizes and a low `every` fill the horizon; showers of 2 to 5 km read best one by one.
  - By hand: `events: [{preset, from: degrees, distance: m | position: [x, z], radius, speed (0 = with the clouds), direction, start: s, life: s, strength}]`.
  - In Play: `lighting weather_event={preset: "storm", arrive: 300, from: 240, radius: 6000}` sends one whose rain is at the camera after so many seconds; `{stop: id, seconds: 60}` lets it fade.
    `lighting` then answers `weather_events_now`: what is where, how strong, when it is here. Step or look ahead with `lighting weather_time=`.
  - Scripts (API v42): `Weather::SendEvent(preset, seconds)` to the camera, `SendEventTo(preset, place, seconds, fromDegrees, radius)`, `StopEvent(id, seconds)`; `LookForEvents(from)` counts
    what is in sight, nearest first, then `EventPreset / EventStrength / EventPosition / EventRadius / EventDistance / EventArrives(index)`; a thunder: when `ThunderCount()` grows, `ThunderLoudness()`,
    `ThunderDistance()`, `ThunderPosition()` say how to play it (none is heard past 25 km).
  - What it costs: the sky's clouds are drawn by a shader of their own while events are in use (compiled in the background the first time, the plain clouds show meanwhile). Far ones are cheap by
    design: long steps, few light steps, no fine lumps, painted rain; drops, splashes and wet ground only exist round the camera, as before.
  - Zones, fronts and overrides keep working; events lie over zones and fronts, under overrides. With events the clouds ride a steady wind aloft, so a change of wind no longer pushes the whole sky along.
  - Kinds of world: earth, ocean, alien and sky have them; on the ring too, though those far round it are only near ones' weather (its painted far side has none) and only strikes within 12 km flash; space
    has no air: no events, and sending one answers 0.
