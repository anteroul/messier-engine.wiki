# Messier Engine

**A browser-based 3D game engine on WebGPU, written in TypeScript, with a real-time scene editor built in.**
Make a scene, script it in TypeScript, press Play, and ship the game as a single `index.html` that runs anywhere
WebGPU does.

![The Messier editor](https://raw.githubusercontent.com/anteroul/messier-engine/main/docs/screenshot.png)

Current version: **0.13** · [Changelog](https://github.com/anteroul/messier-engine/blob/main/CHANGELOG.md) ·
[Roadmap](https://github.com/anteroul/messier-engine/blob/main/docs/ROADMAP.md) ·
[Releases](https://github.com/anteroul/messier-engine/releases)

---

## Start here

| I want to… | Go to |
| --- | --- |
| Run the editor | [Getting started](#getting-started) below |
| Learn the editor's controls, projects, prefabs and builds | [Editor guide](Editor-Guide) |
| Let an AI model edit my scene | [The assistant](Assistant) |
| Write gameplay scripts | [Scripting basics](Scripting-Basics), then the [Scripting API](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md) |
| Work from a terminal, CI or a coding agent | [The command line and the MCP server](Command-Line-and-MCP) |
| Use the engine from my own code | [Using the engine in code](Engine-in-Code) |
| Know what files and features are supported | [Formats and limitations](Formats-and-Limitations) |
| Build from source or run the tests | [Development](Development) |
| See what's planned | [Roadmap](https://github.com/anteroul/messier-engine/blob/main/docs/ROADMAP.md) |
| Contribute to the engine | [CONTRIBUTING.md](https://github.com/anteroul/messier-engine/blob/main/CONTRIBUTING.md), then [AGENTS.md](https://github.com/anteroul/messier-engine/blob/main/AGENTS.md): architecture, invariants and workflows |

## Getting started

Download the editor from the [latest release](https://github.com/anteroul/messier-engine/releases/latest) and serve
the unzipped folder from any static web server, or run it from source:

```sh
git clone https://github.com/anteroul/messier-engine.git
cd messier-engine
npm install
npm run dev        # then open http://localhost:5173
```

On NixOS, `nix run` does the same with Node.js 22 from the flake. [Development](Development) has the details.

The first visit opens the **demo project**. Press **Play** (`P`) to run it and `Esc` to stop.

### Browser support

WebGPU needs a secure context (`localhost` counts as one).

| Browser | Notes |
| --- | --- |
| Chrome / Edge 113+ | Works out of the box on Windows, macOS and ChromeOS. |
| Chromium on Linux | Enable `chrome://flags/#enable-unsafe-webgpu`, or start it with `--enable-unsafe-webgpu --enable-features=Vulkan`. |
| Firefox 141+ | Enabled on Windows. On Linux/macOS set `dom.webgpu.enabled` in `about:config`. |
| Safari 26+ | Supported. |

Project folders that save as you work need the File System Access API (Chrome or Edge). Other browsers keep the
project in the browser and save it as a `.zip`.

## What's in the box

**Rendering**
- Forward PBR (metallic-roughness GGX) with the full glTF texture set, HDR, ACES tone mapping and bloom
- 4× MSAA or temporal antialiasing (TAA)
- Thousands of dynamic lights in view (clustered forward lighting: each pixel pays only for the lights that reach it); cascaded sun shadows plus point and spot light shadows
- Gradient or panorama skies that light the scene through prefiltered image-based lighting
- Alpha-blended and additive transparency, sorted back to front
- 2D shapes and SDF text, in the world or as a screen-space HUD
- Frustum culling, automatic instancing and a frame graph; a built-in GPU and CPU profiler (`F2`)

**Animation**
- Skinned glTF meshes and morph targets, deformed on the GPU
- `Animator` with crossfades, masked and additive layers, state machines, 1D blend trees and root motion
- A **Timeline** panel to key, record and preview `.anim` clips, with labels and events that call scripts

**Physics** (on [Rapier](https://rapier.rs))
- Dynamic, static and kinematic rigid bodies; box, sphere, capsule, convex hull and triangle mesh colliders
- Triggers, collision layers and collision events for scripts
- Joints (fixed, hinge, ball, slider, spring) with limits and motors
- A character controller, ray casts, CCD and water volumes

**Audio**
- Imported sound files (streamed for long music) or a built-in sound effect synthesizer, in 2D or positioned in 3D
- A mixer with named buses: volume, mute, solo, low-pass filter and fades

**Game systems**
- Input actions over the keyboard, mouse, gamepads and multi-touch, rebindable per project
- GPU particle systems, previewed live in the editor
- Foliage: tens of thousands of grass tufts or stones scattered over the ground, culled and drawn on the GPU
- Terrain: a heightfield ground drawn in chunks that get coarser with distance, with a collider, ray casts and navmesh support
- Game UI: buttons, toggles, sliders and on-screen joysticks with mouse, touch, keyboard and gamepad focus
- Navigation: baked navmeshes, pathfinding, steering agents and obstacles
- Tweens, timers and save data for scripts
- Asynchronous scene loading, preloading and streaming of big levels

**Workflow**
- Hierarchy, inspector, gizmos with snapping, undo/redo and a Play mode that restores the scene when you stop
- TypeScript behaviour scripts that compile as you type and hot-reload into a running scene; VS Code type-checks them
- Projects are plain folders (scenes, scripts, assets) that sync live with changes made outside the editor
- Prefabs with nested instances, variants and per-instance overrides
- glTF 2.0 and OBJ import by drag and drop
- **Build** downloads the game as a `.zip` holding one self-contained `index.html`, ready for itch.io or GitHub Pages

**Tools for AI and automation**
- An in-editor assistant (Claude, OpenAI, Gemini, OpenRouter or a local model) whose changes are undo steps
- A `messier` command line: check, run headlessly, screenshot and build projects
- An MCP server for coding agents such as Claude Code, which works live in an open editor

## A first script

```ts
import { Script, input } from 'messier';

/** Spins the object; hold Shift to spin faster. */
export default class Spinner extends Script {
  speed = 90; // degrees per second; public number fields show up in the inspector
  private angle = 0; // private fields stay hidden

  update(dt: number): void {
    const boost = input.isDown('ShiftLeft', 'ShiftRight') ? 3 : 1;
    this.angle += this.speed * boost * dt;
    this.transform.setEulerDeg(0, this.angle, 0);
  }
}
```

Attach it from an object's *Behaviours* menu (**＋ New script…**), then press Play. The
[Scripting API](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md) covers the lifecycle,
components, physics, 2D, sound, animation, scene switching and more.

## Example projects

Each example is a complete project you can open in the editor (☰ → **Open Project…**) and lives in
its own repository: clone it and open the folder.

| Project | Shows |
| --- | --- |
| **[Demo (Messier Arcade)](https://github.com/anteroul/messier-arcade)** | The project the editor opens first: a lit scene with sample models, plus a playable Arcade of small games (Gem Rush, Neon Run, Topple, Starfall) |
| **[Material Lab](https://github.com/anteroul/MaterialLab)** | Every PBR material map side by side |
| **[Twilight Heist](https://github.com/anteroul/TwilightHeist)** | A stealth game built on shadows and blended materials: stay out of the lamps' light |
| **[Aquarium](https://github.com/anteroul/Aquarium)** | A reef whose creatures show skinning, morph targets, layers, state machines and clip events |
| **[Waterworks](https://github.com/anteroul/Waterworks)** | A physics platformer where each obstacle is a physics feature: triggers, joints, layers, water and CCD |
| **[Outpost](https://github.com/anteroul/Outpost)** | A first-person shooter built from an imported model kit and prefabs |
| **[Lanternfall](https://github.com/anteroul/Lanternfall)** | A night valley with hundreds of lit lanterns, built past the renderer's limits on purpose, and the benchmark that measures them (a greybox for now) |
| **[Redline Rivals](https://github.com/anteroul/RedlineRivals)** | A street racing career game: arcade car handling, AI rivals, an autoshop with upgrades and tuning, game UI and a streamed soundtrack |

## Project status

Messier is under active development and still at 0.x, so saved files and the scripting API can change between minor
versions; the editor upgrades older scene files when it opens them. Foundations, render quality, animation, physics
and game systems (input, particles, game UI, audio mixing, scene streaming, navigation) are done; scale (clustered
lighting, LOD, terrain) is next. See
the [Roadmap](https://github.com/anteroul/messier-engine/blob/main/docs/ROADMAP.md) for the full plan.

## Help and feedback

- Found a bug or have an idea? [Open an issue](https://github.com/anteroul/messier-engine/issues).
- Press `?` in the editor for the shortcut overview.

## License

Messier Engine is licensed under [PolyForm Shield 1.0.0](https://github.com/anteroul/messier-engine/blob/main/LICENSE)
with the additional permissions in
[LICENSE-EXCEPTIONS.md](https://github.com/anteroul/messier-engine/blob/main/LICENSE-EXCEPTIONS.md). In short: you may
make games with Messier and give them away or sell them under any terms, without license notices in the game, and
your scenes, scripts, assets and builds are yours. Building a competing engine or game-making tool is not covered.
Built games include Rapier's Apache 2.0 license.