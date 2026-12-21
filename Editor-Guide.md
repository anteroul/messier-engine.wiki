# Editor guide

The controls, panels and workflows of the Messier editor. Press `?` in the editor for the shortcut overview.

## Controls

| Input | Action |
| --- | --- |
| Left click | Select. The first click on a model selects its root; click again to drill into the part under the cursor. |
| `Ctrl`+click / `Shift`+click | Add to or remove from the selection / select a range in the hierarchy. The inspector and gizmo show the last clicked object. |
| Right click in the hierarchy | Context menu: undo/redo, create (as a child of the item under the cursor), cut/copy/paste, paste as child, duplicate, delete, visibility |
| Left drag on empty space / Alt + left drag | Orbit |
| Middle drag / Shift + left drag | Pan |
| Mouse wheel | Zoom |
| Right drag + `W` `A` `S` `D` / `Q` `E` | Fly (hold Shift to go faster) |
| `W` / `E` / `R` | Move / rotate / scale gizmo |
| `X` | Toggle snapping (0.25 units, 15°, 0.1 scale) |
| `F` (or double-click in hierarchy) | Focus selection |
| `Ctrl+Z` / `Ctrl+Shift+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+D` / `Del` | Duplicate / delete the selection (copies go right after their originals, named `Cube (1)`…) |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` / `Ctrl+Shift+V` | Cut / copy / paste objects / paste as child of the active object (while the hierarchy or viewport has focus) |
| `Ctrl+A` | Select all objects (while the hierarchy or viewport has focus) |
| `Ctrl+F` | Search the hierarchy by name (the Assets panel's search while it has focus). The hierarchy shows the matches with their parents; `Enter` selects every match, `Esc` clears the search |
| `P` | Play / stop (during Play, plain keys go to scripts; `Esc` stops) |
| `Ctrl+E` | Switch between the **Scene** and **Scripts** tabs |
| `Ctrl+I` | The assistant (**✦ AI**): sign in to an AI provider, then describe changes for it to make (see [The assistant](Assistant)) |
| `Ctrl+S` / `Ctrl+Shift+S` | Save now / save to a new project folder (in the code editor, `Ctrl+S` also compiles now) |
| `Ctrl+O` | Open a project folder |
| `Ctrl+Shift+B` | Build settings: choose the game's scenes and download it as a `.zip` |
| `Ctrl+,` | Preferences (also **☰ → Preferences…**): theme (dark, light or the system's), code font size, snap steps, viewport camera speeds, grid at start, mute, panel layout; kept in the browser, not the project |
| `Ctrl+/` / `Tab` | In the code editor: toggle comment / indent (`Shift+Tab` outdents) |
| `Ctrl+F` (Scripts tab) | Find in the open script: every match is highlighted; `Enter` / `Shift+Enter` (or `F3` / `Shift+F3`) go to the next / previous one, and the bar's **Aa**, **ab** and **.\*** buttons match case, whole words or a regular expression. `Esc` closes it, leaving the match selected |
| `Ctrl+Shift+F` | Search the code of every script (opens the Scripts tab). The matching lines replace the script list, grouped by script; click one (or press `Enter` for the first) to open its script there. `Esc` clears the search |
| `G` / `H` | Toggle grid / light and camera helpers |
| `C` | Look through the scene camera (Play turns this on) |
| `2` | Switch between the 3D view and the 2D view, where the game's UI is shown and edited |
| `F2` | Profiler overlay: frame-time graph, CPU time by phase, GPU time per render pass, renderer counters (works during Play) |
| `T` | Timeline: preview, key and record the clips of the selected object's animator (drag the ruler to scrub, keys to move them, Ctrl+wheel to zoom, Del deletes keys, Ctrl+C / Ctrl+X / Ctrl+V copy, cut and paste keys at the playhead) |
| `Esc` | Deselect |
| `?` | Shortcut overview |

- **Gizmo handles:** drag an arrow (move), ring (rotate) or cube (scale) to
  constrain to one axis. Drag the center handle to move in the screen plane,
  or to scale uniformly.
- **Inspector:** drag the colored `X`/`Y`/`Z` tags (or any number label) left
  and right to scrub a value. Hold Shift for ×10, Alt for ×0.1. Values update
  live while objects move or animate.
- **Projects and scenes:** a project is a folder, like in Godot or Unity:

  ```
  MyGame/
    project.json          name, build settings, start scene, input actions, mixer buses, quality
    scenes/Main.messier   one file per scene (JSON)
    scripts/Player.ts     one file per script
    assets/               imported models, images and sounds, and prefabs (*.prefab), in any subfolders
      models/ship.glb
      models/ship.glb.meta   the file's id, which scenes refer to
    tsconfig.json         lets VS Code check scripts against…
    .messier/messier.d.ts …the types of the 'messier' module (rewritten by the editor)
    .gitignore            leaves .messier/ out of version control
  ```

  The **☰** menu creates (**New Project…**), opens (`Ctrl+O`) and saves
  projects, renames the open scene (type in its name field and press Enter),
  adds and deletes scenes, and builds the game; the picker next to it switches
  scenes (not during Play). With nothing selected, the inspector renames the
  project and scene or deletes the scene. Switching scenes clears undo.
  - A project folder is **saved as you work**: about a second after a change,
    the scene, script and `project.json` files that changed are written. The
    ☰ menu shows the folder's name. The next visit offers to reopen it (the
    browser asks for permission again).
  - **Assets sync live.** Anything copied into `assets/`, from the file manager
    or another program, shows up in the **Assets** panel (under the viewport; its **▤ Assets** tab shows and hides it)
    within a second, loaded and ready to drag into the viewport (models and
    sounds), onto an object (images become its texture) or onto the sky.
    Changing a file reloads it everywhere it's used. Every asset gets a `.meta`
    file with its id; move or rename a file together with its `.meta` and
    scenes keep finding it (renaming in the Assets panel moves both).
  - **Scripts are files too.** Edit `scripts/*.ts` in VS Code and the editor
    picks up the change and hot-reloads it, even during Play. Every project
    folder the editor writes gets `.messier/messier.d.ts` (the types of the
    `'messier'` module scripts import from) and a `tsconfig.json` using it, so
    VS Code type-checks and autocompletes scripts. The types are updated when
    the project opens in another version; an existing `tsconfig.json` is left
    alone. The editor also adds a `.gitignore` (unless there is one) that keeps
    `.messier/` out of git: the editor writes it again, so a fresh clone gets
    its types the first time it's opened.
  - **Export** (☰ → **Export to Folder…** or **Export as .zip**) writes a copy
    of the project, script types included, without moving the editor to it.
  - Folders need the File System Access API: Chrome or Edge. The first visit
    (and any other browser) works on a project **kept in the browser**
    (IndexedDB, saved about a second after a change); **Save** (`Ctrl+S`) puts
    it into a folder, or in other browsers downloads the same folder as a
    `.zip` (also **☰ → Download as .zip**). **Open Project…** reads a project
    folder there too, keeping changes in the browser.
  - Single-file `.messier` projects from before version 0.4 still open (drop
    one on the viewport or import it); save to turn one into a folder. A scene
    file (`.messier`) dropped on the editor joins the project as a scene.
  - Saving during Play stops Play first, so the files have the edit-time scene.
  - Scene and prefab files carry a format version. Files from older versions
    open and are saved again in the current format; a file from a newer version
    is refused rather than misread.
  - Meshes are saved by reference (primitive parameters, or which asset they
    came from), never as vertex data. Meshes created by scripts at runtime
    can't be saved; Save tells you which objects lost theirs.
- **Prefabs:** drag an object from the hierarchy onto the **Assets** panel (or
  right-click it → **Create Prefab**) to save it with its children as
  `assets/<Name>.prefab`; the object becomes an *instance* of it. Drag the
  prefab into the viewport or the hierarchy, or double-click it, to add more.
  Instances are tinted in the hierarchy. A scene saves an instance as a link
  plus what it changes (edited fields, removed and added objects), so editing the
  prefab reaches every instance except where an instance overrides it. The
  inspector's *Prefab* section counts an instance's changes and has **Apply**
  (write them into the prefab; every instance in the scene updates), **Revert**
  (drop them) and **Unpack** (make plain objects). A prefab can contain
  instances of other prefabs, and a prefab made from an instance is a *variant*
  of that prefab. Prefab files are JSON: edited outside the editor, their
  instances update within a second. Scripts add instances with
  `this.scene.instantiate('Name')`.
- **Building a game:** the toolbar's **Build** button (also **☰ → Build…**, `Ctrl+Shift+B`) opens the build
  settings. Tick the scenes to include and drag them (or use ▲/▼) into order:
  the first one starts the game, and the numbers are the build indices that
  `sceneManager.loadScene()` takes. **Build** downloads `<title>.zip` with one
  `index.html`: the engine runtime, the scripts (compiled when the page loads)
  and the scenes and imported models they use, all inline. Open it in a
  WebGPU browser or upload it to any static host (itch.io, GitHub Pages…). The
  game plays through each scene's camera, full window, with the keyboard, mouse, gamepads and touch
  going to scripts. Script errors go to the browser console. *Physics* is *When used* by default: a game whose
  scenes, prefabs and scripts don't use physics is built without the physics engine, about 4.4 MB smaller (the hint
  says which it will be); *Always* includes it anyway, for a script that makes physics objects in a way the check
  can't see. **Compress textures** turns the project's PNG and JPEG textures, those inside `.glb` models included, into
  KTX2 in the game: four times less GPU memory, each encoded for its use (base colors small; emissive, normal and other
  data maps sharper, data kept linear; the sky sharper). UI images stay as they are, and an image's or model's
  **Compress in builds** (right-click it in the Assets panel) opts it out. *When smaller* only keeps what makes the game
  smaller: an image whose KTX2 would be bigger stays as it is, and if all the savings together don't repay the KTX2
  transcoder the game would carry (about 1.1 MB), nothing is compressed (the status says so). *Always* keeps every
  texture compressed, for the GPU memory, whatever the download. It makes builds slower. *Assets: Separate files*
  keeps the large assets (models, images, sounds, terrain) as files beside the page in the zip, each loaded when the
  first scene that needs it loads: a faster start on a web host such as itch.io, but the game must then be served over
  HTTP (opened from the disk, it says so). The project inside the page is compressed either way. **Quality** is the
  tier the game starts at: *Auto* (the default) starts at medium on phones and tablets, low without a graphics card and
  high otherwise, then steps down after slow frames and back up after a stretch at full speed; *High*, *Medium* or *Low*
  stay put. Lower tiers render fewer pixels, with smaller shadow maps, fewer lights, coarser levels of detail sooner,
  fewer particles and (low) no bloom; scripts can change it with `quality.set()`. In Play, the quality menu at the
  bottom right of the viewport previews another tier (the stats line shows the one in use); the editor's own view is
  always high. The settings and the game title are saved with the project.
- **Input actions:** **☰ → Input…** lists the actions scripts read by name (`input.pressed('jump')`,
  `input.vector('move')`): the built-in `horizontal`, `vertical` and `move`, which you can rebind, and your own
  buttons, axes and vectors. Add a control with ＋: *Press a key or button…* takes the next key, mouse button or
  gamepad control you press, or pick one from the list. They're saved in `project.json`.
- **Navigation:** **＋ Add → Navigation** adds a NavMesh Surface (its navmesh shows in the viewport while it's
  selected, baked again as the scene changes) and an agent; **+ Add…** on an object adds an agent or an obstacle.
- **Save data:** what a game saves (`save.set()`) while you play it in the editor stays in this browser, per project;
  **☰ → Clear Save Data** forgets it, to try the game as a first-time player.
- **Audio mixer:** **☰ → Audio Mixer…** sets up the project's buses: volume, mute, solo (while you listen) and a
  low-pass filter, heard at once in Play. An Audio Source picks its bus in the inspector.
- **2D layers:** **☰ → 2D Layers…** lists the project's 2D layers, bottom to top (`Background`, `Default`,
  `Foreground` and `UI` to start): add, rename, delete or reorder them with ▲/▼. A 2D shape, image, text or widget
  picks its **Layer** in the inspector and draws over every lower layer, then by **Order**, then children over their
  parents. They're saved in `project.json`. Renaming a layer renames it in the objects of every scene too (prefab
  assets keep the old name).
- **2D view:** screen-space UI (HUD text, buttons, sliders, sticks…) is drawn only in the 2D view (the **2D** button
  or `2`), so it doesn't cover the world in the 3D view. The 2D view shows the game's screen through its camera with
  the UI on top: click an element to select it, drag it to move it. The size menu next to the Assets and Timeline
  tabs previews another screen shape (16:9, 4:3, phones in portrait), in the 2D view and in Play. Looking through
  the camera (`C`) and Play show the UI too.
- **UI:** **＋ Add → UI** adds a Button, Toggle, Slider, Progress Bar, Text Field, Dropdown, a Menu (buttons in a
  column under a Layout2D), a Scroll Area or a Virtual Stick, in screen space, and switches to the 2D view. Drag them
  there (a menu by any of its buttons); with nothing selected, *UI height* sets the view height the UI is laid out for,
  and *UI width* its width (the UI then shrinks to fit narrower screens, such as a phone in portrait, instead of
  running off the sides).
  In Play they take clicks, taps and the keyboard or gamepad focus; a clicked Text Field takes typing (Esc lets go of
  it, a second Esc stops Play), and an open Dropdown's list draws over everything. A widget's *Image* rows (▾ picks
  one of the project's images, **Load…** imports one) draw it with images instead of its shapes, nine-sliced by
  *Image border*; picking its first image turns its color white so the image shows as it is.
- **Masks and scroll areas:** a *Mask 2D* cuts the 2D of its object and everything under it to its width and height.
  *Scroll Area* is a panel with a mask and a *Content* object of lines under it: move *Content* (drag a line in the 2D
  view, or from a script) to scroll. Clicks in Play skip what a mask hides.
- **Particles:** **＋ Add → Particle System** (or **+ Add… → Particle System** on an object) makes an emitter that
  previews in the viewport while you tune it; ↻ in its inspector section starts it over. Its shape is drawn when it's
  selected, and its icon picks it. In Play it starts by itself (*Play on start*) or from a script.
- **Terrain:** **＋ Add → Terrain** makes a flat terrain 64 m across, its heights a new `.terrain` asset in the Assets
  panel. Its *Terrain* section sets its *Size* and *Texture scale* (meters per repeat of the material's textures); the
  object's *Material* section colors it. It comes with a static *Rigid Body* of the *terrain* shape, so things stand on
  it; navmesh bakes walk it, and Foliage on it grows over it. Far away it's drawn with fewer triangles.
  Its *Sculpt* buttons shape it: pick **Raise**, **Lower**, **Smooth** or **Flatten** (to the height where a stroke
  starts) and drag over the terrain in the viewport; *Brush size* and *Strength* set the brush (the circle shows it).
  Each stroke is one undo step and is saved into the `.terrain` asset; click the active tool again or press Esc to
  stop. Alt still orbits and Shift pans.
  **＋ Layer** adds splat layers (up to four): ground materials that blend where you paint them. The first starts as the
  object's material (which colors the whole terrain until there are layers). Each has a color, a *Texture* (**Load…**),
  a *Tile* (meters per repeat) and a *Roughness*; 🖌 paints it over the terrain with the brush (*Brush size*,
  *Strength*), each stroke one undo step, saved into the `.terrain` asset.
- **Foliage:** **+ Add… → Foliage** on an object (the ground, say) scatters copies of a *Source* object's mesh and
  material over the meshes of that object and everything under it. Make the source a child, hide it (*Visible* off),
  and pick it in *Source*; the mesh's origin sits on the surface. *Density* is copies per square meter; *Max slope °*
  and *Min*/*Max height* keep them off steep or wrong ground, *Lean* tilts them with the surface, and past *Fade start*
  they thin out until none are left at *Fade end*. The same settings always scatter the same copies (change *Seed* for
  others). They're drawn and culled on the GPU, so tens of thousands are cheap, but they aren't objects: they can't be
  selected or moved one by one.
  **🖌 Paint** in its section paints where they grow: drag over the surface in the viewport (the circle is the brush;
  *Brush size*, *Strength*, *Erase* to paint them out). Each stroke is one undo step, **Clear** grows them everywhere
  again, Esc stops painting. *Wind* sways them (meters at 1 m above the mesh's origin; *Wind speed*, *Wind toward °*),
  *LOD source* names a simpler object drawn instead past *LOD distance*, and *Cast shadows* includes point and spot
  lights. The profiler panel (`F2`) shows how many copies were drawn.
- **Environment:** with nothing selected, the inspector edits the sky,
  exposure, how far the sun's shadows reach (*Shadows to*) and in how many
  *Cascades*, and the grid.
- **Post processing:** the scene's *Post processing* section picks the
  *Antialiasing* (*msaa*: sharp geometry edges; *taa*: also smooths shimmering
  highlights and fine textures, slightly softer) and sets *Bloom* (0 is off), its
  *Threshold* (how bright light must be to glow) and *Scatter* (how far it spreads).
  The demo's glowing orb uses bloom.
- **Levels of detail:** an object with a mesh has a *Level of detail* checkbox: on, the mesh is drawn as simplified
  copies (up to three, each about half the triangles) as it gets small on screen, and its shadow one level coarser.
  The copies are made automatically the first time and aren't saved; the hint lists their triangle counts. Hard-edged
  meshes like cubes, very small meshes, and skinned or morphing ones get none.
- **LOD Group:** for hand-made levels, **+ Add… → LOD Group** on the object whose children are the levels, the most
  detailed first. Each level has the smallest screen size it's drawn down to (about the share of half the screen's
  height the group covers); **＋ Level** / **− Level** change how many children count, children past them are always
  drawn, and *Cull below last* draws nothing once the group is smaller than the last level. The section shows which
  level is drawn now. glTF models with `MSFT_lod` import as an LOD group.
- **Fog:** the scene's *Fog* section fades surfaces into its *Color* with distance. *Density* is how thick it is
  (0 turns it off; about 0.002 for haze over a valley, 0.02 for thick fog), *Start* how far from the camera it begins,
  *Height falloff* how fast it thins above *Height* (0: the same everywhere; around 0.01 to 0.05 keeps it lying in
  low ground), and *Sky* how much of it covers a gradient or image sky. Meshes, terrain, foliage, particles and the
  sky all fade by their own distance. A flat *color* background isn't fogged, so give it the fog's color or use a
  gradient sky. Lanternfall's valley has night mist.
- **Sky:** the *Sky* section picks a flat *color* (with the ambient light
  color), a *gradient* (top, horizon and ground colors and a sun that sits
  opposite the shadow-casting directional light), or an *image*: an
  equirectangular (2:1) panorama. Load one with **Load…** or drop a `.png`,
  `.jpg`, `.webp` or `.hdr` on its own onto the viewport. A `.hdr` (Radiance) panorama keeps its full brightness, so
  a sun or moon in it glows and lights the scene as bright as it is. Gradient and image skies light
  the scene too; *Sky light ×* sets how strongly. Topple uses a gradient sky; Lanternfall's night is an `.hdr`.
- **Importing:** click **Import** or drop files onto the viewport. For
  multi-file assets, select or drop the `.gltf`/`.obj` *together with* its
  `.bin`, `.mtl` and texture files. Very large or very small models are rescaled
  to about 3 m and placed on the ground. Sound files (`.wav`, `.mp3`, `.ogg`,
  `.flac`, `.m4a`) become an object with an *Audio Source* playing them; for long
  music, turn on **Stream** in the sound's right-click menu in the Assets panel
  (saved in its `.meta`), so it isn't decoded whole into memory. A model
  with animations gets an *Animator* on its root that plays its first clip in
  Play mode; pick another *Clip* or change *Speed* and *Loop* there. *Root motion*
  makes a walk cycle move the object instead of its root bone (*Root bone*
  picks which one). A mesh with morph targets gets a *Morph Targets* section
  with a slider per target.
- **Timeline:** the **◷ Timeline** tab at the viewport's bottom right (or **◷** in the toolbar, or `T`) shows and hides the dope sheet for the selected object's
  animator (or its nearest ancestor's). **＋ Clip** makes a new `.anim` clip
  (and the animator, if there's none). Drag the ruler to scrub: the viewport
  shows the pose without running the scene, and saving keeps the objects as
  they were. With **● Rec** on, moving or editing anything under the animator
  keys it at the playhead (a first key also gets one at frame 0 with the old
  value). Double-click a property's row to key it, drag keys to move them,
  right-click for interpolation, and right-click the ruler to add labels and
  events (an event no script handles is marked red). The inspector marks the
  fields the animator's clips animate (red while recording). A model's clips are
  read-only until **Make editable** copies one into an `.anim`. `Ctrl+C` /
  `Ctrl+X` copy or cut the selected keys and `Ctrl+V` pastes them at the
  playhead, in the same clip or another. **◐ Onion** outlines the poses a few
  frames before (red) and after (blue) the playhead: 2D shapes and text, mesh
  boxes and skeleton bones. An
  image dropped without a model becomes the sky. Images and sounds are saved in
  the project like models, and so are textures loaded into a material.
- **Play mode:** behaviours (Rotator, Bobber, Orbiter, LightPulse, ColorCycle)
  and physics only run while playing. When you press Stop, every transform,
  light color/intensity, camera setting and rigid body velocity goes back to
  its value from before Play.
- **Cameras:** add one with **＋ Add → Camera**, then click **Align to view**
  in the inspector to give it the editor's current view. Cameras look along
  their local −Z axis. The visible camera with the highest *Priority* is the
  active one (ties go to the camera higher in the hierarchy). Play renders
  through it and hides the grid, helpers and gizmos. Press **🎥 Camera** to
  switch back to the editor camera during Play, or press `C` to look through
  the camera while editing. While you look through a scene camera, the
  viewport doesn't orbit or select. Stop restores camera settings that
  scripts changed.
- **2D shapes, images and text:** **＋ Add → 2D** creates a rectangle, ellipse,
  polygon, image or text standing in front of the view, a *Screen Image (HUD)*
  in the middle of the screen, or a *Screen Text (HUD)* label in the viewport's
  top-left corner. An image's **Load…** imports a PNG, JPEG, WebP or KTX2 as a project
  asset (▾ picks one already in the project); *Keep aspect* fits it in the width and height without stretching it,
  *Region* shows part of it (a sprite sheet frame), *Border* nine-slices it (corners in image pixels keep their size
  while the edges and middle stretch, for frames and panels; *Border scale* sizes them in world space), *Flip X* / *Flip
  Y* mirror it and *Fill* shows part of it from a side, for bars. In world space, sizes are meters and
  the shape faces the object's +Z. In screen space, the position is in pixels
  from the chosen *Anchor* (+Y up) and the editor shows a pixel outline instead
  of the gizmo: in the 2D view, click a HUD element to select it, then drag it to move it.
  Colors are display colors (like CSS), not affected by lighting. Higher
  *Order* draws on top. The Gem Rush score at the top of the screen is a
  `Text2D` that its `ScoreHud` script rewrites.
- **Sound:** **＋ Add → Audio Source** creates an object with an *Audio
  Source*, or pick **Audio Source** in an object's **+ Add…** menu. Its *Clip*
  is an imported sound or a synthesized effect (**Vary** makes a random
  variation, **▶** previews it). Sources play in Play mode: *Play on start*
  starts one with the scene, scripts call `play()` or `playOneShot()`.
  *Spatial* sources are heard from their object, at full volume up to *Min
  distance* and silent beyond *Max distance*. The toolbar's 🔊 mutes the editor.
  Browsers only allow sound after you've clicked or typed on the page.
- **Physics:** select an object and click **Add** in the inspector's *Rigid
  Body* section. The collider is fitted to the mesh (spheres get a sphere
  collider, flat meshes like planes become static slabs) and drawn in green.
  *Collider* switches the shape: a *capsule* (radius and height along Y), the
  mesh's *convex* hull, or its exact triangles (*mesh*, for static and
  kinematic level geometry; moving bodies get the hull). *Trigger* makes it
  report what passes through instead of pushing it, and *Layer* / *Collides
  with* choose what it meets. Add a *Joint* from the inspector's **+ Add…**
  menu: it connects the body to another object's (*Connected to*, a path) or
  to the world, and the selected object's anchor and axis are drawn in orange.
  A *Character Controller* (also from **+ Add…**) is for players and NPCs:
  scripts move it with `move()` instead of it being simulated. A *Water
  Volume* makes a box of water that dynamic bodies float in, and *Continuous
  (CCD)* keeps small, fast bodies from passing through thin walls.
  - **Dynamic** bodies fall and collide.
  - **Static** bodies never move.
  - **Kinematic** bodies follow their transform, for example when driven by a
    behaviour, and push dynamic bodies out of the way.
  
  Moving a dynamic body with the gizmo during Play teleports it and restarts
  it from rest. Gravity and solver iterations are in the scene settings.
  In the demo, press Play to drop the ball onto the crate stack.
- **Scripts:** the tabs at the top switch between the scene editor and the
  script editor. To start a script, pick **＋ New script…** in an object's
  *Behaviours* menu (or **＋ New** in the Scripts tab, then attach it from the
  menu). See [Behaviour scripts](Scripting-Basics) below.

Objects are also reachable from the browser console as `engine` and `editor`,
for example `engine.scene.findByName('Sun').light.intensity = 5`.
