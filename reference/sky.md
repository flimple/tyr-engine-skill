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
  land below the horizon; `sun_disk_size` scales the sun and moon. World units are meters. Use it with auto exposure
  for day-night cycles. Cost on an RX 580 at 1080p: +0.7 ms by day, +1.3 ms at night (moon sky + stars).
- **Volumetric clouds** (Window > Lighting > Clouds, MCP `lighting`, `Lighting::SetSkyPreset`; off by default). **A whole sky in one
  call:** `lighting sky_preset=broken_deck time=18.5`. Presets: `clear` (blue, a few ice streaks), `fair` (small scattered puffs),
  `cumulus` (big white heaps), `broken_deck` (grey-based banks, bright edges, gaps), `overcast` (one closed deck), `storm` (low, dark, rolling),
  `towering` (a few thunderheads far apart), `torn` (windblown scraps), `mares_tails` (combed ice streaks), `mackerel` (fields of small high
  cells), `veil` (milky sheet, halo round the sun), `god_rays` (broken deck with beams under it). They set the clouds, the ice sheet, haze and
  wind (god_rays also light fog and shafts), not the hour or the rain. To match a picture: pick the nearest, set the time, then change one
  or two of the values below; `cloud_seed` gives another arrangement of the same sky.
  The layer (`cloud_layer` base/top, default 1500-4000 m, following the planet's curve to the horizon) is an outline from a cloud map (heaps,
  banks, how tall) eroded by 3D noise and lit by the sun (or by night the moon) through four orders of scattering, the sky and the ground:
  dark bases, bright rims, sunset colour that stays on high clouds after the sun has set below. `cloud_size` (default 1) scales the clouds,
  `cloud_detail` (default 1, 0..3) how torn their edges are, `cloud_quality` low | medium | high (default) | ultra. Design and limits:
  `docs/specs/Volumetric Clouds v2 - Design.md`.
  `cloud_coverage` 0 clear .. 1 overcast (overcast also grays the sky light), `cloud_type` 0 flat stratus .. 0.5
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
  (mackerel sky) | veil (a milky sheet with a halo round the sun), `cirrus_horizon` degrees (where the sheet is fully drawn; it thins below). Debug view
  `cloud_sphere`: a 2 km checkerboard on the cloud base's sphere (its curve toward the horizon).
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
