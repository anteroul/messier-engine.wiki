# Development

Building Messier from source, running its tests, and finding your way around the repository. Before changing
the engine, read [AGENTS.md](https://github.com/anteroul/messier-engine/blob/main/AGENTS.md): it covers the architecture, the invariants and the workflows.

## Running on NixOS (flake)

The flake provides Node.js 22 and everything else you need. You don't have to
install Node globally.

```sh
# Start the dev server (runs `npm install` on first use), then open http://localhost:5173
nix run

# Or work inside a dev shell with node/npm on PATH
nix develop
npm install
npm run dev

# Reproducible production build (static files in ./result/share/messier-engine)
nix build

# Serve that production build on http://localhost:8080
nix run .#serve
```

> **Tip:** Flakes copy the *whole directory* into the Nix store when it isn't a
> git repository, including `node_modules`. Run `git init && git add -A`
> first. After that, Nix only sees tracked files, which is much faster.

After changing npm dependencies, update `npmDepsHash` in `flake.nix`:

```sh
nix run nixpkgs#prefetch-npm-deps -- package-lock.json
```

## Other systems

Any machine with Node.js ≥ 18:

```sh
npm install
npm run dev        # dev server with hot reload
npm run build      # type-check + production build into dist/
npm run preview    # serve dist/
```

## Tests

The app itself only needs `npm run typecheck` / `npm run build`. `tests/` has
unit tests that need only Node, and smoke tests that exercise the real GPU:

- **`test:unit`** bundles `tests/unit/*.test.ts` with esbuild and runs them under
  Node: signals, `Time`'s fixed-step accumulator, transforms, the component
  registry, the behaviour lifecycle (order, activation, destroy during update…),
  scripts, 2D tessellation, text layout and the distance field, and the docs
  example. `node unit/run.mjs lifecycle` runs one file.

- **`test:render`** runs the engine under Node with Dawn (the `webgpu` npm
  package). It checks the math, loaders, picking, gizmo and physics logic,
  compares the type stripper's output with esbuild on a snippet corpus and on
  the repo's own sources, runs behaviour scripts (errors, hot reload), checks that
  rendering the demo scene (with 2D shapes, a HUD and stand-in glyphs, since Node
  can't rasterize fonts) produces no WebGPU validation errors, and writes
  `tests/.out/frame.png`.
- **`test:ui`** starts Vite and drives the editor in headless Chromium:
  selection, gizmo drag, undo/redo, inspector edits, the Add menu,
  duplicate/delete, Play/Stop, drill-down picking, re-parenting, 2D text
  (inspector edits, dragging and picking a HUD label), and the
  Scripts tab (creating, editing, error markers, undo, running and deleting
  scripts). It also fails on any console error.
- **`bench`** (not part of `npm test`) builds the Lanternfall example's game, plays its Benchmark scene in headless
  Chromium at 1920 × 1080 on this machine's GPU (frame rate limit and vsync off) and prints the result with a row for
  `examples/Lanternfall/BENCHMARK.md`: `npm run bench -- [folder] [--size WxH] [--json out.json]`. Add a row before
  and after renderer work that should change performance.

```sh
nix develop .#tests          # provides Chromium + the Vulkan loader for Dawn
npm install                  # app deps (needed by test:ui)
cd tests && npm install && npm test
```

The tests need a working Vulkan driver. On NixOS that means
`hardware.graphics.enable = true`.

## Project layout

```
flake.nix               Nix: dev shell, `nix run` dev server, static build, `.#serve`, `.#tests` shell
index.html              Editor shell (toolbar, panels, canvas)
src/main.ts             Entry point: creates the engine and editor, restores the autosave or builds the demo project
src/demoProject.ts      The demo project: Main, the showcase scenes, scripts, sample models, build order
src/demo.ts             Demo scene content
src/demos/              The example projects' builders, one folder each, and the demo project's games:
  arcade/               Showcase games of the demo project (Arcade, Neon Run, Topple, Starfall) and their helpers (shared.ts)
  materialLab/ twilightHeist/ aquarium/ waterworks/ outpost/ lanternfall/   The example projects (below)
docs/scripting.md       Scripting API: components, lifecycle, transform, signals, Time
src/engine/             The engine (no DOM dependencies except the canvas)
  engine.ts             Main loop: fixed steps → update → animators → lateUpdate → matrices → render → destroys; active scene
  input.ts              Keyboard, mouse, gamepad and touch state for scripts (isDown / pressed / axis / vector); the host
                        forwards events (src/inputBinding.ts) and hands it the gamepads
  gamepad.ts inputActions.ts  Gamepads in the standard layout; input actions (built-in and project.json's) and control codes
  audio.ts              Web Audio output (voices, listener, mute); the host calls audio.resume() on a gesture
  audioBus.ts           Mixer buses (volume, mute, solo, low-pass, fades) and the project's bus settings
  audioSource.ts        AudioSource component and its per-frame lifecycle; audioClip.ts: AudioClip (+ ClipRef)
  sfx.ts                Sound-effect synthesizer (SfxParams, SFX_PRESETS, renderSfx)
  sky.ts                Sky settings (color / gradient / image) of a scene; postProcessing.ts: antialiasing, bloom
  scripting.ts          Script component, ScriptAsset (compile, diagnostics, in-place hot reload)
  typescript.ts         Tokenizer + position-preserving TypeScript type stripper
  renderer.ts           WebGPU device, pipelines, the frame's passes (shadows, main HDR, TAA, bloom, tonemap, overlay), uploads
  environment.ts        The sky baked for image-based lighting (specular and irradiance cubes, BRDF table)
  shadows.ts            Shadow cascades and point/spot light shadow views
  frameGraph.ts         Frame graph: pass ordering and culling, pooled transient textures, store ops
  pipelines.ts          Mesh pipeline variants: key from pass, material, mesh and target; cache; prewarming
  culling.ts            Frustum planes and box tests; batching.ts: culled, instanced draw lists (DrawList)
  profiler.ts           Frame profiler: nested CPU sections, GPU pass times; gpuTimer.ts: timestamp queries per pass
  shaders/*.wgsl        common (frame structs, sky lookup), meshData (material, object), mesh (PBR), sky, tonemap
                        (bloom + exposure + ACES), taa (temporal resolve), bloom (prefilter, down/upsample), shadow (opaque
                        and alpha-tested), grid, overlay, mipmap, shape2d (2D + SDF text), particles and particleSim
                        (particle quads; the compute pass that spawns and moves them)
  scene.ts              GameObject (components, groups, destroy/instantiate), Scene (registry, lifecycle)
  transform.ts          Transform: hierarchy, cached local/world matrices, world-space helpers
  component.ts          Component base class; meshRenderer.ts: MeshRenderer
  skin.ts               Skins (joints, weights, inverse bind matrices), joint palettes and posed bounds, name paths
  morph.ts              Morph targets (blend shapes) and the frame's delta and weight buffers
  animation.ts          AnimationClip (keyframe channels, labels, events, sampling)
  animatedFields.ts     What channels can animate besides transforms (fields, script parameters)
  animFile.ts           .anim assets: one clip per JSON file
  animator.ts           Animator: crossfades, layers (masks, additive), state machines, blend trees
  behaviours.ts         Behaviour (lifecycle hooks) and the built-in behaviours
  signal.ts time.ts     Typed signals; Time (frame timing, fixed-step accumulator)
  tween.ts              Tweens (easings, repeats, yoyo) and timers, owned by behaviours; updateTweens()
  saveData.ts           Save data (save.get/set), stored where the host says (localStorage in browsers)
  camera.ts             Camera (the view the renderer draws from) and CameraComponent (scene cameras)
  mesh.ts material.ts light.ts primitives.ts
  physics.ts            RigidBody component, colliders, the Rapier world each scene keeps in sync
  overlay.ts            Immediate-mode helper geometry (gizmos, icons, boxes)
  shapes2d.ts           Shape2D / Image2D / Text2D components (world or screen space)
  gameUI.ts             UI widgets (Button, Toggle, Slider, ProgressBar, TextField, Dropdown, VirtualStick), Layout2D, and the
                        ui system: pointers, touches, focus, typing, popups
  sceneManager.ts       Loading scenes of the build: switching, progress, preloading, additive loads; streaming.ts: SceneStreamer
  navmesh.ts            Navmesh baking (voxels, filters, erosion, rectangles) and queries (A*, funnel, raycasts, moves)
  navigation.ts         NavMeshSurface, NavMeshAgent (steering, avoidance), NavMeshObstacle, scene.navigation
  particles.ts          ParticleSystem component: emission (rate, bursts, cycles) and updateParticles(); the GPU half is
                        particleRenderer.ts (ring buffers, the simulation pass, drawing after transparent meshes)
  draw2d.ts             2D tessellation (fill, stroke, ear clipping, glyph quads) and the draw2d immediate API
  layers2D.ts           The project's 2D layers and the 2D drawing order (layer, order, hierarchy)
  mask2d.ts             Mask2D and the clip planes over each 2D renderer (Clip2D)
  font.ts               SDF glyph atlas (rasterize, distance transform, shelf packing) and text layout
  raycast.ts            Ray/AABB/triangle/sphere tests, scene picking, world bounds
  math.ts               vec3 / quat / mat4 (column-major), color helpers
  loaders/              glTF 2.0 / GLB, OBJ + MTL, resource resolvers, model assets
  serialize.ts          Scene <-> JSON (SceneData); meshes and textures as ResourceRefs; prefab instances
  prefab.ts             Prefab files, expanding instances and diffing them against their prefab
  sceneFormat.ts        Scene/prefab format version and the migrations that upgrade older files
  project.ts            Project (scenes, scripts, assets, build settings), its packed form (builds), ProjectResources
  projectFolder.ts      The project folder format: FolderIO, .meta ids, load/write, change detection
  sceneManager.ts       sceneManager: loadScene() by name or build index, for built games and editor Play
src/player.ts           Runtime of built games: boots the project embedded in the exported page
src/editor/             Editor UI (plain DOM, no framework)
  editor.ts             Input, selection, commands, play mode, import, overlay, Scene/Scripts tabs
  project.ts            ProjectManager: folder and browser projects, scenes, saving, applying folder changes
  folderIO.ts folderSync.ts  Directory handles as FolderIO; watching a project folder for outside changes
  assets.ts             The Assets panel
  thumbnails.ts         Asset previews (offscreen renders, scaled images, waveforms, clip curves)
  resize.ts             Drag handles on panel edges (sizes kept as CSS variables on #app)
  build.ts              Build Settings dialog (the exported page is src/gamePage.ts, the .zip writer src/zip.ts)
  inputDialog.ts        ☰ → Input…: the project's input actions, bound by pressing a control or picking one
  mixerDialog.ts        ☰ → Audio Mixer…: the project's buses
  layersDialog.ts       ☰ → 2D Layers…: the project's 2D layers
  assistant/            The assistant: panel, provider clients (anthropic, openai, gemini; llm.ts), sign-in (accounts.ts),
                        the conversation loop (agent.ts), the tools on the editor's scene (editorHost.ts)
  scriptsView.ts        Scripts tab: script list, problems, usages, reference
  codeEditor.ts         Textarea-over-highlight code editor (indent, comments, error markers)
  gizmo.ts              Move/rotate/scale manipulator (picking + dragging + drawing)
  timeline.ts clipEditing.ts  Timeline panel (dope sheet, preview, record mode) and its clip edits
  onionSkin.ts          Timeline ghosts: outlines of the poses around the playhead
  hierarchy.ts inspector.ts ui.ts history.ts orbitControls.ts editor.css
public/oauth-callback.html  Where OpenRouter's sign-in returns to; it hands the code to the editor's window
public/models/          Sample assets (lantern.glb, icosahedron.obj/.mtl, material-lab.glb, tentacle.glb, blob.glb, outpost.glb, lanternfall.glb)
src/demos/materialLab/  The Material Lab example project's scenes and scripts
examples/Demo/          The demo project as a project folder, its own git repository (npm run generate:demo; ignored)
examples/MaterialLab/   The Material Lab project folder, its own git repository (npm run generate:materials; ignored)
src/demos/twilightHeist/ The Twilight Heist example project (a stealth game showing shadows and transparency)
examples/TwilightHeist/ The Twilight Heist project folder, its own git repository (npm run generate:heist; ignored)
src/demos/aquarium/     The Aquarium example project (a reef whose creatures show off the animation system)
examples/Aquarium/      The Aquarium project folder, its own git repository (npm run generate:aquarium; ignored)
src/demos/waterworks/   The Waterworks example project (a physics platformer: controller, joints, water, CCD…)
examples/Waterworks/    The Waterworks project folder, its own git repository (npm run generate:waterworks; ignored)
src/agent/              Agent tools shared by the assistant and the MCP server: tools.ts (with a ChangeSet per call, changes.ts),
                        fields.ts (what each component's set_… tool takes), describe.ts (object paths, scene descriptions), schema.ts,
                        inputTools.ts, audioTools.ts, navigationTools.ts (project input actions, mixer buses, navmesh checks)
src/cli/                The `messier` command line's engine-side logic: check, session (a project folder for agents), mcp,
                        run (headless plays), screenshot (+ png.ts), build, newProject; scripts/messier.mjs runs it
src/demos/outpost/      The Outpost example project (a first-person shooter built from an imported kit and prefabs)
examples/Outpost/       The Outpost project folder, its own git repository (npm run generate:outpost; ignored)
src/demos/lanternfall/  The Lanternfall example project (a night valley past the renderer's limits; the Phase 5 benchmark)
examples/Lanternfall/   The Lanternfall project folder, its own git repository (npm run generate:lanternfall; ignored)
CHANGELOG.md            Changes per version; npm run release -- <patch|minor|major> cuts a version
scripts/                messier.mjs (the `messier` command line), messier-types.mjs + types-plugin.mjs (messier.d.ts for project folders),
                        generate-sample-glb.mjs (regenerates lantern.glb), generate-material-glb.mjs
                        (material-lab.glb), generate-outpost-glb.mjs (outpost.glb), glb.mjs (their PNG/GLB writer), release.mjs, generate-demo-project.mjs
                        generate-material-lab.mjs and generate-twilight-heist.mjs (regenerate the examples/ folders, through
                        example-project.mjs), mangle-props.mjs (release build),
                        player-plugin.mjs (bundles src/player.ts into messier-player.js for builds)
tests/                  Unit tests and optional GPU smoke tests (separate package.json)
```
