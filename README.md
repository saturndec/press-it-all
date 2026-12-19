# Press It All

[Play in your browser](https://pressitall.pages.dev/) · [Download the full game](https://github.com/saturndec/press-it-all/releases/latest) · [Recreate a scene](docs/authoring.md) · [MIT license](LICENSE)

[![Press It All — hydraulic press and soda can](orbit/src/game/cover.jpg)](https://pressitall.pages.dev/)

Hold the press just as a soda can starts to buckle. Orbit around the crease, then finish the stroke at one-eighth speed. Try the same move with a steel spring, a stack of coins, or a tower of plastic bricks.

**20 objects, 41 setups.** The browser renders each view in 3D with Three.js and WebGL 2. The press follows precomputed material and force data. Live geometry, lighting, secondary motion and spatial sound respond to the controls. Force values are simulated for gameplay.

## Run from source

Use Node.js 22 or newer, npm and a recent browser with WebGL 2, WebAssembly SIMD, Web Audio and gzip `DecompressionStream`.

```sh
git clone https://github.com/saturndec/press-it-all.git
cd press-it-all
npm ci
npm run dev
```

Open [127.0.0.1:4173](http://127.0.0.1:4173/). The first soda can, workshop, sound and all selection cards are included. The local server fetches missing setups and slow-motion audio from the public game on demand. It verifies size and SHA-256 before caching the files under `.cache/data`. Restart the server after source edits.

The game selects English, Spanish or Japanese from the browser language, falling back to English. Collection progress and preferences stay in local storage. This build has no play analytics or account requirement.

## Controls

| Action | Mouse and touch | Keyboard |
| --- | --- | --- |
| Lower the press | Hold the scene or press button | Hold Space or Enter |
| Pause and continue | Release, then hold again | Release and hold again |
| Orbit | Drag | |
| Zoom | Scroll or pinch | |
| Pan | Right-drag or drag with two fingers | |
| Change object | Open the collection | G |
| Change setup | Select the object name | V |
| Recenter or view from above | Use camera controls | R or T |
| Mute, hide controls or go fullscreen | Use the toolbar and settings | M, I or F |

The press lifts automatically at the material limit. Tap again for the next item. The collection also has a sound quiz.

## Play offline or self-host

The [web ZIP](https://github.com/saturndec/press-it-all/releases/latest) includes every setup and audio rate, about 1 GB. Extract it and serve the folder over HTTP. With Python 3 installed, run this in the extracted folder and open [the game](http://127.0.0.1:4173/).

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

To build the same static site from source, run

```sh
npm run build
npm run serve
```

The build places all assets in `dist/`. Any static host can serve that folder. Serve the `.bin` files as `application/octet-stream` with their bytes intact. The game handles the internal gzip layer. Opening `index.html` via `file://` will usually block data loading.

By default, a full build downloads missing assets to the local cache. You can prefetch them with `npm run assets`. To use a local copy of the web ZIP as the only source for missing data, set `PRESS_ASSET_DIR` to its extracted `data` directory. For example, on macOS or Linux use `PRESS_ASSET_DIR=/path/to/data npm run build`. The static game makes no requests to the original host.

## Explore the code

| Area | Start here |
| --- | --- |
| Input, menus, localization and the game loop | [orbit/src/game](orbit/src/game) |
| Stroke timing, force and release | [press.js](orbit/src/press.js), [source.js](orbit/src/source.js), [recovery.js](orbit/src/recovery.js) |
| Object geometry, materials and shaders | [subjects](orbit/src/subjects), [studio](orbit/src/studio), [src/rig](src/rig) |
| C++ kernels and prebuilt WebAssembly | [orbit/geometry](orbit/geometry) |
| Spatial audio, machine and material buses | [sound](orbit/src/sound), [acoustics](orbit/acoustics) |
| Offline simulations and archive authoring | [solver](solver), [orbit/tools](orbit/tools), [worked example](docs/authoring.md) |
| Development server, packaging and tests | [tools](tools), [tests](tests) |

The web build uses the published scene data. The optional offline research tools include a worked coin example. Some other jobs depend on native macOS libraries and intermediate simulation files that are outside this release.

## Check your changes

```sh
npm test
npx playwright-core install chromium
npm run smoke
npm run build
npm run smoke -- --all
```

The unit tests run offline after `npm ci`. The default browser test exercises the included scene, browser language preferences, touch and mouse input. The last command loads every setup from `dist/`. For visual bugs, please include the setup, browser, input device and a screenshot or short recording.

## License

The [MIT license](LICENSE) covers original source code, artwork, generated scene data and sound in this project. Keep the copyright and permission notice when redistributing. Third-party components and source datasets retain their own terms. See [third-party notices and credits](THIRD_PARTY_NOTICES.txt).
