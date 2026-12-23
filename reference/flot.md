### Flot: buoyancy on Jolt (v0.1.76)

One buoyancy system for every body in every water (artifact `physics.flot`, `evoke id=physics.flot` with preset default (a crate),
barrel, sinks or boat; it turns Jolt on and makes a pond when the scene has no water). Two kinds of floating body share it:
- **Any dynamic Rigid Body** (crates, barrels, debris, a dropped weapon) floats or sinks by its own density: Jolt computes the wet
  volume of its real shape against the water's surface (a plane fitted to the waves under bodies wider than 1.5 m), lifts it at the
  centre of what is under water (so it rights itself or rolls as its shape says), slows it with quadratic water drag and carries it
  with the water's motion: the body's `current` and how fast the surface rises and falls under it. Rigid Body fields (Inspector,
  MCP `update_entity body={...}`, saved): `buoyancy` (0..10, 1 = what its volume displaces; 0 = no lift, it still feels drag),
  `waterDrag` (0..100, default 0.5), `waterAngularDrag` (default 0.05), `waterFlow` (0..10, how much the current and waves carry it, 0 =
  still water). Ocean and coastal water weigh 1025 kg/m3, the rest 1000. A sleeping body in still water stays asleep.
- **Buoyancy hulls** (the Buoyancy component: boats, rafts, pontoons, submarines; box or mesh hull, thrusters and foils, wakes, surf) keep
  their hull model (the forces described under Water), but in Play with Jolt on a root floater **is a dynamic Jolt body**: the hull
  model works out its velocity each physics step and Jolt moves it and resolves its contacts, so crates, characters, docks and other
  boats push it, it pushes them, and a load on its deck sinks it deeper. Its mass and inertia come from the hull (its Rigid Body's mass
  is not used; give the Rigid Body friction, restitution, `continuous` or a layer if needed). Its collider is the hull's convex shape
  (keel) plus the meshes as a deck: crates and characters stand on the deck, the keel meets the dock, the ground and other hulls.
- **One-way floaters**: a floater whose Rigid Body is kinematic or static, a child floater (it rides its parent), or any floater while
  Jolt or the `floaters` switch is off moves on the water alone and bodies can't push it (a boat a script steers by position).
  The Inspector's Buoyancy section and `get_entity` buoyancy.mode say which way a floater runs; in Play buoyancy.jolt is true when
  Jolt drives it. No more two solvers fighting over one body: a floater with a dynamic Rigid Body is one Jolt body.
- **Water current** (`water={current: [x, z]}` m/s, Inspector Water > Current, `Physics::SetWaterCurrent`): rivers and tides. Bodies, hulls,
  cloth and ropes drift with it; the drawn surface does not scroll with it. `Water::At` returns it as the flow.
- **Cloth and ropes** float too (physics setting `buoyancy`): each particle feels the water under it, so a tarp lies on a pond, a sail
  dragged in the sea drifts and a rope's end floats.
- Scene setting `buoyancy` (MCP `physics action=settings set={buoyancy}`, default on): off = only Buoyancy hulls float.
- `get_entity` body in Play: `water` {body, submerged 0..1, surface_above_center m, flow [x, y, z]}.
