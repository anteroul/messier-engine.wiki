# Using the engine in code

Messier can be used as a library, without the editor: create an `Engine` on a canvas and build the scene in code.

```ts
import { CameraComponent, Engine, GameObject, Light, Material, RigidBody, Rotator, createCube, createPlane, createSphere, fitCollider, loadModelFromURL, quat, vec3 } from './engine';

const engine = await Engine.create(document.querySelector('canvas')!);

const cube = new GameObject('Cube');
cube.mesh = createCube(1);
cube.material = new Material('Red', { baseColor: [0.8, 0.1, 0.1, 1], roughness: 0.4 });
cube.transform.position = [0, 0.5, 0];
cube.addComponent(Rotator, { speedY: 90 }); // components: addComponent / getComponent / removeComponent
engine.scene.add(cube);

const sun = new GameObject('Sun');
sun.light = new Light('directional', [1, 0.95, 0.9], 2);
sun.light.castShadows = true;
sun.transform.setEulerDeg(-50, 30, 0); // lights shine along local -Z
engine.scene.add(sun);

const floor = new GameObject('Floor');
floor.mesh = createPlane(20);
floor.rigidBody = new RigidBody('static');
fitCollider(floor.rigidBody, floor.mesh); // plane -> 0.2 m slab below y = 0
engine.scene.add(floor);

const ball = new GameObject('Ball');
ball.mesh = createSphere(0.5);
ball.transform.position = [0, 4, 0];
ball.rigidBody = new RigidBody('dynamic', { shape: 'sphere', radius: 0.5, restitution: 0.6 });
engine.scene.add(ball);
// From a behaviour or anywhere else: ball.rigidBody.addImpulse([2, 0, 0]);

const cam = new GameObject('Main Camera');
cam.camera = new CameraComponent({ fovDeg: 50 }); // or { projection: 'orthographic', orthoSize: 5 }
cam.transform.position = [0, 4, 10];
cam.transform.rotation = quat.lookRotation(vec3.sub([0, 1, 0], cam.transform.position)); // cameras look along local -Z
engine.scene.add(cam); // the engine renders through scene.activeCamera(), or engine.camera when there is none

engine.scene.add(await loadModelFromURL('/models/lantern.glb'));
engine.setPlaying(true); // run behaviours and physics
engine.start();
```

Objects are composed from components (`MeshRenderer`, `Light`, `CameraComponent`,
`RigidBody`, behaviours); `obj.mesh`, `obj.light` and friends are shortcuts. See
[docs/scripting.md](https://github.com/anteroul/messier-engine/blob/main/docs/scripting.md) for the component, lifecycle, transform,
signal and `Time` APIs.

To add a built-in behaviour, subclass `Behaviour` in `src/engine/behaviours.ts`,
give it a `static readonly typeName` and register it in `BEHAVIOURS`. It then
shows up in the inspector's **Add…** menu, and its public number fields become
editable parameters automatically.

## Scripts from code

From code, scripts are assets in `scene.scripts`:

```ts
import { ScriptAsset } from './engine';

const hover = engine.scene.scripts.add(new ScriptAsset('Hover', source));
hover.compile(); // false on errors; see hover.diagnostics
obj.attachComponent(hover.create({ speed: 0.5 })); // a Script component, with optional overrides
```
