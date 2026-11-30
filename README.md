# 🦊 HedgeFox Engine

An open-source game creation engine inspired by **Dreams** (PS4/PS5). You can:

- **Sculpt** your own models with SDF shapes (add, carve, paint, smooth blend, mirror).
- **Wire gadgets** together to make objects and characters behave (96 gadgets, covering every gadget family on the Dreams wiki).
- **Import** your own 3D models (glTF/GLB with animations, OBJ+MTL, FBX, STL, PLY) and sounds (MP3, WAV, OGG, M4A, FLAC).
- **Create with a mouse and keyboard or a gamepad.** You steer a glowing *imp* cursor, like in Dreams, and with a DualShock 4, DualSense or Switch controller you can use **motion controls** (tilt to aim, twist to rotate).
- **Export standalone games** for **Windows, Android and iOS** (and the web).

HedgeFox has no runtime dependencies. The renderer (WebGL2), the physics, the SDF mesher, the audio mixer and the importers are all written from scratch in plain JavaScript, so you can read and change all of it. MIT licensed.

---

> ### ▶ How to start
> - **Windows:** download the zip from the [Releases](../../releases) page, unzip it and double-click **`HedgeFox.exe`**.
> - **Any computer:** double-click **`Start HedgeFox.html`** (in the release zip, or in this folder if you downloaded the code) - it opens in Chrome or Edge.
> - **First time?** Press **F1** (or the **?** button) in the editor for the controls, and try **Demo Dream** on the start screen.

## Quick start

### Option A: HedgeFox.exe (recommended on Windows, no install)
Download the latest **HedgeFox Engine** zip from the [Releases](../../releases) page, unzip it and double-click **`HedgeFox.exe`**. The engine opens in its own app window, with no browser tabs or address bar. It runs through Microsoft Edge's app mode, which every Windows 10/11 PC has.
- Projects you save go to `Documents\HedgeFox Projects`.
- **Export → Windows** makes a ready-to-play `YourGame.exe` in `Documents\HedgeFox Exports`. You don't need Node.js or any other installs.
- Motion controllers and gamepads work.
- To rebuild the .exe after changing the source, install Go and run `node scripts/build-native.mjs`.

### Option B: just open it in a browser
Double-click **`Start HedgeFox.html`** (or open `dist/index.html`) in Chrome or Edge.

### Option C: Electron desktop app (for developers)
1. Install [Node.js 18+](https://nodejs.org).
2. In this folder, run:
   ```
   npm install
   npm start
   ```
   This builds the engine and opens the **HedgeFox Engine** desktop app (Electron).

### Other commands
| Command | What it does |
|---|---|
| `npm run build` | Rebuild `dist/` from `src/` |
| `npm run dev` | Rebuild automatically while you edit the source |
| `npm run serve` | Serve the editor at http://localhost:8080 |
| `npm run export -- --target windows --game MyGame.zip` | Turn an exported game package into an app (`windows`, `android`, `ios`, `web` or `all`) |
| `npm run package-editor:win` | Build an installer for the HedgeFox editor itself |
| `npm run docs` | Regenerate `docs/GADGETS.md` |
| `node tests/run-logic.mjs` | Run one of the browser tests in `tests/` (after `npm install` and `npx playwright install chromium`; run them from this folder) |

---

## Using the editor

On first launch you can pick **New Dream**, **Demo Dream** (a playable example with wiring) or **Open File**.

| | Keyboard & mouse | Gamepad |
|---|---|---|
| Move the imp | Mouse | Left stick |
| Click / select | Left click | ✕ / A |
| Grab & move | Drag with the left button | Hold R2 / RT |
| Push / pull while grabbing | Mouse wheel | Right stick ↕ |
| Rotate | Q/E, Z/C, X/V (hold Shift to snap) | L2 + left stick |
| Scale | `[` `]` | D-pad ↑ ↓ |
| Clone | Ctrl+D or Ctrl+drag | L1 + R2 |
| Delete | Delete | △ / Y |
| Undo / redo | Ctrl+Z / Ctrl+Y | D-pad ← → |
| Create menu | Space | □ / X |
| Logic view (wiring) | Tab | Touchpad / Share |
| Play test | P (Esc stops) | Options |
| Orbit camera | Right-drag or arrow keys | Right stick |
| Pan camera | WASD or middle-drag | L1 + left stick |
| Zoom | Wheel | R1 + right stick |
| Back / close | Esc | ○ / B |

**Motion controls:** connect a DualShock 4, DualSense or Switch controller from *Settings → Motion controls*. Tilt to steer the imp, twist while holding R2 to rotate objects, and press L3 to recentre. This needs Chrome, Edge or the desktop app.

See [docs/CONTROLS.md](docs/CONTROLS.md) for sculpting, motion and play controls.

### Menus like Dreams
**□** / Space shows the bubble menu: the puzzle piece (Create), Search, Tools, Modes, Animate, Gadgets, Guides and Show/Hide, plus Rewind and Play. Click a top bubble to open or close its row. New dreams start empty on the floor guide, like Dreams; add solid ground from Search ▸ Starter kit ▸ Ground. Hold **L1** and press **□** (or press **T**) over any object to open its tweak popup. See [docs/CONTROLS.md](docs/CONTROLS.md) for everything inside them.

### Graphics: Classic or Cinematic
**Settings → Graphics → Look** switches between the original **Classic** look and **Cinematic**, which adds soft, contact-hardening sun shadows and ambient occlusion (Low / Medium / High quality). Exported games can ship with either.

### Sculpting
Pick a shape from **Create menu → Sculpt**, or double-click any sculpture. Click (or ✕ / R2) to stamp a shape and hold to spray. Switch between **Add**, **Carve** and **Paint**. Adjust **Blend** for soft, gooey joins, use **Mirror X** for symmetric models, and use **Move edits** to tweak shapes you have already placed.

### Gadgets & wiring
Select an object, open **Create menu → Gadgets** and pick a gadget: it attaches to the object. Open the **Logic view**, then drag from an output dot (right side) to an input dot (left side) to connect gadgets. Click a wire to cut it. While play testing, the logic view shows live signal values.

Example: wire a *Signal Generator* into an *Advanced Mover*'s X input and the object swings back and forth. The demo dream has more examples.

### Controller Sensor & input switching
Each **Controller Sensor** and **Puppet** has an **Input Source** setting: *Auto* (gamepad N, plus keyboard for player 1), *Keyboard & Mouse*, *Gamepad 1 to 4*, *Touch screen* or *Any device*. Keyboard keys for play are fully remappable in **Create menu → Settings**. Button icons switch automatically between PlayStation, Xbox and Nintendo, or you can choose a style.

---

## Exporting games

Click **⇪ Export** in the top bar and choose a target:

| Target | Result | What you need |
|---|---|---|
| **Web** | An HTML5 folder (zip) you can put on itch.io or any host | nothing |
| **Windows** | `.exe` installer and portable `.exe` (Electron) | Node.js |
| **Android** | `.apk` (Capacitor) | Node.js, Android Studio (SDK), Java 17 |
| **iOS** | Xcode project (Capacitor) | A Mac with Xcode |

- **In the desktop app**, the export builds the app for you. Output goes to `Documents/HedgeFox Exports/`.
- **In the browser**, you get a game package `.zip`. Then run `npm run export -- --target <target> --game <zip>` in this folder. Each zip includes a README with the exact steps.

Exported games get touch controls on phones and tablets, gamepad and keyboard support, a pause menu and fullscreen.

---

## Project layout

```
src/
  math.js, util.js, bvh.js     core helpers
  render/                      WebGL2 renderer: shadows, sky, bloom, grading, skinning, Cinematic look (soft shadows + ambient occlusion)
  sculpt/sdf.js                SDF shapes + surface-nets mesher (runs in a Web Worker)
  physics/physics.js           rigid bodies, joints, character controller, raycasts
  audio/audio.js               mixer channels, 3D sound, built-in synth sounds
  input/                       keyboard/mouse/gamepad/touch, the imp cursor
  io/                          project format, importers (glTF/OBJ/FBX/STL/PLY), zip
  gadgets/                     all 96 gadgets (sensors, logic, movers, gameplay, camera, connectors, sound, animation)
  runtime/                     World (runs a scene), HUD, play session
  editor/                      editor UI: menu, inspector, logic view, sculpt mode, export
  player/main.js               standalone player used by exported games
desktop/                       Electron desktop app
scripts/                       build, serve, export/packaging, docs
docs/                          gadget reference, controls
```

Project files are plain JSON (`.hfox`), with imported assets embedded. The editor also autosaves to your browser.

### Adding your own gadget
```js
import { defineGadget } from './registry.js';
defineGadget({
  type: 'blinker', name: 'Blinker', category: 'logic', icon: '✺', desc: 'Turns on and off.',
  props: [{ id: 'rate', name: 'Rate', type: 'number', default: 1, min: 0.1, max: 10 }],
  outputs: [{ id: 'out', name: 'Output' }],
  update(g, dt) { g.state.t = (g.state.t || 0) + dt; g.set('out', Math.floor(g.state.t * g.p.rate) % 2); },
});
```

## Current limitations (contributions welcome!)
- Physics is a compact custom solver. Dynamic objects use box, sphere or capsule colliders, and exact mesh collision is for static objects only.
- glTF files using Draco or Meshopt compression aren't supported. FBX import is static geometry only, so use glTF for animated characters.
- There is no in-engine music sequencer yet.
- Building for iOS requires a Mac. This is an Apple requirement.

## License
MIT. See [LICENSE](LICENSE). "Dreams" is a trademark of Sony Interactive Entertainment. HedgeFox is an independent project inspired by it and is not affiliated with Sony or Media Molecule.
