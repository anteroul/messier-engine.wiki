# The command line and the MCP server

`messier` works on a project folder without the editor, for CI, for scripts and for coding agents. It runs from the engine
repository (`messier-engine`): `node scripts/messier.mjs <command>` (or `npm run messier -- <command>`); `folder` defaults to the current
directory.

| Command | What it does |
| --- | --- |
| `new <folder> [--name N] [--template starter\|empty]` | Creates a project: a `Main` scene (camera, sun, ground and a cube; or just a camera and a sun), the script types for code editors, and an `AGENTS.md` for coding agents |
| `check [folder] [--json] [--no-typecheck]` | Opens the project without changing it and reports what's wrong (below) |
| `info [folder] [--json]` | Scenes (which starts, which are in the build), scripts and their status, assets, the build title |
| `run [folder] [--scene S] [--seconds N \| --frames N] [--input steps.json] [--watch path]… [--seed N] [--save data.json] [--json]` | Plays a scene headlessly and reports script errors, console output, where objects ended up and the save data |
| `screenshot [folder] [--scene S] [--out shot.png] [--width W --height H] [--seconds N] [--input steps.json]` | Renders a scene through its camera into a PNG, after playing it for `--seconds` |
| `build [folder] [--out Game.zip\|game.html] [--physics always] [--compress-textures\|--compress-textures-always]` | Builds the game as **Build** does: one `index.html` with the runtime and the build scenes, zipped, or the bare page. Games that use no physics are built without it (4.4 MB smaller) unless `--physics always`; `--split` keeps large assets as files beside the page, loaded per scene (serve over HTTP); `--compress-textures` turns PNG and JPEG textures into KTX2 when that makes the game smaller, `--compress-textures-always` whatever the download |
| `tool [folder] <name> ['{json}']`, `tool --list` | Runs one of the MCP server's tools, e.g. `messier tool . set_transform '{"object": "Cube", "position": [0, 2, 0]}'` |
| `mcp [folder]` | The MCP server for coding agents (below) |

Exit codes: 0 when all is well, 1 when problems were found (a failed check, a script that threw during `run`, a tool
error), 2 for bad usage or a folder that isn't a project.

**`check`** opens a project folder the way the editor does, without changing it, and reports what's wrong: files and
assets that don't load, scripts that don't compile or type-check, scenes that load with warnings (a missing script or
prefab, say), build settings that point at missing scenes, input actions bound to controls that don't exist and NavMesh
Agents with no NavMesh Surface of their type to walk on. Images
and sounds are checked for being there, not decoded.

```sh
npm run messier -- check examples/Outpost          # one problem per line: file:line:col severity: message
npm run messier -- check path/to/project --json    # the same report as JSON
npm run messier -- check . --no-typecheck          # skip type-checking (compile errors are still reported)
```

**`run`** plays a scene through the same phases as the editor's Play (fixed steps and physics, update, tweens and
timers, animators, late update), without rendering. `Math.random` is seeded (`--seed`, default 1), so a run with the
same input plays the same way. Scripts can load other scenes of the build, and read the project's input actions. Save
data starts empty, or as the JSON object `--save` names (`{ "best": 1200 }`), and the report shows what it holds at the
end. `--input` is a JSON list of
steps, by frame or time, that press and release keys and buttons (`KeyboardEvent.code` names, `MouseLeft`,
`MouseRight`…, and gamepad controls such as `GamepadSouth`, pressed on a stand-in gamepad), move the mouse, push the
gamepad's sticks (`[x, y]`, y up) and triggers, and touch the screen. Pointer and touch positions are CSS pixels in a
1280 × 720 view, where screen-space UI takes the clicks and taps that land on its widgets:

```json
[
  { "time": 0, "down": ["KeyD"] },
  { "time": 1.5, "up": ["KeyD"], "down": ["Space"] },
  { "frame": 91, "up": ["Space"], "mouse": { "dx": 40, "dy": 0 } },
  { "time": 2, "sticks": { "left": [0, 1] }, "triggers": { "right": 1 }, "down": ["GamepadSouth"] },
  { "time": 3, "touches": [{ "id": 1, "x": 100, "y": 200, "phase": "start" }] },
  { "time": 3.1, "touches": [{ "id": 1, "phase": "end" }] }
]
```

**`screenshot`** renders with the engine's renderer on WebGPU for Node (Dawn), so it needs a GPU and the `webgpu`
package: `npm install webgpu`, or the one in `tests/` after `cd tests && npm install`. On NixOS, run it inside
`nix develop .#tests`, which provides the Vulkan loader. Node can't decode images, so textures other than PNGs show
plain white, and 2D text isn't drawn.

## MCP server for coding agents

`messier mcp <folder>` serves a project over the [Model Context Protocol](https://modelcontextprotocol.io) (JSON-RPC on
stdin and stdout), so agents such as Claude Code or Cursor read and edit scenes through validated tools instead of
editing scene JSON by hand. For Claude Code:

```sh
claude mcp add messier -- node /path/to/messier-engine/scripts/messier.mjs mcp /path/to/MyGame
```

Other clients take the same command in their configuration (`"command": "node"`, `"args": ["…/scripts/messier.mjs",
"mcp", "/path/to/MyGame"]`). The tools:

- **Look:** `get_project`, `get_scene` (settings and objects, by path like `Player/Body` or id like `#12`),
  `get_objects` (every component's fields), `find_objects`, `list_assets`, `read_script`, `get_input_actions`,
  `get_audio_buses`, `get_2d_layers`, `get_quality`, `check_project`, `bake_nav_mesh` (what's walkable), `find_path` (where an agent would walk).
- **Change:** `create_object`, `place_asset` (models, prefabs, sounds), `duplicate_objects`, `delete_objects`,
  `update_object` (rename, show/hide, shadows, levels of detail, reparent), `set_transform`, `set_mesh`, a `set_…` tool per component (material,
  light, camera, rigid body, joint, character controller, water volume, LOD group, foliage, terrain, particle system, 2D shape, 2D image, 2D text, button,
  toggle, slider, progress bar, text field, dropdown, virtual stick, layout 2D, mask 2D, scene streamer, audio source, animator, NavMesh surface, agent and obstacle),
  `remove_component`, `add_behaviour` / `update_behaviour` / `remove_behaviour`, `set_scene_settings` (sky, ambient,
  post-processing, fog, gravity), `write_script` / `delete_script`, `create_scene`, `set_input_action` /
  `remove_input_action` (the project's input actions), `set_audio_bus` / `remove_audio_bus` (its mixer), `set_2d_layers` (its 2D layers), `set_quality` (the quality level its game starts at).
- **Animate:** `create_animation_clip` (a new `.anim` clip, optionally on an object's animator, or an editable copy of a
  model's clip), `set_animation_keys` / `remove_animation_keys` (keys of any property the Timeline animates: rotations in
  Euler degrees; linear, step or cubic with tangents), `set_animation_clip` (labels, events, frame rate),
  `add_animator_clip` / `remove_animator_clip`, and `get_animation_clip` (reads any clip, a model's too).
- **Try:** `run_scene` (as `messier run`), `screenshot` (the image itself, when a GPU is available; `pose` shows an
  animator at a time of one of its clips), `build_game`.

Scene tools take a `scene` (its name; default the start scene) and save the scene file after each change, which an
editor with the folder open picks up. A value of the wrong type or a field that doesn't exist is refused with what was
wrong, and a call that fails changes nothing; a script that doesn't compile is not written. A scene that loaded
without some of its references (a deleted script, a missing model) isn't saved over unless the tool gets `force: true`,
since saving would drop them. Files changed outside the server are read again before the next call.

**With the editor open.** While `messier mcp` runs, an editor that has the same project folder open connects to it on
its own: the server writes its port and a random token to `.messier/bridge.json` (left out of git with the rest of
`.messier/`), and the editor reads it from the folder. Scene tools on the scene the editor shows then run in the editor:
the change shows at once and is a step in the editor's undo history, named after the agent ("Claude Code: set transform
Cube"). Everything else (other scenes, `run_scene`, `check_project`, builds) runs on the files, after the editor wrote
what it had. A **● MCP** chip in the toolbar shows the connection and the last changes, and its menu disconnects.
Changes are refused during Play, as the assistant's are. The server only listens on `127.0.0.1`; to reach an editor on
another machine, tunnel the port (`ssh -L`). `messier mcp --no-bridge` works on the files only.
