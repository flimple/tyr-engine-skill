### Several agents: work modes, Mimir, dialogs

- **Background work** (v0.1.51): shader graph compiles, terrain bakes, texture downloads, script builds and game builds show as a
  bar in the editor's bottom strip (hover: every job and its time). Closing the editor while any runs asks first; yes cancels them
  (compilers are killed, nothing keeps running after the window closes) and they start again the next time the project opens. MCP
  `close_editor force=true` closes without asking. **Agent cursors** (v0.1.55): agents (Claude, Codex, several at once) drive the
  editor like a user with `agent_input` - a cursor of their own (Claude clay, Codex ice, with a glow and their name) whose clicks, drags,
  wheel, keys and typing go through ImGui's input queue (hover, text edit, drags behave as for the user's mouse; the cursor takes the shape
  the editor shows there: arrow, text beam, hand, resize). Agents > Task ease (default on: they glide; off = they jump at once; per user in
  `%APPDATA%\Tyr\editor.json`). The hidden **engine CLI** (Ctrl+Shift+\`) shows what agents do and takes the same commands
  (`help`; `engine_cli` MCP). While the user is typing in an agent's panel (a key in the last 2 s), a new action list waits until they
  pause (a list already running finishes; `agent_input` then answers later, with `waiting` in the state meanwhile), so agents' clicks
  never take the keyboard from a prompt being written (v0.1.69). Engine code registers long work with `JobBegin` / `JobScope` (`src/core/Jobs.h`)
  and checks `JobsCancelled()`.
- **Work modes** (v0.1.88): how an agent's work shows in the editor, chosen by the user per agent and computer (`claude_work_mode`,
  `codex_work_mode` in `editor.json`; `get_editor_state` reports yours as `work_mode`). `cursor` (default): the engine points your cursor at
  what each tool call touches, or you drive it with `agent_input`; a screenshot opens as a panel where it was taken. `project_graph`: the
  Project Graph follows you: an icon per agent, links to what you work on, screenshots sliding into the icon (unless the user turned on the
  graph's Watch button: then the view is theirs and only the icons move). `silent`: nothing is shown or
  switched; tools that only move the user's view (`agent_input`, `select_entity`, `project_graph` show / open) are refused: do the work with
  the other tools, don't ask the user to change the mode for it. "Task ease" (Agents menu) off also stops the graph's animations. Many calls
  at once or in quick succession (4 within 2 s, all agents counted; v0.1.90) show as one burst in both modes: the Realm view or the graph backs
  out to take them all in, each call becomes a chip that goes from its agent to its place, and the Realm camera returns afterwards.
- **Mimir: several agents in one scene** (v0.1.89): Claude Code, Codex and any other agent may work in the open scene at the same time,
  told different things by the user, with no lead agent. Every tool call already runs on the editor's main thread one at a time; Mimir adds
  claims on top. A write call claims its keys (`ent:<uid>`, `mat:<name>`, `file:<path>`, `env`, `realm:<name>`) for a lease (90 s by
  default after your last write on it). A write on a key another agent holds comes back at once as "queued as planned edit #N": it is
  NOT an error and NOT lost; it runs by itself when the key frees, after a check that its entity still exists and its file is not stale.
  Don't retry it; carry on and read `mimir action=results` later. While others wait on your key your lease is not renewed and you get a few
  more writes (6 by default), then it passes on. A write to a file someone else changed since you last read it is refused as stale: read it
  again. `mimir action=undo` undoes your own last step even under other agents' steps (only a plain change that nothing later touched).
  `mimir action=claim keys=[...] why=...` before a multi-step change; `release` when done. To change what another agent holds: `mimir
  action=ask keys=[...] change="what exactly"`, then other work; the answer comes in your chat or in `status` `answers`. Asked yourself
  (`requests_to_you`, or "(From ... through Mimir: request #N")? Finish the step you are in, then `grant id=N` or `deny id=N note=`. The user sees it all in the Mimir panel
  (Agents > Mimir): a Chat tab (one conversation of every agent, over one Mimir input that routes jobs to free agents, or an input per
  agent) and an Options tab (work list, claims and planned edits, each agent's settings). A job from the Mimir input arrives as a message ending "(From Mimir, job #N ...)".
  A message starting "(From Mimir, planning only ...)" asks you to turn a request into tasks (v0.1.90: the cheapest free agent is asked): call no
  tool, answer with only the JSON array it asks for; Mimir routes each task by its keywords. The split waits for the user's OK in the panel
  and is kept in the project (`Config/MimirSplit.json`) until it is answered, also across a restart (v0.2.31).
- **Dialogs agents open** (v0.1.88): a question or a save / open / import dialog opened by `agent_input` is drawn inside the editor
  (`dialog_open` in the state): shoot the window, then click its buttons or type the path. Dialogs the user opens stay Windows' own. An
  agent's cursor can't press "Allow once" or turn permissions off: that is the user's answer to give.
- **Scene camera per scene** (v0.1.51): the Scene view's camera is remembered for each scene (`Intermediate/SceneCameras.json`) and
  comes back when the scene opens; `get_editor_state` reports it as `scene_camera`. `game_view` {x, y, w, h} is the Game panel in window pixels while it is shown (v0.1.78).
