### Visual scripting (graphs)

A visual script is a node graph saved as `Assets/**/<ClassName>.tgraph` (JSON). It compiles to a C++ script class
named after the file, together with the hand-written scripts: same speed, same crash guard, attached the same way
(`add_scripts`), shipped the same way. Create one with Assets > New Visual Script (or right-click in Files);
double-click it to open it in a tab next to the Scene view. Saving (Ctrl+S) recompiles.

- **Nodes come from the API.** The editor reads `<Tyr/Tyr.h>`: every function in its namespaces (`Math`, `Text`,
  `Log`, `Time`, `Input`, `Scene`, ...) and every `Entity` / `Vec3` method is a node, so anything added to the
  API appears in graphs automatically. Functions that return nothing (or change state, or have out-parameters)
  are flow nodes; the rest are *pure* (green) and evaluated where their result is used. Names starting with Create,
  Instantiate, Duplicate, Destroy, Add, Play, Stop, Set, Load, Unload, Save, Merge, Travel or Move are flow nodes even
  when they return a value (v0.1.75; `Loaded`, `Travelling`, `TravelsFinished`, `MoveTowards` stay pure). Enum pins
  (Key, RealmFx, RealmMode, ...) are dropdowns. **Realm** nodes (v0.1.75): Load With, Load Async, Unload, Merge, Travel To,
  Move, Set Visible / Persistent / Lead / Target, and the queries (Count, At, Find, Of, State Of, Loaded, Progress, Cover, ...).
- **Built-ins**: events On Start / On Update (dt) / On Destroy / On Key Pressed / On Key Released / While Key Held;
  flow Branch, Sequence, For Loop (first..last inclusive), Do Once; Self; operators for float/int/bool (Add,
  Subtract, Multiply, Divide, Less, Greater, Equal, Modulo, And, Or, Not); Make/Break Vec3, Vec3 Add/Subtract/Scale;
  Same Entity.
- **Variables** (float, int, bool, string, Vec3, Entity) become members; exposed float/int/bool/Vec3 ones show in
  the Inspector like `Field(...)`. Nodes: `Var.Get:<name>` / `Var.Set:<name>`.
- **Editing**: right-click = add node (searchable); drag from a pin = link (drop on empty space to pick a node that
  fits); Alt+click a pin = unlink; middle/right drag = pan; wheel = zoom; Del, Ctrl+D, Ctrl+Z/Y, F = frame all.
  The sidebar edits variables, the selected node's unlinked inputs, and lists problems.
- **Format**: `{"variables":[{"name","type","value","exposed"}], "nodes":[{"id","type","x","y","inputs":{pin: literal}}],
  "links":[{"from":[node,"pin"],"to":[node,"pin"]}]}`. Outputs link to inputs; data inputs and exec outputs take
  one link. Generated C++: `Intermediate/VisualScripts/*.gen.cpp` (read it to see exactly what a graph does).
- **C++ scripts as graphs** (and back): a `.cpp` script opens in the graph editor directly (Files: right-click > Open as
  Graph, MCP `open_visual_script` / `read_visual_script` on the .cpp). Members of float / int / bool / Vec3 / string /
  Entity become variables (`Field()` = exposed, under its label), OnStart / OnUpdate / OnDestroy become events, `if` /
  `for (int i = a; i < b; i++)` / assignments / `+=` / API calls become Branch / For Loop / Set / API nodes, and whatever
  has no node stays C++: **Code Statement** (in the flow), **Code Expression** (a value), **Code Members** (helpers,
  other members) - the class compiles the same. Saving the graph writes the C++ back (comments and formatting don't
  survive: the first save keeps the original as `<file>.cpp.before-graph`); editing the .cpp refreshes the open graph.
  `convert_graph` makes a lasting `.tgraph` from a `.cpp` or a `.cpp` from a `.tgraph` (the old form is renamed `.off`).
