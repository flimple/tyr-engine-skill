---
name: tyr-engine
description: Work on a game project made with the Tyr Engine (C++ engine with a Dear ImGui editor; project file *.tyr, an Assets/ folder, a "tyr" MCP server). Use for anything in such a project - building or changing scenes, recreating a picture as a landscape or model, materials, C++ gameplay scripts (tyr:: API) and visual scripts, animation, audio, cutscenes, AI, Play-mode testing, screenshots, game builds - and when the user asks what the engine can do or how to do something in it.
---

# Tyr Engine

The engine already has most of what a high quality game needs. Your leverage is knowing which part to call: look it up, call
it, look at the result. Build by hand only what the engine doesn't have.

## Finding things cheaply

- **What can the engine add for me?** `list_artifacts`: each system with its gems, the ready-made things to spawn (skies, clouds, weather, seas, landscapes,
  single tree kinds, grass, forests, vehicles, cloth, fire, decals, UI screens, a player, brush-stroke and ink looks for the whole picture). `evoke id=<gem> preset=<look> params=`, then edit what it made.
- **How does a feature work?** `reference.md` beside this file is an index; open only the `reference/<section>.md` you need.
- **What does a tool take?** Tool descriptions are shortened: "[more: tool_help]" means `tool_help name=<tool>` has the rest.
- **Where is something in this project?** `project_graph action=find query="door"` gives file:line for scripts, graph nodes, entities, widgets,
  settings and API functions; `neighbors id=` what uses it. Read those lines, not whole folders.
- **Where do I stand for a landscape shot?** `terrain_query viewpoints={}`: `position` and `look_at` for `screenshot`.
- **Pictures cost tokens.** Take the view that answers your question at the size it needs, after a group of edits, not after each one.

## The loop

1. **Orient.** `Agents/PROGRESS.md`, the `Agents/<feature>/NOTES.md` you continue, `get_editor_state`, then `list_entities` narrowed with
   `name_contains` / `root`. No `tyr` tools means the editor isn't running with this project: say so and work on files only.
2. **Change the scene through the editor's tools**, never by hand-editing an open `.drealm` / `.dscene`. Each tool edit is an undo step.
3. **Gameplay** is C++: `create_script`, edit the `.cpp` (`#include <Tyr/Tyr.h>`, `using namespace tyr;`, `TYR_SCRIPT(Class)`), `compile_scripts`,
   `update_entity add_scripts`. Expose tunables with `Field(...)`: they are live in Play. Node graphs (`.tgraph`, `.tshader`) when the user
   works in graphs or a material needs one.
4. **Verify.** Visual: `screenshot` (`view=orbit target_entity=`, `view=game`). Behaviour: `play` → `advance_time` (`press=["Space"]`,
   `hold=["W"]`) → `screenshot` / `get_console` → `play action=stop`. Editor UI that has no tool: `agent_input`.
5. **Save** with `save_realm` when the result should be kept. Discarding unsaved work or running `build_game` needs the user's word.
6. **Record.** After a turn that changed something, update `Agents/PROGRESS.md` (Done / Working on / Next, short, stale lines replaced, which
   agent) and the feature's `NOTES.md`. The next agent starts from those files, not from this chat.

## The quality bar

The user expects finished work. For anything visual, done means:

- **Genuine meshes.** Model with `model steps=[...]` (loft, sweep, revolve, bevel, cut, carve, displace; one call per material, the same `path`
  rebuilds it) and touch up with `edit_mesh`: one continuous skin, real openings, bevelled edges, parts sharing edges, true proportions, UVs in
  metres. Not an assembly of cubes and cylinders; primitives only for a blockout the user asked for. Triangles run clockwise seen
  from outside: `check_meshes` must be clean.
- **Real materials, layered.** `material_library` search, then import (2k to 4k, 8k for hero close-ups), then `set_material`. Keep anti-tiling on
  and add layers (`layers=` by slope / height / noise, `paint` for grime where things meet). Rocks get a rock set and never read white. Terrain
  gets layered ground, Svarðr grass, and trees where they would grow. Credit sources; `asset_sources` re-downloads them on another computer.
- **Grounded and coherent.** Things rest on what is under them and fixtures touch what holds them. Place by measuring (`terrain_query raycast`,
  bounds); `check_placement` must be clean. Everything placed has a reason to be there.
- **Looked at** from 1-3 m and from afar.

Sound is realistic by default: real recordings (`audio_library`, licensed and credited), cut and layered, timed to the event. Synthetic or
retro sound only when the user asks for it.

## Where each area starts

| Area | Start with | Reference |
|---|---|---|
| Lighting, sky, water, terrain, plants, materials | `evoke`, `lighting`, `set_material` | the section of that name; `engine-features` lists how to turn everything on |
| Models, caves | `model`, `edit_mesh`, `cave` | `recipes` |
| Characters, animation | server `tyr-animation`: `anim_editor`, `rig`, `anim_clip`, `anim_graph` | `skeletal-animation` |
| Sound, music | server `tyr-audio`: `audio_library`, `audio_project`, `audio_sample` | `audio` |
| Cutscenes, animated menus | server `tyr-saga`: `saga_project`, `saga_camera`, `saga_track`, `saga_motion` | `saga` |
| NPCs, pathfinding | `navigation`, `ai` | `navigation-meshes-and-ai-characters` |
| Physics, joints, ragdolls, vehicles, cloth | `evoke id=builtin.physics preset=jolt` (off until enabled), `joint`, `ragdoll`, `vehicle`, `cloth` | `physics`, `joints`, `cloth` |
| Game UI | `ui_*` tools | `game-ui` |
| One feature driving another (weather and water) | `link` | `artifact-links` |

## Other agents in the same scene

Claude Code and Codex may work here at once (Mimir). "Queued as planned edit #N" means another agent holds that thing: the edit runs by
itself, so carry on and check `mimir action=results`. "Stale" means the file changed: read it again. Before a multi-step change, `mimir
action=claim`; to change what another holds, `mimir action=ask`; answer asks with `grant` or `deny`. Details: `reference/several-agents.md`.
`work_mode: "silent"` in the editor state means the user wants nothing shown or switched.

## Honest limits

Not in the engine: destruction, ray traced GI (ray tracing covers the sun's shadows and reflections), motion matching, HRTF or traced
sound, navmesh on moving platforms, squad planning. Name the gap and point to the roadmap (Help > Roadmap) instead of faking it.
Report what you did, what you verified and what you skipped.
