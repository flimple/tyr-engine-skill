### Skeletal animation, rigging and the Animation tab (v0.1.79)

Characters move by their own skeleton (`src/anim/`). Bones are ordinary entities under the character; a skinned mesh slot
links each mesh bone to one (`slot.bones`), and the renderer skins it on the GPU (up to 256 bones per mesh, 4 weights a vertex).
- **Animation component** (`animation`; Inspector > Add Component > Animation, or right-click an object > Animate; MCP
  `update_entity animation={...}`; null removes): `graph` (a `.tanimgraph`; empty = play `clip`), `clip` (a `.tanim` path,
  `model:<file>#<clip>` or a clip name of the character's own imported model), `playing`, `loop`, `speed`, `params` (graph
  parameters' starting values), `root` motion `off` (the root plays in place as authored) | `apply` (moves the entity) | `report`
  (scripts read it and move a character controller), `pelvis` (foot IK drops it), `ik[]` and `bones` (the skeleton and rest pose:
  name, parent, local position, Euler rotation, scale; captured from the entities on the first update when empty). It runs in
  `Scene::Update` before transforms, in the editor too, so the Scene view shows the character moving.
- **Clips** (`.tanim`, JSON): length, fps, loop, per-bone channels for location, rotation (Euler degrees, local to the parent)
  and scale, each axis a curve of keys (bezier with tangents, linear or constant); float curves scripts read (`curve`), morph
  weight curves, events (name + time) and root motion (`root_motion`, `root_bone`). Channels hold absolute local values; bones a
  clip leaves out stay at rest. Imported clips play straight from the model and are baked to keys when opened in the tab.
- **Graphs** (`.tanimgraph`, `"format": "tyr-animgraph"`): parameters (float, bool, trigger) and layers (override or additive,
  bone mask by bone and its children, weight). Each layer is a state machine of `clip`, `blend1d` (clips along one parameter) and
  `blend2d` (clips on two parameters, triangulated) states (on an upper override layer a clip state without a clip is empty: the layers
  below show through, e.g. `Rest` -> `Wave` on an arm mask over a walk) with transitions: conditions on parameters (`>`, `<`, `==`, `!=`,
  `true`, `false`, `trigger`; triggers are consumed), `exit_time` (0..1 of the clip), `duration`, `type` inertial (default:
  inertialization, the old pose decays into the new one) or crossfade, `priority`; `from: "*"` is Any State. Blends keep
  clips in step by their normalized time.
- **IK** (`ik[]`, after the graph): `two_bone` (upper, lower, end; pole entity or point), `chain` (FABRIK root..tip),
  `look_at` (tip bone's `axis` turned toward the target within `limit` degrees) and `foot` (hip, knee, foot: a ray finds the
  ground, the pelvis drops so both feet reach, `ankle` height). Each has a `name`, `target` (entity) or `point`, `weight` and
  `weight_param` (a graph parameter scales it).
- **Ragdoll hand-off**: `physics_weight` per bone (0 animated .. 1 the bone is left where physics put it); the physics side
  reads the target pose (`AnimationTargetPose`).
- **Rigging** (the tab's Rig mode, MCP `rig`): `create_skeleton` from templates `humanoid` (22 bones, faces +z, its left at -x),
  `quadruped`, `chain` and `single`, fitted to the mesh (a humanoid's arm span and leg spacing too); `bind_skin` makes the mesh a rigged `.tmesh` (it keeps its
  `"skin"` section: bone names, parents, inverse bind matrices, weights) with automatic weights (`auto`: geodesic distance
  through a voxelized solid, so an arm's weights don't leak into the body; `envelope`: distance to the bone segments) and
  `smooth` / `normalize` / `prune` / `mirror` / `paint` (set, add, subtract, by vertices or a box, or the brush in the tab).
- **The Animation tab** (Keys, Rig and Graph modes; the scene keeps running): the character in its own view with bones drawn
  on it (click a bone; W / E / R move, turn, scale it with the gizmo); Keys: transport, a dope sheet per bone (drag keys, box
  and shift select, Delete), curves view, snapping to frames, events on the ruler (right-click), K keys the selected bone,
  Key all, an undo stack of its own for clip edits; Rig: the rest pose (gizmo moves it), skeleton templates, bind skin, weight
  dots and a paint brush (each stroke one undo step); Graph: a canvas of states and transitions with the live state lit
  green, parameters with their live values, layers, state and transition editing.
- Games: builds pack `.tanim` and `.tanimgraph` files and the models their `model:` clips come from. Artifact: `builtin.animation`.
