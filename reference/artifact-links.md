### Artifact links ("affects", v0.1.38)

"`<from>` affects `<to>`": what one artifact puts out drives another's input, with no script and no manual config. Saved with
the scene (environment `links`), evaluated in the editor and in games, undoable, drawn in the Project Graph.
- **Per scene, none by default** (user 2026-12-17): links belong to a scene (each scene has its own artifacts). Evoking an
  artifact adds its prebuilt links to the artifacts the scene has (`evoke` returns `links_added`); the first weather preset
  picked in a scene without weather links adds the weather's; `link action=auto` adds any missing prebuilt link of the pairs
  present; scenes saved before v0.1.38 load the links of the pairs they contain (they look as before). The weather and the
  sky count as present in every scene (its wind, its clock). Links between scenes: not yet.
- **Prebuilt links**: `weather.system` affects `water.ocean`, `water.body`,
  `vegetation.forest` and `clouds.volumetric` with `wind` (speed + direction); `clouds.volumetric` with `clouds` (coverage, type,
  density, cirrus follow the weather presets / zones / fronts); `fog.volumetric` with `fog` (density); `sky.day_night` with `haze`;
  `post.camera` with `storm` (the auto grade's gray), and `sky.day_night` affects `post.camera` with `sun` (warm golden hours,
  blue nights; needs `auto_grade`).
- **Off = decoupled**: the target keeps its own settings (clouds, fog, haze), takes the link's `own` wind ([m/s, degrees]; an
  ocean with its own wind, a forest that ignores storms) or loses the term (auto grade). A removed link = still air / own settings.
  The ocean's `wind_override` still wins over its link.
- **Nodes on a link**: `value = clamp(source * scale + offset, min, max)`, then smoothed over `lag` seconds (wind and setting
  links; clouds / fog / haze follow the weather's own transitions). Wind nodes act on the speed; `clouds` on the coverage; `sun`
  weights the grade.
- **Any setting as an end**: `to = "setting:<key>"` (a camera / post key of `lighting`, e.g. `wet_lens`, `vignette`,
  `motion_blur`, `night_key`) driven by a source signal - `weather.system`: wind, rain, snow, storm, wetness, snow_cover,
  temperature, humidity, lightning; `clouds.volumetric`: coverage; `fog.volumetric`: fog; `sky.day_night`: time, sun - or by
  another setting (`from = "setting:<key>"`, signal `value`). Written into each view's settings (the scene keeps the authored value).
- **Editor**: Project Graph tab: one tab per scene (its evocations, its live hierarchy in the Scene space, its links; another
  scene's tab is read from its file, open the scene to edit its links); drag from the port on an artifact card's right edge onto another artifact (pick what flows);
  **Arrange** (button, or `project_graph action=canvas arrange=true`) lays packages out by their links (sources left, links in gutters, no overlaps);
  **Untangle** (`untangle=true`) lays every pack out by what crosses its edge: cards linked from outside the pack at the far left,
  cards linking out of it at the far right, a card with links in and out alone in its column, each card centred on the cards it links
  to, unlinked cards in a grid under them; the packs at the top move the same way (v0.1.52). Untangle also spreads curve ends along
  the card sides (ordered by where the other end is) and raises the curvature to 1.4; both are settings (`...`: Curvature 0.1-3,
  "Spread link ends", MCP `curvature=`, `spread_ends=`). `click=<id>` does what a click on a card does: an artifact's entity opens in
  the Inspector, scene-wide artifacts (sky, clouds, weather, fog, camera, upscaling) open the Lighting window at their section.
  **Logic** (v0.1.53, `docs/specs/Project Graph Logic.md`): the Project Graph is also the scene's script. Logic nodes (palette > Logic:
  UI widget, Flag, Artifact signal, Compare, And, Or, Not) are cards in a Logic pack of the Scene space; click one for its Inspector
  page (fields, inputs, live value, the link pairs it gates). A link with a `gate` flows only while its node is true (> 0.5): e.g. a UI
  toggle `Hud/StormSky` gating "weather affects clouds". Button nodes: toggle (each click flips) / held / once. Saved with the scene
  (`environment.logic`, link `gate`), evaluated every frame in the editor and games. MCP `link action=node op=add|set|remove
  node={...}`, `link action=set gate=n1`; `link action=list` returns `nodes` with live values. API `Links::SetFlag / Flag /
  NodeValue / SetGate` (v28).
  Both skip packed packs unless the settings (`...`) turn on "Arrange inside packed packages" (`arrange_packed=true`); both move
  locked cards too. **Link style** (settings): Curves (default) or Routed (`route_links=true`: square runs through the space between
  cards, none behind a card, each on its own lane; `route_check` counts runs through cards / overlapping). **Lock** a card or pack
  (right click > Lock in place, Lock all / Unlock all, MCP `lock` / `unlock` with ids or "*"): a drag never moves it and nothing
  pushes it aside. A dragged card stays under the mouse: the cards around it give way, and its pack grows to meet it.
  each linked pair has an orange curve labelled `affects: wind, clouds`; click the label to switch links on / off, set their
  nodes, remove them or add the pair's other signals; cards say `affects N, takes M`.
- **MCP**: `link action=list|add|set|remove|auto|reset`; `list_artifacts id=` lists an artifact's prebuilt links and whether the open
  scene has them (`in_scene` on / off / none); `project_graph action=canvas` returns `artifact_links`. **API**: `Links::` (section 5).
- Not yet: links ending at an entity's own fields (per body / per forest), visual-script nodes on a link, weather into terrain
  wetness alone (wetness and snow reach every surface: one shader term).
