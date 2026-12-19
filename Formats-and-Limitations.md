# Supported formats and limitations

- **glTF 2.0:** node hierarchy, TRS or matrix transforms, triangle primitives,
  indexed and non-indexed geometry, normalized/sparse accessors,
  metallic-roughness factors, base color, normal, metallic-roughness, occlusion and
  emissive textures (first UV set), emissive (plus
  `KHR_materials_emissive_strength`), alpha mask, double-sided,
  `KHR_materials_unlit`, `KHR_lights_punctual`, cameras, skins (four joints per
  vertex), morph targets (position and normal offsets, `extras.targetNames`) and
  animations of translation, rotation, scale and morph weights, and geometry compressed with
  `EXT_meshopt_compression` (what gltfpack writes; fallback buffers are skipped), KTX2 textures through
  `KHR_texture_basisu`, and `MSFT_lod` levels of detail (as an LOD group). **Not supported:**
  morphed tangents and UVs, stored tangents (normal maps derive them per pixel),
  a second UV set, texture transforms, Draco compression (the loader reports a
  clear error).
- **KTX2 textures** (`.ktx2`, Basis Universal ETC1S or UASTC): import like other images and stay compressed on the GPU
  as BC7, ASTC 4×4 or ETC2, whichever it supports (plain RGBA on one with none, or for a size that isn't a multiple of
  4). Mip levels come from the file, so encode them with mips. A built game that uses KTX2 textures carries Basis
  Universal's transcoder (about 1 MB more). HDR KTX2 files aren't supported: use `.hdr` for HDR skies. Build
  Settings' *Compress textures* converts PNG and JPEG images and the PNG and JPEG textures inside `.glb` models (WebP
  images too in the editor, not in `messier build`); `.gltf` models with separate image files, and `.glb` models with
  several buffers or meshopt compression, keep their textures as they are.
- **OBJ/MTL:** `v/vt/vn/f` (polygons are fan-triangulated, negative indices
  allowed), `o`/`g`/`usemtl` groups, `Kd`, `Ke`, `Ns`, `d`/`Tr`, `Pm`/`Pr`,
  `map_Kd`, `map_Ke` and normal maps (`norm`, or `map_Bump`/`bump` as Blender writes
  them, with `-bm` as the scale).
- **Rendering:** up to 4,096 lights in view at a time: past that, the nearest and strongest ones (every directional
  light counts). Each pixel only works through the lights that reach it (clustered lighting), so many small lights are
  cheap, but a pixel that many lights reach still pays for each. Large groups of look-alike meshes (16 or more) are culled on the GPU where
  the browser supports it, and the ones nearer surfaces hide aren't drawn (occlusion culling), so the draw counts in the viewport's stats (instances, triangles, culled, occluded) trail the view by a
  few frames. Blended materials are sorted per object, not per triangle, so
  intersecting or self-overlapping transparent meshes can draw in the wrong
  order, and they cast no shadows. Shadows from one directional light, and from
  at most twelve spot lights or two point lights at a time. Image-based lighting
  comes from the sky only: reflections don't show other objects, and a flat
  *color* sky lights with a simple gradient instead.
- **2D:** text uses the browser's fonts through an `OffscreenCanvas`, without
  kerning or right-to-left shaping. 2D shapes aren't lit, don't cast shadows
  and don't collide. Text outlines reach about 0.15 × the font size. Masks are rectangles. A text field is one line,
  without selecting text with the mouse or Shift, and a dropdown shows all its options at once (no scrolling list).
  Typing on a touch screen goes through the browser's on-screen keyboard, which the automated tests don't cover.
- **Terrain:** heights are a square grid of 32 to 2,048 cells along a side, in a `.terrain` asset (one per terrain;
  binary, so they don't diff); a terrain is square and blends up to four splat layers. Its collider is a Rapier heightfield
  under a static Rigid Body with the *terrain* shape.
- **Physics:** one collider per body (no compound colliders), and a moving
  body's mesh collider is its convex hull. Only objects with a rigid body collide; use a static body for
  scenery. Water volumes are level boxes, and bodies float as eight parts of
  their collider's box (a sphere or a hull floats roughly). A slider joint's two bodies must
  start turned the same way. Rapier's WebAssembly adds about 4.5 MB (1.8 MB
  gzipped) to the editor and to every built game that uses physics (games that don't are built without it).
- **Skies:** panoramas are PNG, JPEG or WebP (8-bit, so *Brightness* stands in for real sky radiance) or Radiance
  `.hdr` (full brightness; top-down files with the usual run-length encoding, not `.exr`). Nothing occludes the sky
  light, so it reaches inside closed rooms too.
- **Levels of detail:** made by the engine's own simplifier on first use (a large mesh takes a moment), and never
  for skinned or morphing meshes; UV seams and hard edges stay where they are, which limits how far such meshes
  simplify. No hand-made levels (`MSFT_lod`) yet.
- **Fog:** exponential fog with an optional height falloff, the same color everywhere: no light shafts or fog lit
  by lamps, and a flat-color background isn't fogged.
- **Audio:** no reverb or doppler; the only effect is a bus's low-pass filter.
  Sound files are decoded whole into memory unless they stream (**Stream**). A
  streamed sound may start a moment late while it buffers, can't be played
  faster than 16× or slower than 1/16×, and its length is 0 until the browser
  has read the file's header. Up to 32 sounds play at once; another
  one-shot replaces the oldest. Sound is silent until the first click or key
  press on the page, as browsers require.
- **Scripts:** the Scripts tab has no type checking or autocompletion (open the
  project folder in an editor such as VS Code for that, or run `messier check`).
  Scripts run on the main thread, so an infinite loop freezes the page. Scripts
  import only from `'messier'` and from each other (`'./Name'`): no npm packages.
  Two scripts can't import values from each other (a cycle); one side can only
  import types (`import type`). An imported `let` that the exporting script
  reassigns later keeps the value it had when the importer compiled.
- **Editor:** renaming the project or a scene isn't part of undo.
