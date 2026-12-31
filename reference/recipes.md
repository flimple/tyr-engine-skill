## 9. Recipes

- **Find where something is** (a feature, a setting, the script that moves the door, the node that sets the colour): `project_graph action=find query="door"` → `neighbors id=...` (what it calls, which entities run it) → read only the lines at `at` (or `open id=` to show the user).
- **Use an engine feature** (sky, water, terrain, trees, physics, effects, UI): `list_artifacts` → `evoke id=water.ocean
  preset=storm params={"quality":"medium"}` → edit what it made (`update_entity water={...}`, `lighting ...`) → `screenshot`.
  A raft-like game: `evoke water.ocean medium_quality` + `clouds.volumetric` + `weather.system`, then its own shader. Check `present`
  first for once-per-world artifacts (a second ocean or cloud layer is rarely meant).
  Third-party gems: `evoke id=<gem> preset= params= save_gem="Red oak"`, or JSON files in `Assets/Gems/<name>.tgem` with `{artifact (the one it sits on, or any
  gem's id), id, name, group, description, edit, icon, status, once, presets: {default:{var:value}}, steps:[{tool, args}], version, notes:[{version, date,
  notes:[{text, image}]}]}` (`"${var}"` = a preset variable, `"$entity0"` = the first entity a step created; `image` = a picture path relative to the project,
  newest version first; a `.jpg` of the same name beside the file is its picture in the window). A cut of an engine gem needs no steps: `{artifact, id, name,
  from: "vegetation.species", vars: {species: [{preset:"oak", name:"red_oak", tint:[1,0.5,0.3]}]}}` (`look` / `looks` take some of its presets).
  The same JSON without `artifact` in `Assets/Artifacts/<name>.tevocation` is an artifact of its own.
  Engine side: recipes (presets, steps) are in `src/editor/Artifacts.cpp`; `src/editor/Gems.cpp` sorts them into artifacts and gems, once per name, with `status`
  for unfinished ones. A new recipe shows as an artifact of its own until it is sorted in. Ids never change: a renamed or moved one keeps its old id working.
  **Every artifact has its own version and patch notes, a picture per note** (Tyr Artifacts > Patch notes; `list_artifacts id=` gives
  `version` + `latest`, `notes=true` all versions). Engine artifacts: `docs/artifacts/notes.json` (each note names the benchmark
  image its picture is cut from; `python tools/make_artifact_previews.py` writes them; the build fails when an artifact has no
  version or a note no picture). When a change ships in an artifact, add a version there (minor for features, patch for fixes).
- **Place and arrange objects**: `create_entity` / `instantiate_model` → `update_entity` (position, rotation,
  parent) → `screenshot view=orbit target_entity=<id>` to check → `save_realm`.
- **Restyle something**: `get_entity` to see its materials → `set_material unique=true base_color=[r,g,b,a] roughness=…`.
- **New gameplay behaviour**: `create_script class_name=X` → edit `Assets/Scripts/X.cpp` → `compile_scripts` (fix
  errors) → `update_entity add_scripts=["X"] script_fields={...}` → `play action=play` → `advance_time seconds=2`
  → `screenshot view=game` + `get_console` → `play action=stop`.
- **Custom surface** (water, force field, dissolve, scrolling lava): `shader_graph_nodes` → `write_shader_graph
  path=Assets/Shaders/X.tshader graph={...}` → `set_material id=<entity> unique=true shader_graph=Assets/Shaders/X.tshader
  graph_params={...}` → `screenshot` to check.
- **Behaviour as a graph** (when the user wants visual scripts): `visual_script_nodes filter=…` → `write_visual_script
  path=Assets/Scripts/X.tgraph graph={...}` (fix reported problems) → `compile_scripts` → `update_entity
  add_scripts=["X"]` → test in Play as above → `open_visual_script` to show it.
- **A cutscene** (v0.1.92, server `tyr-saga`): `saga_project action=new name=Ambush kind=cinematic` → `saga_camera action=create
  position=[..] look_at_entity=Hero` (twice: a wide and a close-up) → `saga_camera action=cut camera="Saga Camera" start=0 end=4 blend_in=1`
  and the close-up from 4 to 8 with `blend_out=1.5` (back to gameplay) → `saga_track action=add kind=animation entity=Hero` +
  `saga_section add track=1 clip=Assets/Animations/Draw.tanim start=1 end=3 blend_in=0.3 blend_out=0.3` → dialogue:
  `saga_track add kind=audio` + `saga_section add sound=Assets/Audio/Line1.tsound subtitle="..." speaker=Hero start=2 end=5` →
  `saga_track add kind=post` + `saga_key set channel=letterbox keys=[[0,2.39]]` → `saga_transport action=frames count=8` to check →
  `saga_project action=save` → `create_entity kind="Saga Player"` + `update_entity saga={saga:"Assets/Sagas/Ambush.tsaga"}` → `play`,
  `saga_runtime action=list`. A script ends gameplay input while `Saga::AnyPlaying()` and waits for `Saga::PollEvent(h) == "draw"`.
- **Animated menu** (motion graphics): `saga_project action=new kind=motion name=TitleIntro` → `saga_motion action=bind
  document=Assets/UI/Title.tui` → `saga_motion action=key widget=Logo channel=opacity keys=[[0,0],[0.6,1,"ease","out_cubic"]]` and
  `channel=offset.y keys=[[0,60,"ease","out_back"],[0.8,0]]`, a staggered `Buttons` the same → `saga_motion action=frames` →
  `saga_project action=save`; play it with `Saga::Play("Assets/Sagas/TitleIntro.tsaga")`, or `saga_motion action=export animation=intro`
  and `UI::Play("Title", "intro")`.
- **Sound for a scene** (v0.1.80, server `tyr-audio`): `audio_project action=new name=Door` → `audio_library action=search query="heavy
  wooden door"` → `action=download id=` (credited by itself; or `audio_import path=... place={track:0,start:0}` for a file you have) →
  `audio_sample edit` / `slice`: trim to the hit, fades, layer transient + body + tail from several takes → `audio_render action=analyze` (peak
  under 0 dB, loudness, onset) → `audio_project action=save` → `create_entity kind="Audio Source"` and `update_entity
  audio_source={sound:"Assets/Audio/Door.tsound", spatial:true}` → `play` and `audio_game action=state`.
  Realistic by default (user 2026-12-22): real recordings, nothing synthetic, beepy or pixel-like unless the user asks. Freesound is the best
  library: with no key set, ask the user for their free API key (`audio_library action=set_key`). Time sounds to the event (steps on the
  foot's contact, a latch before the swing), give the space its sound (Audio Zone reverb, occlusion), avoid repeats (Audio Source `variants`,
  `pitchJitter`, `volumeJitterDb`). Music: patterns on channels (`audio_channel add`, `audio_pattern steps`) arranged with `audio_playlist`,
  `audio_music add_layer` / `add_segment`, then `Music::Play` and `Music::SetIntensity` from a script.
- **An NPC** (v0.1.94): `navigation action=settings` (profiles, baked or dynamic) → `navigation action=bake`, then save the realm → `ai
  action=add id=<character> preset=guard|villager|animal|companion` (adds the Nav Agent) → an `ai_target` on the player, `ai_spot`s for places
  to use → `ai action=tree_save` for your own `.tbt` trees. Check with `navigation action=path`, `navigation action=debug_view
  show=["mesh","paths","agents"]` + a screenshot, then Play and `ai action=get` (awareness, tree).
- **Character with skeletal animation** (v0.1.79, server `tyr-animation`): `anim_editor action=open id=` → `rig create_skeleton` and
  `rig bind_skin` when it has no bones → `anim_clip edit` to key poses (check with `anim_editor view count=6`) → `anim_graph set` for idle /
  walk / run on a `speed` parameter → `anim_graph assign` → `Animation::SetFloat(e, "speed", v)` from a script.
- **Character with animation**: `instantiate_model` → `get_entity` (root) to read `animator.clips` →
  `update_entity animator={clip:"Run", playing:true}` or `entity.PlayAnimation("Run")` from a script.
- **Model something** (a table, a cabin, a rock): a **genuine mesh**, not an assembly of primitives - build it with
  `model steps=[...]`, one call per material: lathe turned parts (`revolve`), sweep mouldings, frames and rails along
  their path (`sweep`, `tube`), loft towers and chimneys (`loft`), bevel every box (`box bevel=`), cut openings and sawn
  ends (`cut`), carve where parts sit on each other (`carve`: a log's notch wraps the crossing log), roughen wood and stone
  (`displace`), repeat with `array` / `mirror`. Iterate with the same `path` (rebuilt in place; the steps stay in
  `<name>.tmodel`). Then `screenshot mode=wireframe` and `mode=shaded` (from 1-3 m and from afar) → `check_meshes` →
  place it by measuring (`terrain_query raycast`, the bounds of what holds it) → `check_placement` → textures:
  `material_library action=search query="oak planks"` → `action=import id=... resolution=4k` → `set_material textures=...
  tiling=...` → `save_realm`. Raw `create_mesh positions + triangles` for shapes the steps can't make; `edit_mesh` for
  touch-ups. Primitives (`from="Cube"`) only for blockouts the user asks for.
- **Build a cave or cavern**: `cave action=create name="Sinkhole" class=sanctum at=[x,y,z]` (read its `brief`: scale, openings,
  light, zones) → `cave action=light` → `cave action=place_ref` → `screenshot` from the scale figure → change the shape with
  `cave action=edit` (fast previews with `build voxel=1` or `region={min,max}`; `checkpoint` before big changes) → `cave
  action=validate` (open edges, reach from the entrance, thin walls that leak light, floating formations, triangle budget) →
  `save_realm`. Set into a terrain slope: `cave action=cut_portal`. With Jolt on, its rock and boulders collide. The shell and each scatter rule are plain `.tmesh` files
  under `Assets/Caves/<name>/`; their materials are ordinary (triplanar rock by default; `colors=attributes` bakes exposure /
  moisture / AO / curvature into the vertex colours for shader graphs and blended materials).
- **Find something**: `list_entities name_contains="door"`.
- **Ship it**: `build_game save_first=true` (ask the user first: builds take time).
