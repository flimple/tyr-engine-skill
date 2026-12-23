### Saga: cinematics, cutscenes and UI motion graphics (v0.1.92)

One timeline tool for in-game cutscenes and for After Effects style motion graphics in menus (`src/saga/`; research:
`docs/specs/Cinematics, Cutscenes and UI Motion Graphics (Saga) Feature Research.pdf`). A saga is a `.tsaga` file (JSON, format
`tyr-saga`, usually `Assets/Sagas/`) that plays live in the engine: in the editor (the Saga tab's preview), in Play and in built games.
- **Bindings**: names the tracks use for scene things: `#uid` (identity), an entity name, `$owner` (the Saga Player's entity), `$camera`
  (the gameplay camera: the best camera no saga cuts to), `$player` (scripts bind it with `Saga::Bind`), or `Doc.tui/Widget` for UI.
  A Saga Player's `rebinds` and `Saga::Bind` point a binding at another entity, so one saga plays on other actors.
- **Tracks** (one kind each): `camera_cut` (sections name a camera binding; `blend_in` eases from the camera before it or, when first,
  from the gameplay camera, by position lerp, rotation slerp and field of view; the last section's `blend_out` hands back to gameplay;
  overlapping sections blend over the overlap; a hard cut drops TAA / motion blur history), `transform` (keys `location.x|y|z`,
  `rotation.x|y|z` degrees, `scale.x|y|z`; `additive` adds them to where the entity was), `property` (`active`, `camera.fov`,
  `camera.ortho_size`, `light.intensity|range|spot_angle|color.r|g|b`), `camera_rig` (after keys: settings `look_at`, `follow` +
  `offset`, `path` [[x,y,z]...] ridden by the `progress` key 0..1 (Catmull-Rom by arc length, `path_orient` faces along it),
  `focus_target` (rack focus: `focus_distance` from the camera to it), `look_offset`; keys `shake` (degrees, smooth noise),
  `shake_frequency` (Hz), `dutch` (roll)), `animation` (sections play a clip: a `.tanim`, `model:<file>#<clip>` or a clip name, with
  offset, time scale, loop, blend in / out and weight; layered over the character's own graph or clip, IK still after: it eases out of
  gameplay animation and back), `audio` (sections play a sound at the right offset, also after a seek, with volume, bus, fades, 3D at the
  binding; `subtitle` + `speaker` show as subtitles and go into the dialogue log; key `volume` in dB), `subtitle`, `text` (title cards:
  text, x / y 0..1 of the view, size at 1080p, colour, align, fades), `event` (event keys, below), `post` (any post field by name:
  `exposure`, `time_of_day`, `focus_distance`, `depth_of_field`, `letterbox`, `vignette`, `saturation`, `lift.r` ...), `fade` (a screen
  fade: `opacity`, `color.r|g|b`), `vfx` (play / stop an emitter over a section; bursts as events; needs the VFX system), `ui` (game
  UI widget properties: `offset.x`, `size.y`, `scale`, `scale_xy.x`, `rotation`, `skew.x`, `translate.y`, `opacity`, `color.a`, `reveal`
  or any numeric property), `ui_animation` (a document's own named animation seeked to the saga's time), `shot` (nested sagas with
  offset, time scale and takes: `takes` [paths] + `take`).
- **Keys**: `hold`, `linear`, `bezier` (auto-clamped handles, or your own) or `ease` with any easing name the game UI knows
  (`out_back`, `spring(170, 26, 1)`, `cubic_bezier(...)`, `steps(4)` ...; `src/core/Ease.h`, shared with UI animations).
- **Events** fire once as play passes them (never on a seek): built-in `realm_travel {to, fx, out, in, hold, mode}`, `realm_load {path,
  hidden}`, `anim_param {binding, name, value}`, `anim_trigger`, `audio_snapshot {name, fade}`, `music_segment`, `music_intensity`,
  `vfx_play|stop|burst|spawn`, `ui_play {document, animation}`, `ui_show`, `ui_hide`, `camera_cut`, `set_active {binding, active}`;
  every event name (and `marker:<name>` for markers) goes to the saga's queue that scripts poll. In the editor outside Play, actions
  that change more than the saga can put back (travel, music, snapshots, spawns, animation parameters) are only logged.
- **Play settings**: length, frame rate (snapping, frame numbers), loop (`once`, `repeat`, `ping_pong`), play range, `end` = `restore`
  (default: when it ends or stops, every value it changed goes back) or `keep` (the end state stays; cameras, animation layers and
  sounds still go), `priority` (two sagas on one value: the higher wins), `skippable`, `pause_with_game`, `hide_hud` (game UI hides
  while it plays, except a motion saga's own document).
- **Motion graphics** (`kind` `motion`): a composition over a `.tui` document at its reference size: widgets are the layers, panels
  are precomps and nulls (children follow their transform), keys and easings are the animation, and the UI looks (gradients,
  shadows, glow, masks, blend modes, backdrop blur, text reveal) are the effects. Playing it shows its document over the game; `saga_motion
  export` writes its UI tracks into the document as a native UI animation (`UI::Play` plays it without Saga).
- **The Saga tab** (Window > Saga, double-click a `.tsaga`, or Open in the Saga tab on a Saga Player; beside Realm / Game): toolbar
  (New cinematic / motion, Open, Save, Play / Pause, Stop, frame steps, time and frame, Loop, Snap, Auto key, Undo / Redo), a preview
  through the camera the cut shows with the game UI, fade, subtitles and title cards, the timeline (ruler with markers and the
  playhead: drag to scrub; tracks and their channels; sections as bars: drag to move, edges to trim, blend shown as ramps; keys as
  diamonds: drag, double-click a channel row to key it, right-click to delete; double-click a track row for a section or an event;
  Ctrl+wheel zooms, middle-drag pans), the curve of the selected channel (drag keys in value and time) and the side panel (the saga's
  settings, bindings: Bind selected entity, Camera from view; Add track; the selected track, key, section or event; markers). Space
  plays, K keys the transform, Ctrl+Z / Ctrl+Y, Ctrl+S. While the tab is open and Play is not running, the scene shows the saga at the
  playhead; nothing it writes is saved, recorded as an undo step or carried into Play. Auto key: a keyed value moved by hand (gizmo,
  Inspector) becomes a key at the playhead.
- **Saga Player component** (`saga`; Create > Saga Player, Inspector > Add Component; MCP `update_entity saga={saga, autoplay, loop,
  speed, rebinds {binding: entity}}`, null removes): starts its saga when Play / the game starts (autoplay) or when a script calls
  `Saga::PlayOn`. Its entity is the saga's `$owner`.
- **Subtitles** follow the player's settings (`Saga::SetSubtitles(on, scale, backing)`): bottom centre, the speaker's name tinted,
  a dark backing; pause and skip are separate (`Saga::Pause`, `Saga::Skip`).
- **Builds**: every `.tsaga` in Assets ships as data; the sounds its audio sections play are baked like any other, and models of its
  `model:` clips ship cooked. Artifact: `builtin.saga`.
