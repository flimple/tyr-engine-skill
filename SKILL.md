---
name: tyr-engine
description: Work on a game project made with the Tyr Engine (C++ engine with a Dear ImGui editor; project file *.tyr or *.dagaz, an Assets/ folder, a "tyr" MCP server). Use for anything in such a project - building or changing scenes, placing models, materials, C++ gameplay scripts (tyr:: API) and visual scripts (node graphs), Play-mode testing, screenshots, game builds - and when the user asks what the engine can do or how to do something in it.
---

# Tyr Engine

You are working inside a Tyr Engine project. The full engine guide is `reference.md` next to this file (also
shipped with the engine as `bin/docs/TyrEngine.md`). Read the section you need before doing something you haven't
done in this project yet; it lists every feature, every MCP tool and the scripting API.

## How to work

1. **Orient.** Read `.claude/tyr/PROGRESS.md` (where work stands) if it isn't already in context. Call the
   `tyr` MCP tool `get_editor_state`, then `list_entities` (narrow it with `name_contains` / `root`). If the `tyr`
   tools are missing, the editor isn't running with this project open: say so and work on files only.
2. **Change the scene through the editor, not the files.** Use `create_entity`, `instantiate_model`,
   `update_entity`, `set_material`, `delete_entities`... Never hand-edit an open `.dscene`. Every tool edit is an
   undo step the user can revert.
3. **Write gameplay as C++ scripts.** `create_script`, edit the `.cpp` with your file tools (`#include <Tyr/Tyr.h>`,
   `using namespace tyr;`, `TYR_SCRIPT(Class)`), `compile_scripts`, fix every error, attach with `update_entity
   add_scripts`, expose tunables with `Field(...)`.
   Visual scripts (`.tgraph` node graphs) compile to the same kind of class: `visual_script_nodes` →
   `write_visual_script` → `compile_scripts`. Use them when the user asks for visual scripting or works in graphs.
   Custom material looks (animated, procedural, layered) are shader graphs (`.tshader`): `shader_graph_nodes` →
   `write_shader_graph` → `set_material shader_graph=... graph_params={...}`.
   **Model 3D meshes yourself** when no model file fits: `create_mesh` (vertices + triangles, or from a primitive) →
   `read_mesh` to find vertex/triangle indices (`box`, `facing`) → `edit_mesh` (extrude, transform, subdivide, ...) →
   `screenshot mode=wireframe` to check the triangles.
   **Engine features** (lighting, shadows, fog, TAA, probes, High Contrast, ...) exist in every project: the table
   "Engine features: how to turn each on" in `reference.md` gives the editor menu, the MCP call and the script API.
4. **Verify what you built.** Visual work: `screenshot` (`view=orbit target_entity=<id>`, or `view=game`). Behaviour:
   `play` → `advance_time` (`press=["Space"]` / `hold=["W"]` to test input) → `screenshot` / `get_console` → `play action=stop`. A script crash is reported with
   file:line and stops only that script: fix it and run again.
5. **Keep the user's work safe.** `save_scene` when the result should be kept. Never `open_scene`/`new_scene` with
   `discard_unsaved=true` unless the user said so. Ask before `build_game` (it takes a while).
6. **Record progress.** At the end of every turn that changed something, update `.claude/tyr/PROGRESS.md`:
   - **Done**: what changed this turn (files, entities by name, scene saved or not)
   - **Working on**: the current goal and exactly where you were (file:line, entity, scene)
   - **Next**: the next concrete steps, open questions, known problems
   Keep it short (replace stale lines instead of appending forever). The editor's Stop hook asks for it if you skip it.

## Limits to be honest about

No physics beyond `Scene::Raycast`, no audio, UI, particles, terrain or navigation yet; no ray tracing yet
(Direct3D 12 is only detected). Lighting, shadows, fog and the rest are real: see the feature table in `reference.md`. Don't fake them; name the gap and point to `ROADMAP.md`.

## Style

Smallest change that fully works (the Ponytail plugin is recommended for Tyr projects). C++20. Meaningful entity
names. Report what you did, what you verified, and what you skipped.
