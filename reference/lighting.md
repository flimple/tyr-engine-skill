### Lighting: camera, exposure and post effects

- **Pipeline**: linear HDR (4x MSAA, RGBA16F) → tonemapped to the screen. Window > Lighting (or MCP `lighting`)
  holds the scene's settings, saved with the scene: procedural sky (zenith / horizon / ground colors, intensity;
  also the background), Ambient (how much the sky lights surfaces), Exposure (EV) and the tonemapper (ACES filmic,
  AgX, PBR Neutral, None). Debug views: "Light count" (lights touching each pixel), "Shadow cascades" (red, green,
  blue, yellow = sun cascade 1-4; gray = past the shadow distance).
- **Auto exposure** (Window > Lighting > Camera, MCP `lighting auto_exposure=true`, `Lighting::SetAutoExposure`; off
  by default): a histogram of each frame's brightness (40th–95th percentile) steers the exposure toward middle gray,
  adapting over time (`adapt_speed` = to a brighter view, to a darker view, per second; default 3, 1) within
  `auto_exposure_range` (EV, default -6..6). The meter is low-passed over ~3 s and the exposure only moves once it is
  0.5 EV off (then all the way): waves, swells or foliage passing the view don't make the image (the sky) pulse.
  At night it aims `night_key` EV under middle gray (default 1.5, faded in over civil twilight; 0 = metered like day): a
  night stays a night instead of turning into gray dusk (`Lighting::SetPost("night_key", 2)`).
  Exposure stays as a compensation on top. Screenshots start settled. Metering (`metering`): `average` (default),
  `center` (center-weighted, falling to ~1/16 at the corners) or `spot` (the middle 10% of the image height).
- **Camera model** (batch 6; Window > Lighting > Camera, MCP `lighting aperture= iso= shutter_angle= sensor_width=`,
  `Lighting::SetCamera(aperture, iso, shutterAngle)`): one virtual camera. In manual exposure (auto exposure off) its
  aperture, ISO and shutter angle set the brightness like a real camera: f/8, ISO 100, 180 deg = 0 EV; each stop more
  light +1 EV (f/5.6, ISO 200, 360 deg), on top of Exposure. Auto exposure picks its own (like a camera's auto mode).
  The same values drive depth of field (aperture, sensor width + field of view = focal length) and motion blur
  (shutter angle) as those land. `lighting` returns `camera_ev`. Debug view `exposure`: the exposed image in stops from
  middle gray (blue -4, green 0, red +4, white clipped; one-stop bands).
- **Art styles** (v0.2.45, batch 18; artifact `render.art_styles`, one gem per look: `evoke id=art.oil_paint`; Window > Lighting > Art Style; MCP
  `lighting art_style=`; scripts `Lighting::SetPost("art_style", 6)`, 0 = none, then in the order below): the finished picture painted or inked again,
  stroke by stroke, in any scene as it is. Paint: `oil_paint` (short upright dabs), `impasto` (thick broad strokes with bristle ridges). Ink on paper:
  `sponge` (round blots), `sharp_cutoff` (two tones, rough edge), `directional_strokes` (engraving lines along the form), `cross_hatch`, `stipple`
  (dots), `contour_ink` (wandering marbled lines), `ink_wash` (black with a grey wash).
  Knobs: `art_stroke` size, `art_tone` (+ lighter: less ink), `art_color` (0 ink on paper .. 1 the ink style over the scene's own colours; for paint 0 =
  grey), `art_outline` px, `art_ink` / `art_paper` colours, `art_amount`. For one place only (a dream, a painting one walks into) put the same keys in a
  post volume. Ink reads the light, not the colour, and sets its middle tone from the whole picture, so it fits day and dusk as it is.
  Strokes lie in each object's own space, so they stay on what moves or is animated; plants, water and the sky carry them in the world. They keep their
  size on screen. Menus and HUD stay plain; grain and vignette go on top. The first use of a look compiles its shader (a few seconds, the plain picture
  meanwhile; built games bring them ready). Costs 0.6 to 3 ms at 720p, 1.4 to 5.4 ms at 1080p (paint most, wash and lines least).
- **Film and lens** (batch 6; Window > Lighting > Film and Lens, MCP `lighting grain= grain_size= grain_fps= vignette=
  chromatic_aberration= lens_distortion= letterbox= sharpen= halation=`, scripts `Lighting::SetPost("grain", 0.3f)`; all
  off by default): one pass on the display image after TAA / DLSS / FXAA, so the upscaler never sees grain. Grain
  (strongest in shadows and mid-tones, size in pixels at 1080p so it matches at any resolution, `grain_fps` 24 for a film
  cadence), vignette, chromatic aberration (red / blue pulled apart towards the edges), lens distortion (+ barrel,
  - pincushion; the corners stay in frame), letterbox (bars down to an aspect ratio, e.g. 2.39), contrast-adaptive
  sharpening, halation (film's red-orange rim round very bright lights, before the tonemap, from the bloom chain). The
  dither is replaced by the grain when grain is on (never both).
- **Motion blur** (batch 6; Window > Lighting > Motion Blur, MCP `lighting motion_blur= motion_blur_camera=`,
  `Lighting::SetPost("motion_blur", 1)`; off by default): blur length = one frame's motion x `shutter_angle` / 360 x
  strength, so it follows the camera model (180 deg = half a frame; at 30 fps it is twice as long as at 60, like film).
  Per-object (moving and skinned meshes, water) and camera motion from the TAA's motion vectors (needs `taa`, or DLSS);
  `motion_blur_camera` scales the camera's own share (0 = turning stays sharp, moving objects still blur). Tile-max /
  neighbour-max velocities and a 12-tap depth-aware gather (McGuire 2012) on the linear HDR scene (with its fog and
  clouds), before bloom. Camera cuts don't blur. ~0.44 ms at 720p with the whole frame moving (RTX 4050 Laptop).
  `screenshot measure_motion=entity target_entity=` (moves it along its own +X: a car's front) / `orbit` / `cut` with `image_after_motion=true` shows it.
- **Color grading** (batch 6; Window > Lighting > Color Grading, MCP `lighting white_balance= tint= saturation= contrast=
  lift=[r,g,b] gamma=[r,g,b] gain=[r,g,b] grade_lut= lut_strength= auto_grade=`; scripts `Lighting::SetPost("saturation",
  .5f)` for the single values): white balance, contrast (round middle gray, in stops) and saturation on the exposed
  scene before the tonemap curve; lift / gamma / gain on the display image after it; then an optional LUT. `grade_lut`
  takes an image strip N^2 x N (e.g. 1024 x 32: blue = slice left to right, red within a slice, green top down) or a
  `.cube` 3D LUT (converted to `<name>.lut.png` beside it); `grade_lut_identity="Assets/Luts/Neutral.png"` writes the
  neutral strip to grade in any image editor. Saved with the scene and cooked into game builds. `auto_grade` adds a
  time-of-day and weather grade, blended as parameters as they change: warmer golden hours, cooler and less colourful
  nights, grayer and flatter storms. Per-place grades come with post volumes.
- **Lens flares** (batch 6; Window > Lighting > Camera, MCP `lighting lens_flares= flare_lights= flare_streak=`,
  `Lighting::SetPost("lens_flares", 1)`; off by default): the sun (the moon at night) and the `flare_lights` local lights
  whose light reaching the camera is strongest get a glow with a starburst (`aperture_blades`), ghosts tinted by the lens
  coating along the line through the image centre, a faint ring, and with `flare_streak` an anamorphic streak. Spot
  lights flare only when they face the camera (headlights dim turning away), area lights only from their front.
  Visibility: 12 depth samples over a disc round each source (a roof edge or leaves fade it gradually), the sun also
  through the clouds; faded out past the image edge. Drawn into the linear scene before bloom, so it follows exposure;
  each source's exposed brightness is capped so no light blinds the player. ~0.1 ms.
- **Ray traced lighting** (batch 6 step 13; Window > Lighting / MCP `lighting ray_tracing=off|shadows|reflections|full
  rt_reflect_roughness=`, scripts `Lighting::SetPost("ray_tracing", 3)`; Direct3D 12 with DXR 1.1 and Shader Model 6.6,
  else it logs why and stays off): a thin prepass (depth, normal, roughness - wet puddles included) and inline ray
  queries against the scene's acceleration structures (a BLAS per mesh, built once; a TLAS of every opaque, non-skinned
  mesh rebuilt each frame). `shadows`: the sun's visibility traced per pixel (one ray in the sun's disc, temporal AA
  averages the penumbra) - exact contact shadows with no cascade distance; `reflections`: surfaces smoother than
  `rt_reflect_roughness` (default 0.45) reflect the traced scene - also what is off screen - shaded at the hit (material
  colour and texture, the sun with a shadow ray, the sky's light, emission: lit windows and neon show); rougher surfaces keep
  screen-space / probe reflections. Hybrid (v0.1.15): where the screen holds the reflected point (and SSR is on), the screen's
  reflection is used - it carries every local light, which the traced hits don't shade yet; the rays fill the rest. One ray per pixel, reconstructed over frames (v0.1.10: reprojected history clamped to
  the neighbourhood of this frame's rays, ~8 frames; no ghosts, thin bright reflected edges stop crawling). Glass and other transparents aren't in what the rays see; skinned meshes neither yet.
  Debug views `rt_reflections`, `rt_shadows`. Debug view `clay` (v0.1.23): every surface grey, untextured, with its
  geometric normal, lit as usual: judge shapes and silhouettes apart from materials (terrain edges, LOD). `TYR_DRED=1` logs what the GPU was doing if it ever hangs.
- **Post quality tiers, A/B and post debug views** (batch 6; Window > Lighting > Debug, MCP `lighting post_quality=
  low|medium|high|ultra bypass=[...] debug_view=`): `post_quality` (default ultra; a post volume or a script can set it)
  scales the post effects: high - bloom 6 mips, up to 32 flaring lights, motion blur 8 taps, depth of field with fewer
  samples; medium - 5 mips, the sun + 4 flares, 6 taps, coarser depth of field, no halation / colour fringes, 16 cookie
  layers, fog beams 10 steps; low - 4 mips, sun flare only, 4 taps, no depth of field / halation / fringes / sharpen /
  lens dirt, 4 cookie layers, no fog beams. `bypass` (A/B, editor session only) switches effects off in every view to
  find the one washing out or smearing the image: bloom, auto_exposure, grade, flares, motion_blur, depth_of_field,
  film, screen_effects, fog, beams, taa, clouds, halation, lens_dirt; and shadow_reuse, a speed-up: with it named the two far
  sun shadow cascades are drawn every frame (compare the picture, or the average frame time: a median hides it). Post debug views: `velocity` (motion vectors),
  `coc` (depth of field), `bloom` (the chain alone), `flares` (alone on black), `reactive` (TAA's reactive mask),
  `clipping` (magenta = clipped / at the HDR peak, blue = crushed black).
- **Reactive mask** (batch 6, automatic with TAA): the scene before transparents and particles is kept; where they
  changed a pixel (rain, spray, glass, smoke) temporal AA keeps less history there, so they don't smear or leave trails.
- **Post volumes** (batch 6; Inspector > Add Component > Post Volume, MCP `update_entity post_volume={size, global,
  priority, blend_distance, weight, settings: {key: value}}`, scripts `Entity::SetPostVolumeWeight`): where the camera is
  inside the box (or everywhere when `global`), the volume overrides any camera / post setting of the `lighting` tool
  (`saturation`, `white_balance`, `lift: [r,g,b]`, `vision_mode: "thermal"`, `damage`...), blended as parameters by its
  weight and fading over `blend_distance` metres outside the box; volumes blend lower priority first, so a higher one
  wins. On / off settings switch at half weight. Per-place grades (a tunnel's sodium look, an interior), weather or
  gameplay looks; scripts fade a volume's weight. `null` for a key removes it.
- **Gameplay screen effects** (batch 6; Window > Lighting > Screen Effects, MCP `lighting damage= stun= impairment=
  wet_lens= wet_lens_rain= heat_haze= flash= flash_decay= vision_mode= screen_effects=`, scripts `Lighting::SetPost`):
  `damage` (red vignette beating like a pulse, drained colour, fringes), `stun` (smeared toward the middle, a ghost image),
  `impairment` (slow wobble, double vision, wandering colour), `wet_lens` (drops that refract the image and running drops
  with trails; `wet_lens_rain` wets the lens with the rain), `heat_haze` (shimmer that grows with distance), `flash`
  (whites out, the dimming lingers as it fades by itself at `flash_decay` per second: set it to 1 on an explosion),
  `vision_mode` night_vision (amplified green phosphor in a round tube, noisy) / thermal (the scene's light on an iron
  palette - an approximation: objects carry no temperature yet). `screen_effects` is the player's setting (0..1, an
  options-menu / accessibility slider) scaling them all; caps keep stacked effects readable (image movement at most
  1.2 % of the height, colour drained at most 80 %, vignette at most 70 %); the HUD is drawn after them.
- **HDR output** (batch 6; Window > Lighting > HDR Output, MCP `lighting hdr_output=off|auto|hdr10|scrgb paper_white=
  peak_brightness=`, scripts `Lighting::SetPost("hdr_output", 1)` for an options menu): the built game's window presents
  HDR10 (PQ, Rec. 2020, 10-bit) or scRGB (linear FP16); `auto` picks HDR10 when Windows runs the display in HDR, else SDR.
  The picture is the graded SDR image with its highlights given back up to the peak (`peak_brightness`, 0 = the
  display's reported maximum): mid-tones look the same in SDR and HDR, diffuse white and the game UI sit at
  `paper_white` (default 200 nits). The UI is drawn after the upscaler into its own overlay and composed at paper
  white. A display / swap chain that refuses the mode keeps SDR (logged once). The editor stays SDR; `screenshot
  hdr_output=hdr10 [display_peak=]` renders a frame as the game would and reports its nits (max, 99.9 %, median, share
  above paper white; the PNG is an SDR preview). Games: `--hdr-output 0-3` on the command line overrides the scene's
  setting (with `--benchmark`, the JSON reports the output used).
- **Shaped lights: cookies, IES profiles, textured area lights, beams** (batch 6; Inspector > Light, MCP
  `update_entity light={cookie:, ies:, cookie_frames:, cookie_fps:, cookie_frame:, volumetric:}`): a spot light's
  `cookie` image is projected through its cone (gobo: blinds, leaves, a flashlight pattern; its corners reach the cone's
  edge); a point light's is a panorama round the light's up axis (u round it from the forward axis, v from straight up
  down: cages, lamp shades); an area light's is the emitter's own texture (billboards, screens, windows), lighting the
  surfaces in front with its colour structure: a lobe-wide mip of the image where each surface's LTC lobe points
  (Heitz et al. 2016), sharp close to it and on glossy floors, blurred far away. `cookie_frames` (1..16) reads the image as
  a flipbook of frames side by side, played at `cookie_fps` or held at `cookie_frame` (police patterns, TVs, fire;
  scripts: `Entity::SetCookieFrame/SetCookieFps`); every frame stays on the GPU (no uploads while it plays). `ies` takes
  an `.ies` (LM-63) photometric file, converted to `<name>.ies.png` beside it (rows: 0..180 deg from the light's forward
  axis = the profile's nadir; columns: round it, 0 deg = the light's right axis); point a street light down and the
  profile throws its light toward the light's right. Light shape is also applied to rain / snow drops, and lens flares use
  it (a light whose profile points away from the camera flares less). `volumetric` (default on): the light shines into
  the volumetric fog (beams, shaped by the cookie / IES and blocked by its shadow map); needs `lighting fog=true`. Local
  lights in the fog march their own 24 steps over the first 96 m. Images up to 32 layers in view at once (256 px each,
  mips; a flipbook's frames count). Images and profiles are cooked into game builds. The sun's cookie is the clouds'
  shadow map.
- **Lens dirt** (Window > Lighting > Camera, MCP `lighting lens_dirt= lens_dirt_texture=`; off by default): smudges on
  the lens that glow only where very bright light falls (lamps, the sun) through the bloom's blur; built-in smudges or
  an image (bright = dirt).
- **Depth of field** (batch 6; Window > Lighting > Depth of Field, MCP `lighting depth_of_field=true focus_distance=
  aperture= aperture_blades= focus_speed=`, `Lighting::SetPost("depth_of_field", 1)`; off by default): blur by distance
  from the camera model like a real lens - the focal length comes from `sensor_width` and the view's field of view (a
  60 deg view on full frame is a 17.5 mm wide angle: deep focus; 25 deg is ~80 mm: shallow), the f-number from
  `aperture`. `focus_distance` in metres, 0 = auto focus on the middle of the frame, easing to a new distance at
  `focus_speed` (rack focus from a script: `SetPost("focus_distance", d)` each frame). Bokeh is a polygon with
  `aperture_blades` sides (0 = round); blurred things in front spill over sharp ones behind, the background never bleeds
  over a sharp subject. Half-resolution gather (~85 taps on a golden-angle spiral, Gustafsson 2018) on the linear HDR
  scene, before motion blur and bloom; max blur ~5% of the image height.
- **Post settings from scripts**: `Lighting::Post(key)` / `Lighting::SetPost(key, value)` read and set any batch 6
  camera / post setting by its MCP key (enums by index, switches 0 / 1; clamped to the key's range).
- **Camera cuts**: a view drops its temporal history (TAA, motion blur) when the camera jumps over 25 m or turns over
  60 degrees in one frame (teleports, switching cameras), or when a script calls `Lighting::CameraCut()` (cuts between
  cameras close to each other), so the old shot never smears into the new one.
- **Bloom** (Window > Lighting > Camera, MCP `lighting bloom=true bloom_intensity=`, `Lighting::SetBloom(intensity)`;
  off by default): very bright light (sun, emissive materials, lamps) spills into its surroundings; the halo keeps the
  light's color where its center clips to white. Intensity 0..1 (default 0.04) is the share of the blurred image
  blended in, so the total light is kept. `bloom_radius` (0.2..1, default 0.6): each wider blur level weighs that much of
  the next smaller one, so the glow hugs bright sources (1 = every level equal: a frame-wide veil that grays the blacks). Cost ~0.1 ms (auto exposure) and ~0.4 ms (bloom) at 1080p on an RX 580.
