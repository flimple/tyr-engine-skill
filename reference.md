# Tyr Engine — guide for AI agents and developers

Tyr is a C++ game engine for Windows (Direct3D 12, Vulkan or 11; Dear ImGui editor) built for large open-world
games. This guide describes everything the engine can do today and how to do it. It ships next to the editor
(`<engine>/bin/docs/TyrEngine.md`) and inside the `tyr-engine` skill. Engine version: 0.2.45.

**Not built yet** (don't pretend otherwise; say so and suggest the roadmap): 
ray traced global illumination, prefabs, multi-selection. The roadmap is `ROADMAP.md` in the engine repository (editor:
Help > Roadmap).

Open only the section you need:

| Section | File | KB |
|---|---|---|
| 1. A project on disk | `reference/a-project-on-disk.md` | 1 |
| 2. The editor | `reference/the-editor.md` | 13 |
| 3. Realms, scenes and entities | `reference/realms.md` | 8 |
| 4. Assets | `reference/assets.md` | 4 |
| Lighting: camera, exposure and post effects | `reference/lighting.md` | 18 |
| Sky, clouds, weather and time of day | `reference/sky.md` | 24 |
| Water | `reference/water.md` | 24 |
| Renderers, upscaling, reflections and anti-aliasing | `reference/renderers.md` | 5 |
| Materials, shading and layered paint | `reference/materials.md` | 6 |
| Lights, shadows and reflection probes | `reference/lights.md` | 3 |
| Shader graphs | `reference/shader-graphs.md` | 2 |
| Fog, accessibility and GPU performance | `reference/fog.md` | 3 |
| Terrain (batch 7) | `reference/terrain.md` | 20 |
| Vegetation (batch 8) | `reference/vegetation.md` | 15 |
| Artifact links ("affects", v0.1.38) | `reference/artifact-links.md` | 6 |
| Physics (Jolt, v0.1.66) | `reference/physics.md` | 4 |
| Flot: buoyancy on Jolt (v0.1.76) | `reference/flot.md` | 3 |
| Cloth, ropes and cables (v0.1.70) | `reference/cloth.md` | 5 |
| Joints, ragdolls and vehicles (v0.1.93) | `reference/joints.md` | 4 |
| Skeletal animation, rigging and the Animation tab (v0.1.79) | `reference/skeletal-animation.md` | 4 |
| Audio: the Audio Studio, the game mixer and sound in scenes (v0.1.80) | `reference/audio.md` | 5 |
| Particles, VFX and decals (v0.1.91) | `reference/particles.md` | 4 |
| Saga: cinematics, cutscenes and UI motion graphics (v0.1.92) | `reference/saga.md` | 7 |
| Navigation meshes and AI characters (v0.1.94) | `reference/navigation-meshes-and-ai-characters.md` | 4 |
| Engine features: how to turn each on in any project | `reference/engine-features.md` | 11 |
| Game UI | `reference/game-ui.md` | 9 |
| 5. C++ scripting (`tyr::`) | `reference/c-scripting.md` | 20 |
| Visual scripting (graphs) | `reference/visual-scripting.md` | 3 |
| 6. Play mode | `reference/play-mode.md` | 1 |
| 7. Building the game | `reference/building-the-game.md` | 1 |
| 8. Working through the editor (MCP server `tyr`) | `reference/working-through-the-editor.md` | 43 |
| Several agents: work modes, Mimir, dialogs | `reference/several-agents.md` | 6 |
| 9. Recipes | `reference/recipes.md` | 10 |
| 10. Conventions for this engine | `reference/conventions-for-this-engine.md` | 1 |
| 11. Claude Code in a Tyr project | `reference/claude-code-in-a-tyr-project.md` | 2 |
