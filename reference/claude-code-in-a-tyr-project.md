## 11. Claude Code in a Tyr project

The editor writes, per project:
- `CLAUDE.md`: generated header (project, engine guide path, rules) + your own notes below the marker line, which
  the engine keeps. **Private by default** (in `.gitignore`); Agents > "Share CLAUDE.md / AGENTS.md in repository" to commit it.
- `.claude/skills/tyr-engine/`: this skill: the workflow, `reference.md` (an index) and `reference/<section>.md` (this guide, one file per
  section, split by `tools/build_skill.py`).
- `Agents/PROGRESS.md` (v0.1.50; older projects' `.claude/tyr/PROGRESS.md` is copied there once): where work stands,
  shared by every agent (Claude Code, Codex). Loaded into every Claude session. **Update it whenever a turn changed
  something**: what was done, where you were working (files, entities, scene), what's next. The editor's Stop hook
  reminds Claude if it forgets. Every feature / batch an agent works on gets `Agents/<feature>/NOTES.md`.
- **Codex** (OpenAI, v0.1.50): Agents > Codex > Panel (v0.1.64, Ctrl+Alt+X: its own chat panel, docked like Claude's, with its own look; it runs
  `codex app-server` sandboxed to the project folder, with the `tyr` server attached and its tools allowed; commands or edits that need more show
  an "Allow once / Deny" card in the chat; conversations saved in `.codex/tyr/chats/`; Codex notes the project as trusted in `~/.codex/config.toml`) or Open in Terminal. The editor writes `AGENTS.md` (the same rules as
  CLAUDE.md, from one source; private with it unless shared), `.codex/skills/tyr-engine/` (this skill) and
  `.codex/config.toml` with the `tyr` MCP server (URL + token; Codex reads a project's config once the project is
  trusted in Codex). Both agents drive the same editor and share `Agents/`.
- `.claude/tyr/chats/`: saved conversations of the editor's Claude panel (history menu in the panel).
- `.claude/settings.local.json`: enables the `tyr` MCP server, the progress hooks and (recommended) the Ponytail plugin.
