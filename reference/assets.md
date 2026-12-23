## 4. Assets

- **Models**: FBX, glTF/GLB, OBJ, DAE, 3DS, BLEND and ~40 more (Assimp). Import keeps the node hierarchy, meshes
  (split above 256 bones), materials, embedded and external textures, skinning, animations and morph targets.
  Import scale lives in `<model>.meta` (Inspector, file selected). A model placed in a scene becomes an entity tree
  whose root has the Animator.
- **Editable meshes** (`.tmesh`, the engine's own mesh asset): meshes modelled inside the engine, vertex by vertex
  and triangle by triangle. Claude builds them with MCP `create_mesh` (from vertices + triangles, or starting from a
  primitive) and changes them with `edit_mesh`: move / rotate / scale vertices, set positions, add vertices and
  triangles, delete, flip, extrude, inset, subdivide (linear with no cracks, or smooth: Loop, hard edges kept as creases),
  weld (keeps UV seams and hard edges), bevel (chamfer or rounded, by angle / hard edges / borders / region border), loop cut, bridge two holes, fill holes, mark edges hard or smooth, unwrap UVs into packed charts, merge vertices, mirror, array, solidify, recompute normals (auto keeps hard edges,
  smooth, flat), project UVs (box, planar, cylinder, sphere), move / scale / turn UVs, paint vertex colours, decimate (fewer triangles, shape kept), separate a region into its own mesh slot and material. `read_mesh` reports the topology (closed, open and non-manifold edges, hard edges, UV seams,
  degenerate / duplicate triangles, parts, UV area) to check a result, and lists normals, UVs, edges (kind and angle) and holes. Each `edit_mesh` call is one undo step. Editing a primitive or an imported mesh first copies it to
  `Assets/Meshes/<name>.tmesh` for that entity (Inspector: "Make Editable"); a `.tmesh` is shared by every entity
  using it. They behave like any model file: drag into the scene, materials per slot, packed into game builds.
- **Winding: faces must point out.** A triangle's front is the side its corners run **clockwise** when seen from (D3D: cross(b - a, c - a)
  points along the outward normal). Materials cull back faces, so a mesh wound the wrong way draws its *inside*: you see its far inner walls,
  lit from the wrong side, and cut ends look hollow. `create_mesh` / `edit_mesh` check every result and report `winding` (`inside_out`,
  `against_normals`, `closed`, `volume`): triangles wound against their own normals are turned round automatically (`turned`); a closed mesh
  whose faces enclose negative volume is reported but kept (an interior seen from inside - a room, a cave, a dome - is meant that way; for an
  object use `edit_mesh` op `flip all=true`, which turns the normals with the faces). Generated meshes follow the same rule (plants, terrain,
  primitives: core tests). Mirrored entities (negative scale) are drawn the right way round. **Check with `check_meshes`** after building or
  importing models: it lists every mesh the scene draws inside out (entities, terrain, vegetation) and `fix=true` repairs the wrongly wound ones.
- **Textures**: PNG, JPG, TGA, BMP, PSD, GIF, HDR, DDS, TIFF, WebP and anything Windows Imaging can read.
- **Materials**: per mesh slot. Types: Unlit, Standard (Metallic), Standard (Specular), Blinn-Phong, Lambert, Toon,
  Glass, Clear Coat, Cloth, Subsurface, Anisotropic. Blend: Opaque, Cutout, Transparent, Additive, Multiply.
  Cull: Back, Front, Off. Texture slots: Base Color, Normal, Metallic, Roughness, Metallic-Roughness, Occlusion,
  Emissive, Specular, Glossiness, Height, Opacity, Clear Coat, Sheen, Transmission, Anisotropy. Plus base colour,
  metallic, roughness, emissive + intensity, tiling, offset, alpha cutoff and the type-specific values.
  Imported materials are **shared** by every mesh that uses them: copy first (Inspector "New", or MCP
  `set_material unique=true`) to change one object only. Scene-local materials are saved inside the scene.
  Every color (materials, lights, sky) is picked in sRGB, as the color pickers show it; lighting runs in linear.
