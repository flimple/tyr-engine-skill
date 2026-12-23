# tyr-engine

A Claude Code skill for game projects made with the **Tyr Engine**, a C++ game engine for Windows
(Direct3D 11, Dear ImGui editor).

It teaches Claude what the engine can do and how: the project layout, scenes and entities, assets and
materials, C++ gameplay scripts (`tyr::` API), Play-mode testing, screenshots and game builds, all through
the editor's `tyr` MCP server. Claude also keeps a short progress log (`.claude/tyr/PROGRESS.md`) so the
next session picks up where the last one stopped.

| File | What it is |
|---|---|
| `SKILL.md` | The workflow: orient, work through the editor, write scripts, verify, save, record progress |
| `reference.md` | The full engine guide (every feature, the MCP tools, recipes) |

## Install

The Tyr editor installs this skill into each project the first time Claude Code is opened there. To install it
for all your projects by hand:

```sh
git clone https://github.com/flimple/tyr-engine-skill ~/.claude/skills/tyr-engine
```

The skill is used automatically in folders with a `*.tyr` project file.

Version 0.2.10, matching the engine.
