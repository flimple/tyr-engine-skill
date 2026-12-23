### Materials, shading and layered paint

- **Shading**: physically based (GGX + Smith + Schlick, Lambert diffuse) for every material type: metallic and
  specular workflows, Blinn-Phong/Lambert mapped onto it, Toon (bands = toon steps), Glass (IOR Fresnel), Clear
  Coat (second smooth layer), Cloth (sheen), Subsurface (wrapped, tinted diffuse), Anisotropic (stretched highlight).
  Sky light = hemisphere diffuse + reflections of the sky (split-sum). Occlusion maps darken the sky light.
- **Normal maps**: OpenGL convention (+Y = up in the image, as Blender/Substance/glTF export). No tangents needed
  (derived per pixel). **Height maps** (white = high) add parallax occlusion: set the material's height scale
  (UV units, ~0.02–0.08). Since v0.1.43 (surface detail): the march takes adaptive steps (more at grazing angles),
  intersects the last segment exactly, fades out by the texel footprint (no shimmer far away, no cost there either), writes its
  depth (objects standing on a parallax floor sink into its relief) and at `surface_quality=ultra` the sun casts the relief's own
  shadows; vertex colour alpha paints the depth down to 0 (edges meeting flat neighbours). 16-bit grey height maps load as 16-bit
  (no terracing). Normal maps add their mip-filtered spread to the roughness (Toksvig), so bumpy metal does not sparkle far away.
  `lighting surface_quality=low|medium|high|ultra` (default ultra; low = no parallax; medium / high fewer steps, no relief
  shadow) and `lighting debug_view=surface_detail` (parallax steps: blue few .. red many; grey = no parallax).
- **Breaking the tiling on any material** (v0.1.45, terrain / forest update, spec C; `set_material anti_tiling=hex projection=triplanar
  tile_contrast= macro_variation=`, Inspector > material > Anti-tiling / Projection / Tile Contrast / Macro Variation):
  `anti_tiling` is **auto** on every material (v0.1.66): a texture that repeats (tiling other than 1, or a material library set) is
  drawn as upright copies offset by whole pattern units, so a brick wall keeps its courses but never shows the same patch twice.
  Each object gets its own offsets (two copies of a crate carry different stains), and from afar, with several tiles in view, the
  texture's own big blotches are evened out (give large surfaces some `macro_variation`, which never repeats, instead).
  The spacing is measured from the texture itself (bricks, planks; organic textures take any offset); textures made for one
  mesh's UVs (a model's own maps), cut-outs, glass and glowing signs are left alone. So don't set it; override it only when it guesses wrong:
  `pattern` with `pattern_repeat` [units across, units up] one texture (5 bricks and 7 pairs of courses = [5, 7]; 0 = any offset),
  `hex` (three samples turned at random per cell of a triangle grid, blended by sharpened weights, `tile_contrast` 0..1: for sand, moss
  and other textures with no up), or `off`. On layered materials each layer takes its own material's setting (hex there = upright
  copies at any offset). `projection` triplanar / biplanar maps the textures in world space (the material's tiling = repeats per metre; no UVs
  needed, no stretch on cliffs, rocks, imported scans); biplanar takes the two strongest of the three (2 samples instead of 3).
  `macro_variation` 0..1 adds brightness patches over metres. Costs: pattern 1 sample, 2 in the blend zones, hex x3, triplanar x3, both x9; parallax works with
  pattern and is off with hex or a projection. The terrain has its own (see Terrain surface).
- **Layered materials and vertex paint** (v0.1.66, research "Vertex Blending and Painted Layered Coatings"; `set_material layers=[...]`,
  `paint`, Inspector > material > Layers, Inspector > Mesh Renderer > Vertex Paint): a material can take up to 3 materials as layers
  over it. Each object's mesh slot keeps its own paint, three bytes x 4 per vertex: the 4 weights (the material and its layers, always
  summing to 1), tint, roughness offset, deposit height and coat thickness; a curvature value is baked from the mesh. The blend is
  height-aware (each layer's height map, or 0.5, remapped by its `height` range, plus its weight and the deposit; the layers within
  `layer_transition` of the highest win), the edge is broken up by object-space noise (`layer_warp`, `layer_warp_scale`), and every
  attribute uses the same blend weights. `blend` replace lerps the normals, overlay adds the layer's relief to the base's (RNM at high
  and ultra). `cavity` > 0 pulls a layer into creases, < 0 onto edges; `edge_width` draws a band of `edge_color` / `edge_roughness` /
  `edge_height` along a layer's border (ultra). The coat (paint channel `coat`, material `coat_color`, `coat_roughness`, `coat_darken`)
  sits after the blend: it darkens and saturates the albedo less in occluded spots, lowers the roughness, flattens the normal and adds
  a second specular lobe (high and ultra); emission is untouched. Strokes are recorded in the mesh's own space (position falloff, so
  UV seams paint alike), saved in the scene (`"paint"` on the mesh slot) and baked again when the mesh changes; skinned and morphed
  meshes are painted in bind pose. Tiers follow `lighting surface_quality`: low 2 layers by weight, medium 3 by height with breakup,
  high 4 with the coat lobe and RNM, ultra + edge bands. The layered shader compiles in the background at start; until it is ready
  layered materials draw as their base. Not layered yet: the depth prepass, shadows and ray tracing use the base material; world
  projection and parallax are off on layered materials; a shader graph material ignores its layers.
