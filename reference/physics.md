### Physics (Jolt, v0.1.66)

**Off by default, scene by scene.** Not every game wants physics: a scene lists the physics engines that run in it
(`environment.physics.engines`, empty = none). Turn Jolt on with `evoke id=builtin.physics preset=jolt` (`preset=off` turns it off),
MCP `physics action=settings set={"engines":["jolt"]}`, Artifacts > Tyr Artifacts > Physics, or the button in a Rigid Body's Inspector. The list
is there so that later engines can run beside Jolt in the same game; today `jolt` is the only one. While it is off there is no
physics world and no cost: rigid bodies stay put (Play logs a warning when the scene has some), `Physics::` queries find nothing, and
`Character::Move` uses the older controller. Plants and fluid boxes are separate and work either way; buoyancy too, but with Jolt off
floating hulls move on their own and nothing can push them (see Flot below).

Jolt is **Jolt Physics 5.7.0** (vendored in `third_party/JoltPhysics`, MIT; only `src/physics/Physics.cpp` sees
Jolt types, gameplay code uses plain records). The world is rebuilt from the scene at Play and dropped at Stop (the editor restores
the entities); outside Play it is built on demand for queries (MCP `physics`, editor tools) and follows edits.
- **What collides by itself**: every visible, non-skinned mesh with no Rigid Body is a static mesh collider (cached; an entity a
  script moves in Play becomes kinematic); terrain collides as surface-net tiles built round awake bodies, characters and queries
  (rebuilt when digs change the ground; raycasts use the terrain's exact ray test); floating hulls (Buoyancy) are Jolt bodies too
  (Flot, below), so **characters stand on boats and are carried by them**.
- **Rigid Body component** (Inspector > Add Component > Rigid Body, MCP `update_entity body={...}`, saved as `"body"`): motion
  static / kinematic / dynamic; shape box / sphere / capsule / cylinder / convex (hull of a mesh slot) / mesh (static or kinematic;
  dynamic bodies use the hull); size and offset in the entity's space (its scale applies; a new box fits the mesh; mesh and convex shapes follow the model and ignore them); mass (0 = from
  density, relative to water: a 1 m cube of density 1 weighs 1000 kg); friction, restitution, damping, gravity factor; layer;
  `sensor` (a trigger: reports what enters and leaves, pushes nothing); `continuous` (fast bodies: no tunnelling); `allowSleep`.
- **Layers**: object layers static, dynamic, debris, vehicle, ragdoll, character, bullet_proxy, trigger, with a fixed collision table
  (debris ignores characters, triggers ignore statics; MCP `physics action=layers` lists it). Queries choose a kind: all (default;
  triggers never hit), weapon, line_of_sight, ground, camera.
- **Fixed step**: `physics.rate` Hz (default 60), at most `maxSteps` per frame, poses interpolated between steps for drawing; kinematic
  bodies are moved over each step (they push and carry what is on them). Scene settings (MCP `physics action=settings`, saved as
  `environment.physics`): gravity, rate, maxSteps, interpolate, autoStatic, terrain, floaters, buoyancy, character jolt|legacy, characterMass,
  characterStrength.
- **Character controller**: `Character::Move` runs on Jolt's virtual character (`physics.character` jolt, the default): it slides along
  walls, steps up to `stepHeight`, sticks to the ground going down, rides moving platforms and boats, pushes dynamic bodies with its
  strength and is seen by triggers and queries. `legacy` keeps the older density-field controller (route planning `FindRoute` still
  uses that one).
- Hits report the entity, point, normal, distance, layer, the hit mesh slot's **material** and whether it was the terrain.
