# Messier Engine

**A browser-based 3D game engine on WebGPU, written in TypeScript, with a real-time scene editor built in.**
Make a scene, script it in TypeScript, press Play, and ship the game as a single `index.html` that runs anywhere
WebGPU does.

![The Messier editor](https://raw.githubusercontent.com/anteroul/messier-engine/main/docs/screenshot.png)

Current version: **0.11** · [Changelog](https://github.com/anteroul/messier-engine/blob/main/CHANGELOG.md) ·
[Roadmap](https://github.com/anteroul/messier-engine/blob/main/docs/ROADMAP.md) ·
[Releases](https://github.com/anteroul/messier-engine/releases)

---

## Start here

| I want to… | Go to |
| --- | --- |
| Run the editor | [Getting started](#getting-started) below |
| Learn the editor's controls | [Using the editor](https://github.com/anteroul/messier-engine#using-the-editor) (README) |
| Write gameplay scripts | [Scripting API](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md) |
| Use the engine from my own code | [Using the engine in code](https://github.com/anteroul/messier-engine#using-the-engine-in-code) (README) |
| See what's planned | [Roadmap](https://github.com/anteroul/messier-engine/blob/main/docs/ROADMAP.md) |
| Contribute to the engine | [AGENTS.md](https://github.com/anteroul/messier-engine/blob/main/AGENTS.md): architecture, invariants and workflows |

## Getting started

Download the editor from the [latest release](https://github.com/anteroul/messier-engine/releases/latest) and serve
the unzipped folder from any static web server, or run it from source:

```sh
git clone https://github.com/anteroul/messier-engine.git
cd messier-engine
npm install
npm run dev        # then open http://localhost:5173
```

On NixOS, `nix run` does the same with Node.js 22 from the flake.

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
- Up to 128 dynamic lights; cascaded sun shadows plus point and spot light shadows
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
- Imported sound files or a built-in sound effect synthesizer, in 2D or positioned in 3D

**Workflow**
- Hierarchy, inspector, gizmos with snapping, undo/redo and a Play mode that restores the scene when you stop
- TypeScript behaviour scripts that compile as you type and hot-reload into a running scene; VS Code type-checks them
- Projects are plain folders (scenes, scripts, assets) that sync live with changes made outside the editor
- Prefabs with nested instances, variants and per-instance overrides
- glTF 2.0 and OBJ import by drag and drop
- **Build** downloads the game as a `.zip` holding one self-contained `index.html`, ready for itch.io or GitHub Pages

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
| **[Demo (Messier Arcade)](https://github.com/anteroul/MessierArcade)** | The project the editor opens first: a lit scene with sample models, plus a playable Arcade of small games (Gem Rush, Neon Run, Topple, Starfall) |
| **[Material Lab](https://github.com/anteroul/MaterialLab)** | Every PBR material map side by side |
| **[Twilight Heist](https://github.com/anteroul/TwilightHeist)** | A stealth game built on shadows and blended materials: stay out of the lamps' light |
| **[Aquarium](https://github.com/anteroul/Aquarium)** | A reef whose creatures show skinning, morph targets, layers, state machines and clip events |
| **[Waterworks](https://github.com/anteroul/Waterworks)** | A physics platformer where each obstacle is a physics feature: triggers, joints, layers, water and CCD |

## Project status

Messier is under active development and still at 0.x, so saved files and the scripting API can change between minor
versions; the editor upgrades older scene files when it opens them. Foundations, render quality and animation are
done, physics is wrapping up, and game systems (gamepad and touch input, particles, game UI, navmesh) are next. See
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