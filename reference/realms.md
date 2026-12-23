## 3. Realms, scenes and entities

**Realms** (v0.1.74) are what other engines call scenes: a realm file (`.drealm`, JSON; older `.dscene` files open and save as
they are) is a flat list of entities with parent links, plus its environment (sky, weather, post, physics settings, links).
"The scene" below means the world the editor shows: every realm loaded, together. Entity ids are indices into that world:
stable while it is open, **not** across reopening.

Realms are the built-in artifact `builtin.realms` (its Open adds a realm). Several realms can be loaded at once, all in one world (rendering, physics, scripts and terrain see one scene). Each entity
belongs to one realm (`realm` in `get_entity` / `list_entities`); a child is always in its parent's realm.
- **The main realm** is the first one: File > New / Open / Save Realm (Ctrl+N / Ctrl+O / Ctrl+S, the title bar, `save_realm`).
  **File > Add Realm...** loads another file beside it; **New Realm Beside** makes an empty one. Ctrl+S saves every realm to its
  own file (one never saved goes to `Assets/Realms/<name>.drealm`); the open realms reopen with the project.
- **Lead**: the realm whose environment the world uses. The others keep theirs and give it to the world when they lead.
- **Target**: the realm new objects go into (click a realm's row in the Hierarchy). A child always goes into its parent's.
- **Visible**: a hidden realm's objects are inactive in the hierarchy (not drawn, their scripts paused); their own active flags stay.
  A terrain in a hidden realm is baked (so showing it is instant) but not drawn and not underfoot: no ground, rays, digs or
  water flooding there until the realm is shown (v0.1.75).
- **Persistent**: stays when a single-mode load or a travel replaces the other realms (the player, the HUD, music).
- **Merge**: one realm's objects join another; the first realm goes. **Load into** (`mode=merge`): a file's objects join an
  existing realm. Every load remaps parents, skin bones, animation targets and `entity:#uid` references; uids that already
  exist get new ones, so loading the same file twice (or merging copies) never collides. `rename_clashes` numbers repeated names.
- **Offset / yaw**: a loaded file's root objects can be moved and turned (tiles, rooms, a level built from pieces).
- **Travel** (Play, scripts and MCP): cover the view with a transition (`cut`, `fade`, `wipe_left/right/up/down`, `iris`,
  `diamond`, `blinds`, or `custom`: the engine draws nothing and the game draws its own from `Realm::Cover()`), load the
  destination hidden (or show one already loaded), swap it in as the lead (single mode: every realm that isn't persistent goes;
  additive: they stay), then reveal. A thin loading bar shows while covered. One travel at a time.
- **Loading in the background**: a load can read its file on a worker thread (`async`); the realm is built on the main thread
  on the next frame (its state: queued, reading, building, loaded or failed, with a progress 0..1). Scripts' loads, unloads,
  merges and moves always run after the frame's script updates.
- In the editor every realm change (add, unload, merge, lead, show / hide, persistent, rename, move an object into another realm)
  is one undo step. Play restores the realms on Stop as it restores the entities.
- In the Hierarchy (when more than one realm is loaded): each realm's row shows lead / target / persistent; drop an object on a
  row to move it (and its children) there; right click a row: new objects go here, Lead, Visible, Persistent, Rename, Save Realm
  As..., Merge Into, Unload.
- **Terrain digs per realm** (v0.1.75): the player's digs are saved under `Saved/<realm>/<terrain>/` (the main realm's folder is
  the scene's name, as before realms; a realm loaded twice: `<realm> (2)` for the second copy). A realm unloaded in Play (or
  travelled away from) saves its terrains' digs first, and they come back when it is loaded again.
- **Crash recovery** (v0.1.75): `Config/Recovery.dscene` is the main realm, `Config/Recovery/<n>.drealm` each realm beside it and
  `Recovery.txt` their files, names and flags; Restore brings every realm back with its own file, lead, target, visibility and
  persistence.
- **Streaming by distance** (v0.1.77): Inspector > Add Component > **Realm Stream** (MCP `update_entity realm_stream={path,
  shape sphere|box, radius, size, margin, async, place_here, enabled}`; null removes it). In Play and in a built game the realm
  file loads (additive, shown; in the background unless In Background is off) while the viewer is inside the volume, and unloads
  once the viewer is farther than the Unload Margin outside it, so walking along the edge doesn't load it again and again. The
  viewer is the main camera, or the entity a script names with `Realm::StreamFrom(player)`. The box is in the entity's space
  (turned and scaled with it). **Place Here** moves the realm's root objects to the entity and turns them with its yaw, so one
  tile file fills many spots. Several volumes may name the same file: it loads while any holds the viewer and unloads when none
  keeps it. Streaming unloads only realms it loaded; one a travel made the lead, or one made persistent, is the game's from then
  on. It waits while a travel runs. A file that can't be read fails once and is not asked for again until the viewer leaves. The
  Realm view draws every volume (amber: not loaded, green: loaded; the selected one with its margin); in Play the component shows
  the realm's state and how far outside the viewer is. In the editor, **Open to Edit** loads the realm beside the open ones (at
  its own origin) and Unload takes it away. A game build takes every realm file a Realm Stream names (and what those stream in)
  even when Build Settings doesn't tick it. MCP `realm list` marks realms streaming loaded (`streamed`); `get_entity` adds the
  realm, its state and the viewer's distance.
- **The Realm tab and realm icons** (v0.1.77): the editor's 3D view (the Scene tab before v0.1.77) is the **Realm** tab; a
  window layout saved before moves its Scene tab to the Realm tab as it loads (`Config/EditorLayout.ini`). Each realm has a
  rune glyph by kind: main (the first realm; rooted, gold), persistent (walled, ice blue), additive (a plus, amber), streaming
  (loaded by a Realm Stream; green), dimmed while hidden or loading. They show on the Hierarchy's realm rows, on the Realm tab
  (the lead realm's), on `.drealm` / `.dscene` files in the Files panel and on objects with a Realm Stream.
- Limits: models and textures a realm uses are created on the main thread.

**Identity is the uid, not the name** (v0.1.40): every entity has a `uid` (16 hex digits, random) that is saved with it and kept
on load; created and duplicated entities get new ones. Names are labels and may repeat. Refer to an entity that must stay the
same across saves by its uid: MCP tools take `id` (or `parent`) as the integer id or the uid string `"#<hex>"`, `get_entity` /
`list_entities` return `uid`, templates are `entity:#<uid>` (old `entity:<name>` references are rewritten to uids on load),
Project Graph entity nodes are `scene:<file>#<uid>`, scripts use `Entity::FromUid(u)` / `e.Uid()`. Plan for assets, materials,
UI widgets and graph nodes: `docs/specs/Identity by id - plan.md`.

Each entity has: name, parent, active flag, local transform (position, rotation as **Euler degrees x/y/z**, scale)
and optional components:

| Component | Data |
|---|---|
| Mesh slots | mesh + material per slot; skinned meshes keep bone links; blend shape (morph) weights per slot |
| Camera | perspective (fov, near, far) or orthographic (size), clear colour |
| Light | directional / point / spot / area, colour, intensity, range, spot angle, area size, shadows flag (data only: no lighting pass yet) |
| Animator | model clips, current clip, playing, loop, speed, time (imported animated models) |
| Animation | skeletal animation (v0.1.79): graph (.tanimgraph) or clip, playing, loop, speed, params, ik[], root motion, the skeleton and rest pose (bones); see Skeletal animation in section 4 |
| Scripts | any number of C++ script classes with their field values |

Coordinates: **Y up, left-handed, +Z forward**, units are metres by convention. The default new scene has a main
camera, a directional light, a ground plane and a cube.

Primitives: `Cube, Sphere, Capsule, Cylinder, Cone, Torus, Plane, Quad, Cloth` (Cloth: a 1 x 1 m sheet of 24 x 24 cells facing -Z, made for cloth). Other creatable kinds: `Empty, Camera,
Directional Light, Point Light, Spot Light, Area Light`.
