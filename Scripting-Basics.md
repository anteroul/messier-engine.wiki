# Scripting basics

Gameplay code in Messier is TypeScript behaviour scripts. This page is the overview; the
[Scripting API](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md) has the full reference.

A script is a TypeScript file whose default export is a class extending
`Script`. It imports engine API from the `'messier'` module:

```ts
import { Script, vec3, type Vec3 } from 'messier';

export default class Hover extends Script {
  /** Public number fields are inspector parameters. */
  size = 0.8;
  speed = 0.2;
  private home: Vec3 = [0, 0, 0]; // private, protected and _-prefixed fields stay hidden

  start(): void {
    this.home = vec3.clone(this.object.transform.position);
  }

  update(dt: number, time: number): void {
    const a = time * this.speed * Math.PI * 2;
    this.object.transform.position = vec3.add(this.home, [Math.sin(a) * this.size, 0, Math.sin(a * 2) * this.size * 0.5]);
  }
}
```

- A script is a component (`Script` extends `Behaviour`). `this.object` is the
  `GameObject`, `this.transform` its transform, `this.scene` the `Scene` it's in
  (`query()`, `getGroup()`, `findByName()`, `activeCamera()`, `physics`…), and
  `this.find(name)` looks up another object. For example, a follow camera can move
  `this.find('Main Camera')` each frame, and `this.object.camera.fovDeg` changes a camera's zoom.
- Lifecycle hooks: `awake()`, `onEnable()`, `start()`, `fixedUpdate(fixedDt)`,
  `update(dt, time)`, `lateUpdate(dt)`, `onDisable()`, `onDestroy()`. They run
  only in Play, which runs a copy of the scene, so Stop undoes whatever scripts
  did. Scripts can create and destroy objects (`GameObject.instantiate`,
  `GameObject.destroy`), add components and use typed `Signal`s; see
  [docs/scripting.md](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md).
- Scripts import each other by file name: `import { clamp01 } from './MathUtil'`
  or `import Enemy from './Enemy'` (a script's default export is its class). A
  script without a default export is a module of shared code and isn't offered as
  a component. Changing a script recompiles the scripts that import it.
- Scripts compile while you type. Errors are underlined in the editor, listed
  under *Problems* and counted on the Scripts tab. Runtime errors are mapped
  back to the source line, and the throwing behaviour pauses until the script
  changes.
- A script that compiles replaces the class on every object using it, even
  during Play. Running instances keep their state (fields) and get the new
  methods.
- Inspector values are stored as overrides. Changing a field's default in code
  updates every object that hasn't overridden it.
- Scripts are part of the project: `scripts/<Name>.ts` in a project folder,
  written as you edit and reloaded when changed on disk.
  Download one with **⤓ Download**, or import `.ts` files with **Import** or by
  dropping them on the viewport.
- Types are erased, not checked: annotations, generics, `as`, `satisfies`, `!`,
  interfaces, type aliases, overloads, `declare` and modifiers are supported.
  Syntax that needs code generation (enums, namespaces, decorators,
  constructor parameter properties) is reported as an error. This is the same
  rule as Node's `--experimental-strip-types`.

## Input

`input` (from `'messier'`) holds the keyboard, the mouse, gamepads and touches. Keys are named by
[`KeyboardEvent.code`](https://developer.mozilla.org/docs/Web/API/UI_Events/Keyboard_event_code_values)
(`'KeyW'`, `'ArrowUp'`, `'Space'`, `'ShiftLeft'`…), so they stay in the same place on any keyboard layout; mouse
buttons (`'MouseLeft'`…) and gamepad controls (`'GamepadSouth'`, `'GamepadLeftStickUp'`…) are codes too. **Input
actions** name what the player does and bind it to keys, buttons and gamepad controls (**☰ → Input…**, saved in
`project.json`), so a script reads `'jump'` and works on a keyboard and a gamepad alike. `horizontal`, `vertical` and
`move` are built in: WASD, the arrow keys, the left stick and the D-pad.

```ts
import { Script, input } from 'messier';

export default class Player extends Script {
  speed = 3; // meters per second
  jump = 5;

  update(dt: number): void {
    // WASD, the arrow keys, the left stick or the D-pad: y up, never longer than 1, so diagonals aren't faster
    const [x, y] = input.vector('move');
    const z = -y; // forward is −Z

    const speed = input.isDown('ShiftLeft', 'GamepadLeftStickPress') ? this.speed * 2 : this.speed;
    const body = this.object.rigidBody;
    if (body?.type === 'dynamic') {
      // Set the velocity: moving a dynamic body's transform counts as a teleport.
      body.velocity = [x * speed, body.velocity[1], z * speed];
      // 'jump': an action the project defines (☰ → Input…), e.g. Space and the pad's A / ✕.
      if (input.pressed('jump')) body.velocity = [body.velocity[0], this.jump, body.velocity[2]];
      if (x || z) body.wake(); // a resting body sleeps and ignores velocity changes
    } else {
      const p = this.object.transform.position;
      this.object.transform.position = [p[0] + x * speed * dt, p[1], p[2] + z * speed * dt];
    }
  }
}
```

| Call | Returns |
| --- | --- |
| `input.isDown(...codes)` | `true` while any of the keys, buttons or actions is held |
| `input.pressed(...codes)` / `input.released(...codes)` | `true` for one frame after any of them went down / up (key repeat doesn't count) |
| `input.axis('horizontal' \| 'vertical' \| action)` | -1…1 (up is positive); keys give -1, 0 or 1, sticks anything between |
| `input.axis(negative, positive)` | the same for your own lists, e.g. `input.axis(['KeyQ'], ['KeyE'])` |
| `input.vector('move' \| action)` | `[x, y]`, y up, at most 1 long |
| `input.value(...codes)` | how far any of them is held, 0…1 (triggers and sticks are analog) |
| `input.gamepad(n)` / `input.gamepads` | one pad (`stick('left')`, `trigger('right')`, `rumble(…)`, its own `pressed`…) / all of them |
| `input.touches` | the fingers on the view: `id`, `position`, `start`, `delta`, `began`, `ended` |

See [docs/scripting.md](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md#input) for the mouse, pointer lock, every gamepad code and rebinding.

While playing, the viewport has the keyboard: plain keys go to scripts
instead of the editor's shortcuts (so `W` doesn't switch the gizmo), and
**Esc** stops Play. Ctrl shortcuts and right-drag fly still work, and typing
in an inspector field or the code editor never reaches the game. Key state is
cleared on Play, Stop and when the window loses focus. Outside the editor,
forward events yourself with `input.keyDown(e.code)` / `input.keyUp(e.code)`, and hand `input.gamepadSource` the
gamepads (`src/inputBinding.ts` does both for built games).
