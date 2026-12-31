## 5. C++ scripting (`tyr::`)

Every `.cpp` under `Assets/` is compiled (g++, C++20) into one module that the editor hot-reloads when files change
(or Ctrl+B / MCP `compile_scripts`). Headers next to scripts can be included with relative paths.

```cpp
#include <Tyr/Tyr.h>
using namespace tyr;

class Mover : public Script {
public:
    float speed = 4.f;
    Vec3 axis = { 0, 1, 0 };
    void Fields() override { Field("Speed", speed); Field("Axis", axis); } // editable in the Inspector
    void OnStart() override { Log::Info("%s ready", entity.Name().c_str()); }
    void OnUpdate(float dt) override {
        entity.Translate(Input::MoveAxis() * speed * dt);
        if (Input::KeyPressed(Key::Space)) entity.PlayAnimation("Jump");
    }
    void OnDestroy() override {}
};
TYR_SCRIPT(Mover)
```

Attach with Inspector > Add Component > Script (or MCP `update_entity add_scripts`). Scripts run only in Play mode.
Field types: `float`, `int32_t`, `bool`, `Vec3`. How each shows in the Inspector:

| Declaration | Inspector widget |
|---|---|
| `Field("Speed", f)` / `Field("Count", i)` / `Field("Axis", v)` | drag input (unbounded) |
| `Field("Coverage", f, 0.f, 1.f)` / `Field("Day", i, 1, 365)` / `Field("Offset", v, -5.f, 5.f)` | slider, clamped to the range |
| `Field("Weather", i, "Clear\|Rain\|Snow")` | dropdown; the value is the index |
| `Field("Enabled", b)` | checkbox |
| `ColorField("Tint", v)` | color picker (linear RGB, HDR allowed) |
| `Button("Strike lightning", b)` | button, active in Play: sets `b = true`; act on it in `OnUpdate` and set it back to `false` |

**Live fields in Play**: while Play runs in the editor, Inspector (and MCP `update_entity script_fields`) edits go straight
into the running script, and values the script changes show back in the Inspector every frame. Stopping Play restores
the values set before Play. A test scene can therefore expose its knobs as fields and be tuned live without
restarting. MCP `get_editor_state` lists each field's `min`/`max`, `options` and `widget` (`color`, `button`);
`update_entity` rejects values outside the range and takes a dropdown entry by index or by name.

API (all in namespace `tyr`):
- `Entity`: `Find(name)` (first match: names can repeat), `FromUid(uid)` / `Uid()` (identity kept across saves), `Create(name[, parent])`, `CreatePrimitive("Cube"[, parent])`, `Instantiate("Assets/x.fbx"[, parent])`,
  `FindChild(name)` (whole subtree), `Duplicate()`, `Destroy()`, `Name/SetName`, `Parent/SetParent(p, keepWorld)`,
  `ChildCount/Child(i)`, `Active/SetActive`, `Position/SetPosition`, `Rotation/SetRotation` (Euler degrees),
  `Scale/SetScale`, `WorldPosition/SetWorldPosition`, `Right/Up/Forward()` (world axes), `Translate`, `Rotate`,
  `LookAt(point)`, `PlayAnimation(clip)/StopAnimation/SetAnimationSpeed/AnimationTime`,
  `BlendShapeCount/BlendShapeName/SetBlendShape(name, w)/BlendShape(name)`, `SetColor(r,g,b,a)`,
  `SetEmission(r,g,b,intensity)` (both give the entity its own material copy), `GetScript<T>()`, `AddScript("Class")`,
  light component: `HasLight`, `LightColor/SetLightColor(Vec3 sRGB)`, `LightIntensity/SetLightIntensity`,
  `LightRange/SetLightRange`, `SpotAngle/SetSpotAngle` (full cone, degrees), `CookieFrame/SetCookieFrame` (the cookie
  flipbook's frame while its fps is 0), `CookieFps/SetCookieFps`, `Volumetric/SetVolumetric` (beams in the fog),
  `PostVolumeWeight/SetPostVolumeWeight` (a post volume's weight 0..1; -1 without one).
- `Lighting::` the scene's lighting settings: `Exposure/SetExposure(EV)`, `SkyIntensity/SetSkyIntensity`,
  `Ambient/SetAmbient`, `SkyColor/HorizonColor/GroundColor` and their setters (sRGB), `FogDensity/SetFogDensity`
  (0 = off), `FogColor/SetFogColor`, `HighContrast/SetHighContrast(bool)` (for an accessibility option in the game's
  menu), `TemporalAA/SetTemporalAA(bool)` (graphics option), `ScreenSpaceReflections/SetScreenSpaceReflections(bool)`, `Upscaler/SetUpscaler(0..5)`, `UpscalerAvailable()`, `Fxaa/SetFxaa(bool)`, `WaterQuality/SetWaterQuality(0..2)` (graphics option), `FrameGeneration/SetFrameGeneration(1-4)`, `FrameGenerationMax()`, time of day: `TimeOfDayEnabled/SetTimeOfDayEnabled(bool)`,
  `TimeOfDay/SetTimeOfDay(hours)`, `Latitude/SetLatitude(deg)`, `DayOfYear/SetDayOfYear`, `DayLength/SetDayLength(real
  minutes)`, `SunDirection()` (towards the sun), `AutoExposure/SetAutoExposure(bool)`, `Bloom/SetBloom(intensity; 0 =
  off)`, `PhysicalSky/SetPhysicalSky(bool)`, `Haze/SetHaze`, `Stars/SetStars(brightness; 0 = off)`, `MoonDirection()`,
  `MoonPhase()` (0 new .. 1 full), `CloudCoverage/SetCloudCoverage(0..1; < 0 = volumetric clouds off)`,
  `CloudType/SetCloudType`, `SetSkyPreset(SkyPreset::BrokenDeck)` (a whole sky; script API v41), `Wind()/SetWind(speed, directionDegrees)`.
- `Weather::` — `Set(WeatherPreset::Rain, seconds)`, `Current()` (preset, -1 custom), `TransitionProgress()`,
  `Precipitation/Snowfall/SetPrecipitation(intensity, snowfall)`, `Wetness/SnowCover/SetSurfaces(wet, snow, automatic)`,
  `Lightning/SetLightning(perMinute)`, `Strike()`, `StrikeCount()`, `ThunderCount()`, `LastStrikePosition()`,
  `LastStrikeDistance()`, `SecondsSinceStrike()`, `Flash()`, `Scheduled/SetSchedule(on, interval, transition)`,
  `Weight/SetWeight(WeatherPreset, weight)`. Thunder: `if (Weather::ThunderCount() != heard) { heard = ...; PlayThunder(); }`. Play-mode changes revert on Stop.
  Weather events (v42): `SendEvent(preset, seconds, fromDegrees, radius)`, `SendEventTo(preset, place, ...)`, `StopEvent(id, seconds)`, `LookForEvents(from)`, `EventId/EventPreset/EventStrength/EventPosition/EventRadius/
  EventDistance/EventArrives(index)`, `ThunderLoudness()`, `ThunderDistance()`, `ThunderPosition()`.
- `Entity::ContrastRole/SetContrastRole(Role::Player | Ally | Enemy | Interactive | None)`: High Contrast coloring.
- `Scene::Find(name)`, `Scene::Raycast(origin, dir, &dist)` (closest mesh hit).
- `Realm::` (script API v33; section 3): `Load(path, LoadOptions{ mode = Mode::Additive | Single | Merge, async, hidden,
  persistent, lead, renameClashes, takeEnvironment, offset, yaw })` returns the new realm's id (built after this frame's
  updates), `LoadAsync(path, mode)`, `Unload(id)`, `Merge(from, into, takeEnvironment)`, `Travel("Assets/Realms/Cave.drealm" or
  a loaded realm's name, Transition{ fx = Fx::Fade | Cut | WipeLeft | WipeRight | WipeUp | WipeDown | Iris | Diamond | Blinds |
  Custom, out, in, hold, color, loadingBar, additive })`, `Travelling()`, `Cover()` (0..1: draw a Custom transition with it),
  `TravelsFinished()`, `Count()`, `At(i)`, `Find(nameOrPath)`, `Of(entity)`, `Move(entity, id)`, `StateOf(id)` -> `State::Loaded |
  Queued | Reading | Building | Failed | None`, `Loaded(id)`, `Progress(id)`, `Name / Path / Error(id)`, `Visible / SetVisible`,
  `Persistent / SetPersistent`, `IsLead / SetLead`, `SetTarget(id)` (where entities scripts create go). Example, a door:
  `Realm::Travel("Assets/Realms/Crypt.drealm", { Realm::Fx::Iris, 0.6f, 0.6f })`. A shipped game reads realms from its pak:
  tick them in Build Settings. The enums are also `RealmMode`, `RealmFx`, `RealmState` (the same types), and `LoadWith(path, mode,
  async, hidden, persistent, lead, offset, yaw)` / `TravelTo(to, fx, out, in, hold, color, additive)` take plain values: they are
  the visual-script nodes Load With and Travel To (v0.1.75). Streaming by distance (v0.1.77): `SetStreaming(on)` / `Streaming()`,
  `StreamFrom(entity)` (measure from the player instead of the main camera) / `StreamFromCamera()`, `Streamed(id)` (a Realm
  Stream loaded it and will unload it).
- `Terrain::` (script API v20): `At(pos)` -> `Info{ terrain, height, normal, slope, biome, layers[4], moisture, temperature, flow, curvature, density }`,
  `HeightAt(x, z, fallback)`, `IsSolid(pos)`, `Raycast(origin, dir, max)` -> `Hit{ hit, distance, point, normal }`; digs `Dig(centre, radius)`,
  `DigTunnel(from, to, radius)`, `DigBox(centre, halfSize)`, `Fill`, `Smooth`, `Flatten(centre, radius, y)` (return the chunks touched);
  `Save()`, `Load()`, `Reset()`, `PolicyAt(pos)`; replication `ChangedChunks()` -> `Chunk{ x, y, z }`, `ChunkBytes(chunk)`,
  `ApplyChunkBytes(bytes)`, `StateHash()`; `Set/Get(key)` for "quality", "lod_distance", "remesh_per_frame", "policy", "reset_timer", "landform" (0..5), "caves" (0..1, 0 = landscape only), "seed", "dig_roughness". See Terrain in section 4.
- `Character::` (script API v21; v0.1.66: on Jolt, see Physics in section 4): `Move(entity, velocity, jump, Settings{ radius, height, stepHeight, maxSlope, gravity, jumpSpeed })` ->
  `State{ grounded, groundNormal, slope, blocked, verticalSpeed }` (one step per update; the entity's position is the feet);
  `FindRoute(from, to, settings, spacing, speed, maxWade, margin)` -> `Route{ planned, reached, planLength, walkLength, seconds, maxSlope,
  maxStep, minClearance, minHeadroom, waterCrossings, chunkCrossings, obstructions, path }`. See Terrain > Routes in section 4.
- `Physics::` (script API v31, water v34, Jolt; see Physics in section 4): `Raycast(origin, dir, max, Query, ignore)` -> `Hit{ entity, point,
  normal, distance, layer, material, terrain }` (`hit.entity.Valid()` = something was hit), `RaycastHit(origin, dir, max, &entity,
  &point, &normal)` (a bool, for visual graphs), `SphereCast(origin, radius, dir, max)`, `CapsuleCast(origin, radius, height, dir, max)`,
  `OverlapSphere(centre, radius)`, `OverlapBox(centre, halfExtents, rotationDegrees)` -> entities; `Query::All|Weapon|LineOfSight|Ground|Camera`.
  Bodies: `Velocity`, `AngularVelocity`, `SetVelocity`, `SetAngularVelocity`, `AddForce(e, f[, atPoint])` (lasts one step),
  `AddImpulse(e, j[, atPoint])`, `AddTorque`, `AddAngularImpulse`, `BodyState(e)` (0 none, 1 static, 2 kinematic, 3 asleep, 4 awake,
  5 trigger). Water (Flot, API v34): `SetBuoyancy(e, k)`, `Buoyancy(e)`, `SetWaterDrag(e, linear, angular)`, `SetWaterFlow(e, k)`,
  `InWater(e)` -> `WaterState{ water, submerged, surface, flow }` (`state.InWater()`: wet at all; `surface` m above the body's centre),
  `Submerged(e)` (0..1), `SetWaterCurrent(water, Vec3)`. Triggers (Rigid Body with `sensor`): `Entered(trigger)` / `Exited(trigger)` (this frame), `Inside(trigger)`,
  `FirstEntered`, `FirstExited`, `InsideCount`. `Contacts(e)` -> `Contact{ other, point, normal, speed }` (bodies that started touching e this frame).
- `Animation::` (script API v35; skeletal animation, the Animation component on the entity or its nearest ancestor; see Skeletal
  animation in section 4): `SetFloat(e, param, v)`, `SetBool`, `SetInt`, `Trigger(e, param)`, `GetFloat`, `GetBool`, `Curve(e, name)`
  (a float curve of the playing clips), `State(e, layer)` (the state's name; one clip: its name), `StateTime`, `InState(e, state)`,
  `Travel(e, state, blend, layer)` (go now), `Play(e, clip, loop, speed)` (one clip instead of the graph), `Pause`, `Resume`,
  `SetSpeed`, `Time`, `SetTime`, `Events(e)` (names passed this frame), `HasEvent(e, name)`, `RootMotionDelta(e)` -> `RootMotion{ delta,
  yaw }` (with root motion `report`), `SetIKWeight(e, ik, w)`, `SetIKTarget(e, ik, Vec3)`, `SetPhysicsWeight(e, bone, w)` (ragdolls),
  `PhysicsWeight`, `Bone(e, name)` (the bone's entity: attach a weapon). Calls return false / 0 without an Animation component.
  The older `entity.PlayAnimation(clip)` drives the Animator of imported models.
- `Cloth::` (script API v32; see Cloth, ropes and cables in section 4): `Reset(e)` (back to the pose, at rest), `Teleport(e, delta)`,
  `Wake(e)`, `SetBlend(e, 0..1)` (0 the animated pose, 1 simulated), `SetPinned(e, particle, pinned)`, `ParticleCount(e)`,
  `Particle(e, i)` / `ParticleVelocity(e, i)` (world, last frame). `Rope::` : `Length(e)`, `Tension(e)` (N), `SetLength(e, m)` (winch),
  `Point(e, t)` (t 0 start .. 1 end, world), `Attach(e, end, target, offset)`, `Detach(e, end)`. Calls return false (or -1) when the
  entity has no running cloth or rope.
- `Joint::` (script API v39; see Joints, ragdolls and vehicles in section 4): `Count(e)`, `Get(e, index)` -> `Joint::Info{ running,
  broken, force, torque, position }`, `BreakNow(e, index)`, `Repair(e, index)`, `SetTarget(e, target, index)` (motor: degrees or m),
  `SetEnabled(e, on, index)`, `SetMotor(e, Joint::Motor::Off|Velocity|Position, index)`, `Breaks()` -> the `Joint::Break{ entity, index }`
  list of joints that broke this frame. `Ragdoll::` : `SetMode(e, Ragdoll::Mode::Off|Kinematic|Powered|Limp)`, `Get(e)` ->
  `Ragdoll::Info{ running, mode, down, strength, blend, pelvis }`, `Hit(e, point, impulse, strengthDrop)`, `GetUp(e)`, `IsDown(e)`.
  `Vehicle::` : `Drive(e, throttle, steer, brake, handbrake)` (kept until changed; steer + right), `Shift(e, gear)`, `Get(e)` ->
  `Vehicle::Info{ running, speed, rpm, gear, wheelsOnGround, throttle, steer, brake, handbrake }`, `Speed(e)` (m/s),
  `GetWheel(e, i)` -> `Vehicle::Wheel{ running, contact, suspension, longSlip, latSlip, rpm, steer }`. Calls return false (or 0) when
  the entity's joint, ragdoll or vehicle is not running (outside Play or with physics off).
- `Audio::` (script API v36; see Audio in section 4): `Play(sound, volumeDb, pitch, bus, loop, fadeIn)` and `PlayAt(sound, pos, volumeDb,
  pitch, bus, loop)` -> a voice id (`Audio::Voice`, 0 = none; `sound` a project path, a `.tsound` or wav / mp3 / ogg / flac), `Stop(v, fade)`,
  `IsPlaying(v)`, `SetVolume(v, db, fade)`, `SetPitch(v, semitones)`, `SetOcclusion(v, 0..1)`, `SetPosition(v, pos)`; an entity's Audio Source:
  `PlaySource(e)`, `StopSource(e, fade)`, `SourceVoice(e)`; buses (`Bus::Own|Master|Music|Sfx|Ambience|Voice|Ui`): `SetBusVolume(b, db, fade)`,
  `BusVolume(b)`, `PauseBus(b, paused)`; snapshots: `SetSnapshot(name, fade)`, `DefineSnapshot(name, master, music, sfx, ambience, voice, ui)` (dB).
- `Saga::` (script API v38; see Saga in section 4): `Play(path)` / `PlayFor(path, owner)` / `PlayOn(e)` (the entity's Saga Player) -> a
  handle (0 = it did not start), `Stop(h, restore)`, `Skip(h)` (to the end: its end state applies, skipped events still fire; false when
  not skippable), `Pause(h, paused)`, `Seek(h, seconds)` (no events fire), `SetSpeed(h, speed)`, `Time(h)` (-1 when not playing),
  `Length(h)`, `IsPlaying(h)`, `IsPaused(h)`, `AnyPlaying()` (hold the player's input during a cutscene), `Bind(h, binding, entity)`,
  `PollEvent(h)` (the next event name or `marker:<name>`, "" when none: call it until ""), `SetSubtitles(on, scale, backing)`.
- `Nav::` (script API v40; see Navigation meshes and AI in section 4): `Profile(name)`, `Ready(profile)`, `FindPath(from, to,
  profile, &partial)` -> corner points, `PathLength`, `Nearest(p, &out, searchRadius)`, `Raycast(a, b, &hit)` (true: a wall of the
  navmesh between them), `RandomPoint(around, radius, &out)`, `AreaAt(p)` -> `Nav::Area`, `SetLinkOpen(linkEntity, open)` (doors).
- `Agent::` (Nav Agents): `MoveTo(e, target)`, `Stop`, `Steer(e, velocity)` (drive it yourself, avoidance kept), `Teleport(e, pos)`,
  `SetParamsChanged(e)` (after editing its component), `Running`, `Moving`, `Arrived`, `PartialPath`, `OnLink`, `Speed`,
  `Remaining` (m along the path), `Velocity`, `Target`.
- `AI::` (AI components): `MakeNoise(pos, radius, loud, source)`, `AwarenessOf(e)` -> `AI::Awareness`, `TargetOf(e)`,
  `SetAwareness(e, level, target)`, `SetAwarenessAt(e, level, lastKnown)`, blackboard `SetValue` / `SetNumber` / `SetPosition` /
  `Value` / `Number`, `SetTree(e, tbtFile)`, events from `event` tasks this frame: `EventCount()`, `EventSource(i)`, `EventName(i)`,
  `EventValue(i)`.
- `Music::` (script API v36; interactive music from a project with music enabled): `Play(sound, segment, fade)`, `Stop(fade)`,
  `SetIntensity(0..1, seconds)` (layers fade in and out by their range), `GoTo(segment, MusicSync::Table|Now|Beat|Bar|SegmentEnd, fadeBeats)`,
  `SetLayerGain(layer, db)`, `Stinger(sound, sync)`, `Beat()` (beats since it started, -1 stopped), `Playing()`, `Segment()`, `Events()` ->
  `MusicEvent{ kind ("cue", "segment", "stopped"), name, beat }` (since the last frame: wait for a cue to time a door or a line of dialogue).
- `Vfx::` (script API v37; see Particles, VFX and decals in section 4): an entity's VFX Emitter: `Play(e)`, `Stop(e, clear)`, `Restart(e)`,
  `Burst(e, count)`, `LiveCount(e)`, `SetEffect(e, effect)`; `Spawn(effect, pos, rotationDeg, scale)` -> a one-shot effect that removes itself
  when done; `SetQuality(0..3)`, `Quality()`.
- `Decal::` (script API v37): `Spawn(texture, pos, normal, size, life, fade)` and `SpawnTinted(texture, pos, normal, rgb, alpha, size, life, fade)`
  stamp a transient decal (`texture` "builtin:bullet_hole" etc. or a project texture; it lasts `life` seconds and fades over the last `fade`);
  `Clear()` removes them all.
- `Links::` (script API v24, artifact links): `Get(from, to, signal)` -> `Info{ exists, on, scale, offset, min, max, lag }`, `IsOn`,
  `SetOn(from, to, signal, on)` (e.g. `Links::SetOn("weather.system", "vegetation.forest", "wind", false)`: a forest that ignores the
  weather), `Add(from, to, signal, scale, offset, min, max, lag)` (one link per input; ends may be `"setting:<post key>"`, e.g.
  `Links::Add("weather.system", "setting:wet_lens", "rain")`), `SetOwnWind(from, to, speed, direction)` (a wind link while off), `Remove`, `Signal(from, signal)` (what an artifact puts out now). v28: `SetFlag(name, value)` / `Flag(name)` (what `flag` logic nodes read), `NodeValue(id)`, `SetGate(from, to, signal, node)` (the link flows only while the node is true; "" removes the gate). See
  Artifact links in section 4.
- `Water::At(pos)` -> `Info{ body, surface, depth, normal, flow, foam, type }`, `Water::HeightAt(x, z, fallback)`,
  `Water::IsUnderwater(pos)`: the water body over a point, the same surface that is drawn (script API v6).
- `Input::KeyDown/KeyPressed/KeyReleased(Key::W)`, `MouseDown/MousePressed(MouseButton::Left)`, `MousePosition`,
- `Input::MouseRay(origin, dir)` / `ScreenRay(screenPos, origin, dir)` (v0.0.71): a world ray from the main camera through the mouse /
  a point of the game's view (the editor's Game panel, the player's window) - picking with `Scene::Raycast`, dragging.
  `MouseDelta`, `MouseWheel`, `MoveAxis()` (WASD/arrows as x/z in -1..1). Mouse lock (API v29): `LockMouse(bool)` (hidden and
  held in the game view; `MouseDelta` keeps moving: mouse look), `HideMouse(bool)`, `MouseLocked()`. In the editor Escape frees the
  mouse while playing and a click in the Game panel takes it again; stopping Play frees it. The Player controller locks it (field
  "Lock mouse").
- `Time::Delta()`, `Time::Now()`, `Time::Frame()`; `Log::Info/Warn/Error(printf-format)`.
- `UI::` (script API v18) game UI: `Show/Hide(document)`, `SetText/SetValue/SetOn/SetVisible/SetEnabled/SetImage/SetAlpha/SetColor(path, ...)`,
  `Set(path, key, json)`, `Get/Value/IsOn/Text(path)`, `Clicked/Changed/Submitted(path)`, `Cancelled()`, `Play(document, animation)`,
  `SetLanguage`, `IsPointerOverUI`, `SetScale`; paths are `"Document/widget"` (see Game UI). v19: `Instance(document, entity)` (a
  copy bound to an entity: nameplates; returns its name "Nameplate#12"), `Focus(path)`. Animations (engine 0.1.67, same API
  version): `Stop(document, animation = "", restore = false)`, `Pause`, `Resume`, `Seek(document, animation, seconds)`,
  `SetSpeed`, `IsPlaying`, `AnimationTime`, `Finished(document, animation)`, `Marker(document, name)`.
- `Screen::Text(x, y, text, color)` (script API v17): a line of text over the game view for this frame - call it every
  update; x, y 0..1 of the view (0, 0 = top left), color 0..1. For test controllers, readouts and hints (the editor's Game
  panel and the player's window; MCP `get_editor_state` lists the lines as `screen_text`). Not a game UI.
- `Vec3` (+ - * /, Length, Normalized, Dot, Cross, Lerp, Distance, Zero/One/Up/Right/Forward), `Math::Pi, Clamp, Lerp,
  Radians, Degrees, Sin, Cos, Atan2, Abs, Min, Max, Sqrt, Pow, Floor, Sign, MoveTowards, Random(lo, hi), RandomInt`.
- `Text::FromFloat/FromInt/FromBool/FromVec3`, `Join`, `Equals`, `Contains`, `Length` (handy in visual scripts).

Rules and safety:
- Call the API only from the main thread (inside the callbacks). Calls from other threads are refused.
- Crashes are isolated: null/out-of-range access, division by zero, infinite loops (watchdog), stack overflow,
  `exit()`, uncaught exceptions and undefined behaviour stop **only that script**, with file:line in the console;
  Play pauses on the crash. Fix the code, recompile, play again.
- Dev builds compile with `-O1 -g` + UB sanitizer traps, `_GLIBCXX_ASSERTIONS`, stack protector; shipping builds `-O2`.
- `thread_local` is not allowed (shipping builds load scripts from memory). Use members or statics.
- Spawning is capped (50k per frame, 2M total) to stop runaway loops.

Compile from a terminal: `TyrEditor.exe --compile-scripts path\to\Game.tyr` (gcc-style errors on stdout, exit code 0/1).
