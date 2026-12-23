### Shader graphs

- **Shader graphs** (`Assets/**/*.tshader`, Assets > New Shader Graph): node graphs that drive a material's surface,
  like Unity Shader Graph or Unreal's material editor, edited in the same graph editor as visual scripts. The
  **Material Output** node takes Base Color, Metallic, Roughness, Normal (tangent space), Emission, Alpha and
  Occlusion; unlinked outputs keep the material's own values, and the material's Type still picks the lighting
  model (Standard, Toon, Unlit, ...). Nodes: inputs (UV, World Position/Normal, View Direction, Vertex Color, Time,
  Screen Position), constants, math (Add ... Remap, Dot, Cross, Lerp, Smoothstep), Split/Combine, UV (Tiling And
  Offset, Panner, Rotate), textures (Sample Texture 2D (sRGB color), Sample Texture 2D (Data), Sample Normal Map),
  procedural (Gradient Noise, Voronoi, Checkerboard), effects (Fresnel, Posterize). Graph variables are the
  material's **parameters** (float, color, vector, texture): pick the graph in the Inspector's material section
  (Shader Graph) and each material sets its own values, like Unity material properties. Saving a graph updates every
  material using it; the generated HLSL is stored in the scene, so shipped games don't need the graph files.
  **Shader text** (`.tsl`): the same graph as text, opened and saved by the same editor (a material can use either):
  `param color Tint = (1, 0.5, 0.2, 1);` / `param texture Albedo = "Assets/T/rock.png";` then lines `name = expr;` and
  the outputs `baseColor / metallic / roughness / normal / emission / alpha / occlusion = expr;`. Every node has a
  function: `sample(tex, uv)`, `sampleData`, `sampleNormal(tex, uv, strength)`, `noise(uv, scale)`, `voronoi`, `checker`,
  `panner(uv, speed)`, `tiling(uv, tiling, offset)`, `rotate`, `fresnel(power)`, `posterize`, `lerp`, `clamp`,
  `smoothstep`, `remap`, `pow`, `min`, `max`, `step`, `fmod`, `dot`, `cross`, `distance`, `length`, `normalize`, `sin`,
  `cos`, `abs`, `sqrt`, `frac`, `floor`, `saturate`, `oneMinus`, `combine(r, g, b, a)`; operators `+ - * /`; tuples `(a, b, c, d)`;
  swizzles `.r .xy`; inputs `uv position normal view vertexColor screen time sinTime cosTime`. Any other HLSL function
  becomes a **Custom Expression** node (`$a .. $d` = its inputs), so nothing is refused. `convert_graph` turns one form
  into the other.
