### Joints, ragdolls and vehicles (v0.1.93)

Constraints, ragdolls and vehicles on Jolt (`src/physics/Rigs.*` for the components, presets and JSON; the Jolt side in
`PhysicsRigs*.inl`). They are built when Play starts with physics on (scene settings `engines ["jolt"]`) and rebuilt when a component
changes; outside Play they are data, drawn by the Scene view for the selection (anchors and axes, hinge rings, ragdoll capsules,
wheels with their travel, the centre of mass). Design: `docs/specs/Physics Joints, Constraints, Ragdolls and Vehicles on Jolt (Engine Research Doc).pdf`.
- **Joints** (Inspector > Add Component > Joint, one section per joint; MCP `joint`, `update_entity joints=[...]`; saved as `"joints"`):
  an entity holds up to 32, each tying its Rigid Body to another entity's body (`other`: id, `"#uid"` or name) or to the world (`""`).
  Types fixed, point, hinge, slider, distance, cone, swing_twist and six_dof (six axes, each free, limited or locked). `anchor`,
  `axis` and `normal` are in this entity's space; limits are degrees (hinge, cone, twist) or metres (slider, distance; < 0 = the
  length when built), soft when `limit_frequency` > 0. Friction, a motor (off, velocity, position; `target`, `motor_force`,
  `motor_frequency`, `motor_damping`; six_dof drives its first unlocked axis), `break_force` N and `break_torque` N m (0 = never;
  read from Jolt's lambdas each step), `collide` (the two bodies touch each other), `enabled`. Presets: door (hinge that falls shut),
  lever, drawbridge (motor-held), piston (slider with a motor), chain_link, rope_anchor (distance), trailer_hitch (cone), breakable_weld,
  grab, spring (soft distance), wheel_axle (velocity motor), ball_socket. A broken joint stays broken until `repair` or the next Play.
- **Ragdoll** (on a character's root; Add Component > Ragdoll; MCP `ragdoll`, `update_entity ragdoll={...}`; saved as `"ragdoll"`):
  builds one capsule per bone from the skeleton (bones shorter than `min_bone` merge into their parent; `mass` kg shared by bone
  length, `radius_scale`), joined by swing-twist joints with human limits (knees and elbows hinge), the pelvis as the root. `ragdoll
  action=plan` lists the bodies before Play; per-bone overrides (`bones [{bone, radius, mass_scale, cone, twist, exclude}]`).
  Modes: off, kinematic (bodies follow the animation and push what they touch), powered (motors pull each joint toward the animated
  pose with `strength`; the body can be knocked about) and limp. `hit` applies an impulse at a point, drops strength (a kinematic
  ragdoll turns powered until it recovers) and can knock it down; `get_up` blends from the simulated pose back to the animation over
  `blend_out` s. It reads its targets from whatever animated the bones this frame (Animation component or the older Animator) and
  writes the simulated pose after them, in `PhysicsAfterAnimation` (so its targets lag the animation by one frame). The ragdoll's
  bones get no automatic static colliders.
- **Vehicle** (on a dynamic chassis; Add Component > Vehicle; MCP `vehicle`, `update_entity vehicle={...}`; saved as `"vehicle"`):
  kinds car, motorcycle, tracked (tanks) and boat. Wheels are points in the vehicle's space with radius, width, steer, drive and
  handbrake, and an optional entity posed every frame ("Auto from children" takes children named wheel / track / roller / tire);
  engine torque and rpm range, gears with automatic or manual shifting, clutch, final drive, front / rear / all-wheel drive with a
  limited-slip share, tyre grip and slip curves, brakes, steering angle that narrows with speed, suspension travel, frequency and
  damping, anti-roll bars, centre of mass offset, downforce, collision tester (ray, sphere, cylinder), lean for motorcycles.
  Boats drive the Buoyancy component's first thruster and turn its first foil as the rudder (with or without Flot). `player_input`
  drives it with W/S/A/D, Space (handbrake) and Shift. Presets: sedan, sports_car, truck, buggy, motorcycle, tank, boat (they also
  set the chassis mass). Steering is + right.
- Artifact: `physics.rigs` (presets door, drawbridge, breakable_weld, lever, sedan).
