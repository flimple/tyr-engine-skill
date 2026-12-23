### Renderers, upscaling, reflections and anti-aliasing

- **Screen-space reflections** (Window > Lighting > Screen Reflections, MCP `lighting ssr`,
  `Lighting::SetScreenSpaceReflections`; on by default): glossy surfaces (roughness < 0.5), puddles and wet ground
  reflect what is on screen; rays trace through the previous frame (one frame of lag on moving things), and where
  they leave the screen, reach the sky or pass behind something, the sky capture / reflection probe stays. Each step
  first tests an 8 x 8 px nearest-depth tile and skips the full-resolution depth where the ray is in front of it. About
  0.8 ms at 1080p on an RTX 4050 Laptop GPU. Ray-traced reflections replace them once the Direct3D 12 path exists.
- **Renderer: Direct3D 12 / Vulkan / Direct3D 11 / 11 on 12** (project setting `Renderer=` in the `.tyr` file; Window >
  Lighting > Renderer, MCP `lighting renderer=d3d12|vulkan|d3d11|d3d11on12`; applied the next time the project opens and
  in the next game build; `get_editor_state` / `lighting` report what runs). New projects use **Direct3D 12**; Vulkan 1.3 is the other native backend. The render
  passes are written once against the engine's GPU layer (`src/render/rhi/`) and look the same on every backend; each
  backend is native (Vulkan: dynamic rendering, descriptor sets from SPIR-V reflection, pipeline cache; Direct3D 12:
  command lists, descriptor heaps, root signatures, PSOs). Shaders stay HLSL: DXBC on Direct3D, SPIR-V through
  Microsoft's DXC (`dxcompiler.dll` next to the editor and in game builds; developers: `python tools/get_dxc.py`).
  Fallback when a backend can't start: Direct3D 12 -> Vulkan -> Direct3D 11 (`notice` says why; the editor console shows
  the start-up lines: what the project asked for, what was tried, why it failed). DLSS / DLAA run on
  Direct3D 12 and 11 (Vulkan: not yet). Engine developers: `TYR_D3D12_SYNC=1` (submit after every D3D12 command; crash
  logs name it), `TYR_VK_VALIDATION=1` (Khronos validation layer, if the Vulkan SDK is installed); startup problems
  before a project opens are logged to `%LOCALAPPDATA%/Tyr/Editor.log`.
- **NVIDIA DLSS Frame Generation** (Window > Lighting > Frame Generation, MCP `lighting frame_generation=off|2x|3x|4x`,
  `Lighting::SetFrameGeneration(1-4)`): in game builds on Direct3D 12 the game window presents 1-3 generated frames
  per rendered one (2x on RTX 40; 3x / 4x Multi Frame Generation on RTX 50, `Lighting::FrameGenerationMax()` says what
  the GPU can do). Needs TAA; Reflex low latency is on with it. The editor shows the setting; its own window doesn't
  generate frames. Measure a build with `<Game>.exe --benchmark 10 [--upscaler 0-5] [--frame-generation 1-4]
  [--out file.json]` (rendered and presented frames per second; frame times: median, p99, max, `hitches` = frames over twice the median and `hitch_frames` = [frame, ms, ms waiting in Present]: a hitch spent in Present is GPU work). The game ships sl.dlss_g / sl.reflex / sl.pcl and
  nvngx_dlssg next to the DLSS DLLs.
- **NVIDIA DLSS / DLAA** (Window > Lighting > Upscaler, MCP `lighting upscaler=dlaa|quality|balanced|performance|ultra_performance|off`,
  `Lighting::SetUpscaler(0..5)`, `Lighting::UpscalerAvailable()`): on NVIDIA RTX GPUs, through the Streamline SDK.
  DLAA replaces TAA's resolve at full size (best quality, ~+2 ms at 1080p on an RTX 4050); the DLSS modes render the
  scene smaller (Quality 1/1.5, Balanced 1/1.72, Performance 1/2, Ultra Performance 1/3) and upscale to the output
  (Sponza 1080p: TAA 9.6 ms, Quality 7.5, Performance 6.8, Ultra Performance 5.0 ms). Textures get a matching mip
  bias. Needs TAA on; without an RTX GPU / the DLLs it stays on TAA (`lighting` reports `dlss`: available or why not).
  The DLLs (`sl.*.dll`, `nvngx_dlss.dll`) sit next to the editor and are copied into game builds; developers fetch
  them once with `python tools/get_streamline.py`. Frame Generation / Multi Frame Generation need Direct3D 12 (planned).
- **Motion vectors** (automatic with TAA): every frame has a full-screen motion texture: the camera's motion from depth,
  plus everything that moved (or is skinned: last frame's bones) drawn with its own last-frame transform. TAA reprojects
  with it (fast spinning or moving objects keep no trails); DLSS and denoisers read the same texture.
- **Temporal AA** (Window > Lighting > Temporal AA, MCP `lighting taa`, `Lighting::SetTemporalAA`; on by default):
  every frame is shifted by a sub-pixel amount and blended with the reprojected earlier frames, on top of 4x MSAA.
  Wires, foliage and distant edges stay solid instead of breaking into dots, and the noise of soft shadows and fog
  averages out. Moving objects keep no trails (history from another surface is dropped by a depth test); very thin
  detail in fast motion fades toward its true coverage. Cost ~0.4 ms at 1080p on an RTX 4050 Laptop GPU.
- **Shipped games** check their content: every pak entry is verified in the background at start, and any modified or
  damaged data stops the game with a clear message. Reflection probes re-bake by themselves in the editor once the
  scene around them stops changing (Inspector "Bake Now" forces it); in Play and in games they bake on load and, with time of day on, again every half hour of the clock.
