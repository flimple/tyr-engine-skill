### Navigation meshes and AI characters (v0.1.94)

Characters find their way on navigation meshes and think with behaviour trees (`src/ai/`; research:
`docs/specs/Navigation Meshes and AI Behaviour Feature Research.pdf`). Window > Navigation & AI has three tabs: Navigation
(settings, bake, the debug view), AI (factions, tokens, think rates, the selected AI's live tree) and Behaviour Trees (edit `.tbt`
files with validation).
- **Navmeshes** (Recast / Detour 1.6, tiled): one navmesh per agent profile (`profiles`: name, radius, height, climb, slope; the
  default is `human`). Input: every visible static mesh, terrains (the height grid, and where the ground was dug or carved the
  carved surface itself, so pits and walk-in caves are walkable), Vegetation's trees, big rocks and logs (cut out as solid
  columns, as the character controller collides with them; `vegetation=false` leaves them out), water bodies (ground open to the
  sky at most `wadeDepth` under the surface is water area, deeper water is cut out; caves under a lake stay walkable) and Nav
  Volumes. `mode` baked (Bake writes every tile of every profile to `Assets/Navigation/<scene>.tnav`; save the scene after) or
  dynamic (tiles are built around agents and the camera, `dynamicRadius`). Bakes run on a worker; the build packs the file.
- **Areas** and their costs: blocked, ground, road, sidewalk, grass, water, door, jump, ladder. An agent's `areaCost` changes
  what it prefers (-1 never crosses), `swim` false keeps it out of water area.
- **Components**: Nav Agent (`nav_agent`: profile, speed, acceleration, stopDistance, avoidance 0-3, separation,
  faceMovement, turnSpeed, areaCost, doors / jumps / ladders / swim, enabled; agents are a DetourCrowd with avoidance); Nav Link
  (`nav_link`: an off-mesh link from the entity to `end` in its space, `area` jump (an arc), ladder (a climb), door (closable
  in Play) or ground, `bidirectional`, `radius`); Nav Volume (`nav_volume`: `kind` area (marks an area), obstacle (cuts a hole;
  it moves in Play and the tiles under it are rebuilt) or bounds (limits the bake), `size`). See it: `navigation action=debug_view show=[filled, mesh, links]`,
  then any `screenshot` with view orbit or scene.
- **At runtime**: obstacles, terrain digs near agents or the camera, Vegetation that streams in or is felled and realms that
  load or unload rebuild only the tiles they touch (`tilesPerFrame` a frame). Agents with a skeletal Animation get the graph
  parameters `speed` (m/s), `turn` (degrees a second), `jump` and `climb` (1 on such a link) each frame; a graph without them
  ignores them. Warnings at Play: an agent with a dynamic Rigid Body, a Floater or root motion that moves it (both would move
  it). NPC agents push cloth (as capsules of their profile).
- **AI** (`ai`, added with a Nav Agent; presets guard, villager, animal, companion): perception (sight cone with peripheral
  vision, line of sight through physics or meshes, hearing of noises), awareness unaware / suspicious / searching / combat,
  factions with relations, attack tokens per target, needs that rise per game hour and a daily schedule. It thinks at
  `thinkRate` within `lodNear` of the camera, a third of that to `lodFar` and once a second beyond (by distance, not by what is
  drawn, so characters off screen keep living). AI Spot (`ai_spot`: tag, animation, capacity, duration, cover) is a place to
  use; AI Target (`ai_target`: faction, visibility) is what AIs look for (the player).
- **Behaviour trees** (`.tbt`, JSON, usually `Assets/AI/`): composites selector, sequence, parallel, random, utility;
  decorators on any node (condition with abort none / self / lower / both, cooldown, timeout, loop, invert, token); tasks as the
  `ai` tool lists them (move_to, wander, patrol, flee, follow, look_at, use_spot, find_cover, investigate, search, play, event,
  share, alert, ...). A `play` task drives the Animation component (a graph's state or trigger of that name, or a clip) and
  falls back to the older Animator. The blackboard is written before each think.
- Games: builds pack `.tnav` and `.tbt` files. Artifact: `builtin.navigation_ai`.
