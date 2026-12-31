### Vegetation (batch 8)

Plants and nature props on a terrain: the **Vegetation** component lives on the terrain entity
(`update_entity vegetation={...}`; a new one starts from the temperate set). Spec: `docs/specs/Vegetation, Wind, Placement and
Interaction Feature Research.pdf`.

- **Placement** (spec 5): species rules, run in order as passes (canopy first: trees shade and block the understory).
  Each species: `kind` grass / plant / shrub / tree / rock / deadwood / aquatic, `model` (`gen:<generator>` - our own plant
  generator: pine, broadleaf, birch, palm, oak, maple, willow, acacia, cherry, jungle, corn, wildflowers, flowering_shrub, deadtree, bush,
  fern, flower, tuft, rock, log, branch, stump, kelp, seagrass, reed, lily; `broadleaf_classic`, `birch_classic`, `pine_classic`, `palm_classic`,
  `bush_classic`, `fern_classic` keep the batch 8 models - or
  a model file / `entity:#<uid>` (or `entity:<name>`, rewritten to the uid on load)), `bark` (a project folder of PBR bark maps - `material_library action=import id=pine_bark` puts one in
  `Assets/Textures/PolyHaven/pine_bark` - for its trunk and branches; `bark_size` m per tile; since v0.2.15 the tree presets name a set of their own and `update_entity vegetation` downloads the missing ones (2k; the first time ~10 s for a mixed forest); empty or missing: plain wood colour; leaves
  always get the built-in leaf texture: midrib, veins, margin, mottling, vein normals; the grown generators cut their leaves from
  their own leaf textures; rocks without a `bark` set take the terrain's own rock layer with its cracks,
  moss and lichen, v0.1.86), species presets (`{preset:"palm"}`: pine,
  broadleaf, birch, palm, oak, maple, willow, acacia, cherry, jungle, corn, wildflowers, flowering_shrub, boulder, scree, log, stump,
  branch, bush, fern, flower, tuft, reed, lily, seagrass, kelp), `rows` (m between planted rows, `row_angle` degrees: corn fields,
  vineyards, orchards; plants keep to their row's line), `density` per m2 multiplied by soft ranges of `slope`, `altitude`, `moisture`, `water` (m of
  water over the ground: land ..-0.3, reeds -0.4..0.9, kelp 2.5..14), `rock`, `drainage`, patch `noise`; `spacing`
  (no instance of this or an earlier pass closer), `cluster` (round mother plants), `shade` (-1 open sky .. 1 under canopy),
  `near_dead` (deadfall near old / dead trees), `age` classes (sapling / mature / old / dead), `scale` (with `size_power`:
  many small, few large), `align`, `sink`, `exposure` (smaller, leaning downwind on ridges), `lean`, `tint`.
  **Ecotopes** (forest, meadow, wetland, rocky, burned, shore by default) pick which species grow where, by the
  terrain's biome or painted; each has a tint, a density and a `disturbance` (more dead trees, deadfall). Every instance
  has a stable id from its species and world cell: edits elsewhere never move it, and the same seed gives the same
  forest on every machine. Placement runs in 64 m cells on worker threads round the camera.
- **Painted layers** (spec 5.5): `vegetation action=paint layer=density|ecotope|disturbance|health center radius value
  strength`, saved by `action=save_data` to `Assets/Vegetation/<name>.tveg` (the component's `data`; since v0.1.96 a scene save
  writes it too). **Grass brush** (v0.1.96): Inspector > Vegetation > Grass Brush Paint / Erase / Reset, then hold the left mouse
  button on the terrain in the Scene panel; Radius, Strength, Falloff (the outer part that fades) and ticked layers Density (x 0..2),
  Length (x 0.25..4 of `grass_height`), Height (0 lying, 0.5 as `grass_tilt` says, 1 upright) and Width (x 0.5..2); Ctrl+click picks
  the values under the cursor, a stroke is one undo step. MCP `vegetation action=paint_grass center radius strength falloff
  mode=paint|erase|reset density length height_value width` (only the given layers change). The painted grass is its own RGBA8 layer
  per terrain cell in the same `.tveg` (a `TGRS` block after the layers; older files load without it), so painting never re-places trees.
- **Drawing** (spec 3, 10): GPU culled per view (frustum + distance), indirect instanced draws, a depth pre-pass before the
  lit pass. Trees have four meshes: full detail to `lod_distance` (20 m), reduced (needle / leaf cluster cards) to 6x, crown
  cards per branch to 12x, then a hull proxy of the crown (~100 triangles, its mean colour); the distances scale with the
  view's zoom (a 10 deg scope keeps detail 5x further out). Shadows use the reduced / far meshes. With `lighting ray_tracing` on, trees, shrubs, rocks and deadwood within 150 m are in the traced scene too (reduced mesh, crown cards past 60 m, their mean colour): their shadows and reflections are traced. **Grass** is made on the GPU per blade round the camera (`grass_density` blades / m2,
  `grass_range`, `grass_height`, `grass_color`, `grass_ecotopes`): no instances stored; none grows where a dig carved the ground away.
  Blades (v0.1.66 / v0.1.96, grass research; shape after the GDC talk "Procedural Grass in Ghost of Tsushima") are cubic Bezier ribbons: the tip
  leans by `grass_tilt` (0 upright .. 1 lying, +-40 % per blade), the blade arches by `grass_bend` (it keeps its length, so it stands
  lower), clumps of about 1.3 m gather or spread their blades and share height and colour by `grass_clump`; root width `grass_width`
  (0 = 3 cm per 0.45 m of height), colour from `grass_color` low on the blade to `grass_tip_color` at the tip, sunlight through the blades
  by `grass_translucency`. `grass_style` lawn|meadow|lush|dry sets all of these (and density, height, stiffness) to a look; `lush` is tall
  wide arching blades with bright tips. Blades have bent (rounded) normals, darker towards the root; in the camera's pass a
  blade seen edge-on turns part way towards the eye and none gets thinner than a pixel, so a dense sward reads as volume, not cards.
  Each blade has its own stiffness and phase (`grass_stiffness` scales them); a bent blade keeps its length, so it gets lower.
  Weather layers follow the scene's `wetness`, `snow_cover`, `temperature`: wet blades darken, gloss and droop; snow loads them
  (they hang and the wind moves them less), whitens their upper parts and hides `grass_snow_burial` m of each (short ones vanish);
  frost greys them from about 1 C down. `grass_drips` 0..2: water drips from wet blade tips while it rains (GPU particles, capped).
  `grass_shadows` 0 off, 1 near blades in the first sun cascade, 2 every blade in the first two. `grass_debug` off|wind|interaction|weather
  colours the blades: wind (blue calm .. red 15 m/s, green gusts), interaction (red bent, green crushed, blue cut), weather (red wet,
  green snow, blue frost).
- **Grown trees and cut-out leaves** (v0.1.95, `docs/specs/Rigged Trees, Wind Physics and Plant Variety - Design.md`): oak, maple,
  birch, broadleaf, willow, acacia, cherry, jungle trees, pines and bushes are grown in orders (trunk and leaders, limbs, branches, twigs), each
  child leaving its parent on a golden-angle spiral, its radius from the pipe model and its start inside the parent (closed joints).
  **Branches bend** (v0.2.33): the leaders part one after another up the trunk, one of them carrying it on; a branch leaves close along
  its parent and arcs out (a collar at the joint), bows under its own weight, turns its end up to the light, wanders slowly to all sides, turns a
  little aside wherever a child leaves it, and steers out of its neighbours' shade into open space (a grid of how shaded each part of the
  crown is). Each species has its own share of these (`PlantGrow.inl`, `GLevel`: `lift`, `sag`, `wander`, `crook`, `light`): oaks crooked,
  maples smooth rising arcs, birches rising with hanging ends, cherries wide low boughs with their tips up, acacias zigzag under a level
  umbrella, willows arching over and hanging. Pines: looser whorls, young boughs climbing, old ones bowed with upturned ends, a few dead
  stubs under the crown; dead trees keep bent, snapped boughs. A tube gets its rings where it bends, none on straight stretches. Leaves are cards cut out by the species' own generated leaf texture
  (lobed oak, palmate maple, serrate birch, ovate cherry, lanceolate willow, acacia pinnae, palm leaflets, maize, fern pinnae, blossoms,
  daisy, poppy, cornflower, buttercup, lavender), folded along the midrib, fronts out of the crown and normals bent toward the crown's
  sphere (a crown lit as a volume), with a twig cluster card under them; reduced LOD = twig cluster cards, far = a cluster card pair per
  branch, then the hull / impostor (the hull is a closed surface in the crown's own colour, a cherry's pink; v0.2.33: a leaf's cut-out had left it in rags). Flutter is 0 where a leaf meets its twig (leaves never drift off: the old palms' "floating" leaflets).
  Rig: trunk 3 bones, a bone per leader and limb, then the longest branches, up to 64; each bone carries the leaf area hanging off it;
  willow curtains and jungle lianas are rope chains (`VegBone::chain`). Palms are rebuilt: 24-32 fronds in two tiers plus hanging old
  ones, 64-80 leaflet pairs in a V on the rachis surface, a sheath round the crown, two bones per frond. Corn: a jointed stalk, arching
  ribbon leaves, a tassel and ears, in rows; wildflowers: patches of mixed daisies, poppies, cornflowers, buttercups and lavender.
- **Wind physics on near trees** (v0.1.95, artifact Viðr `vegetation.vidr`): the nearest `hero_trees` (default 32 on high; 0 / 12 /
  32 / 64 by tier) trees, shrubs and palms within `hero_range` m are simulated on the CPU: every bone a damped spring about its pivot,
  natural frequency from its length (f = 2.55 L^-0.59), drag ~ U^1.3 on the air velocity relative to the moving branch (gusts cross
  the crown, it lags and settles; the mean lean equals the parametric one), a child whipped by its pivot's acceleration; characters'
  push / sweep capsules, awake Jolt bodies near the tree and `vegetation action=shake` / `Vegetation::Shake` push branches.
  `vine_physics`: strands hang on the rope solver (XPBD chains, drag, capsule colliders), pinned to their branch as it moves. A tree
  entering the set starts from the parametric pose and blends in; leaving, it blends back over 1.5 s. The rest of the near trees sway
  with a calmer parametric wind (one coherent phase per tree travelling along the wind; no per-branch random phase, no sideways rock in
  calm air). `vegetation action=physics` reports heroes, strands, bones, contacts, leaves shed and CPU ms.
- **Falling leaves and petals** (v0.1.95): near trees shed in gusts (species `shed` per second per tree at 10 m/s x the component's
  `leaf_fall`; cherry and flowering shrubs shed petals): GPU particles that drift with the wind, flutter side to side and tumble as they
  fall, lie on the ground 15-25 s and fade (8,192 shared with chips, clippings and drips).
- **Wind** (spec 4): a wind map over 512 m round the camera from the scene's wind (`lighting wind_speed`,
  `wind_direction`) with travelling gusts; small plants bend in the shader (`stiffness`, `frequency`, `flutter`); trees
  sway per branch bone (`wind_detail` 2+); gusts / vortices / blasts (`vegetation action=gust`, `Vegetation::Gust`).
  The ground steers the wind (v0.1.66, `wind_terrain` 0..1, default 1): faster over crests and up windward slopes, slower in
  hollows and on lee slopes, and partly turned along the contours where it is steep (`vegetation action=wind` and
  `Vegetation::WindAt` read the same field).
  Plants sway about their lean, not about upright: in strong wind the oscillation is a fraction (~35 %) of the steady bend, so a
  storm keeps trees bowed downwind (gusts bow them deeper) and they never swing back to the windward side; in light air they drift
  gently about upright. Under water the wind has no effect: aquatic plants lean only with a real current, and in still water stand
  upright, rocked to and fro by the passing waves' surge (fading with depth) and a slow drift (`buoyancy`: kelp stands and leans long).
- **Interaction** (spec 7): `Vegetation::Push(p, radius, strength, velocity)` bends and crushes plants, `Cut(p, radius, height)`
  mows grass (regrows); `interaction` 0..3 sets the buffer resolution (64 m round the camera). Since v0.1.66 the bend is a damped
  spring per texel (`push_spring` Hz, default 1.2; `push_damping` 0..1, default 0.35): held down while something overlaps it, it
  springs back once that has passed, whipping on along the mover's velocity and overshooting a little; crushed grass still rises
  slowly, so trails stay. `Vegetation::Sweep(a, b, radius, strength, velocity)` (MCP `vegetation action=sweep from to radius
  strength velocity`) presses a capsule swept from a to b this frame: a character's legs between two updates, a sword swing, a
  rolling body. Rain drops knock the blades a little. Physics bodies are meant to call the same sweep per contact once the
  physics engine reports them.
- **Felling** (spec 8): `Vegetation::Nearest(p, maxDistance, kinds)` -> a `Plant` (stable `id`, position, species, age,
  kind, state); `Vegetation::Damage(plant, amount, direction)` moves a fellable tree through instance -> interactive ->
  cutting -> falling -> settled: it falls with a pivot at the cut, the stump stays. Felled trees are saved as deletion
  records when Play stops (`Saved/<scene>/vegetation.tfell`) and stay gone next session.
- **Tiers** (spec 11, separate sliders): `quality` low..ultra sets `draw_scale`, `density_scale`, `wind_detail`,
  `interaction`, and (v0.1.66) `grass_shadows` / `grass_drips` (off, off, near / some, all / many); games change them at runtime
  with `Vegetation::Set("quality", 1)` etc. (`Get` reads them; also `"impostors"` 0 / 1, `"grass_shadows"`, `"grass_drips"`,
  `"grass_debug"`, `"grass_stiffness"`, `"grass_snow_burial"`, `"wind_terrain"`, `"push_spring"`, `"push_damping"`). Far shadows from scripts: `Lighting::SetPost("shadow_far_distance", 2000)`.
- **Impostors** (v0.1.48, terrain / forest update, spec B; `update_entity vegetation={impostors:true}`, on by default): every tree mesh set is
  baked once per session (30-80 ms) from 8 x 8 directions over the upper hemisphere (hemi-octahedral) into an albedo + coverage
  atlas and a normal atlas; past the crown-hull distance a tree is one quad showing the view nearest its direction to the camera,
  lit with the baked normals, leaning with the wind (far wind warp), and casting its shadow from the view toward the sun.
  Set `TYR_IMPOSTOR_DUMP=<folder>` to write the atlases as PNGs.
- **LOD transitions** (v0.1.50, spec B6): over the last 8 % before each switch distance (near mesh -> reduced -> crown cards ->
  hull / impostor) a plant draws at both levels with complementary dither (the GPU cull writes it into both lists; TAA blends
  it): no popping. `vegetation stats` visible_drawn counts plants that are fading twice.
- **MCP**: `vegetation action=stats|wait|place|grass|paint|save_data|push|sweep|cut|gust|wind|fell|reset_felled`; `place rect=`
  runs the CPU reference placement and compares its ids with the live placement; `get_entity` -> vegetation.state.
