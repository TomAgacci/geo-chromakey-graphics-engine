Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International
CC BY-NC-ND 4.0

This work is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License.

You are free to:

Share — copy and redistribute the material in any medium or format.

Under the following terms:

Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.

NonCommercial — You may not use the material for commercial purposes.

NoDerivatives — If you remix, transform, or build upon the material, you may not distribute the modified material.

No additional restrictions — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

License reference:
https://creativecommons.org/licenses/by-nc-nd/4.0/

SPDX identifier: CC-BY-NC-ND-4.0

For the complete legal code, see:
https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode
# Geo-chromakey Graphics Engine

A blank, dependency-free starter repository for building software-rendered 3D projects in the browser.

This package separates the reusable engine from examples. Start in `src/` for engine work or copy `examples/park/` when creating a scene.

## Included engine modules

- `core/Engine.js` - frame loop and engine coordination
- `core/Camera.js` - camera state and projection settings
- `render/Renderer.js` - software render pipeline
- `render/Rasterizer.js` - CPU triangle rasterization
- `render/ZBuffer.js` - reusable depth buffer
- `render/Clipper.js` - near-plane polygon clipping
- `math/Transform.js` and `Vec3.js` - transform/vector helpers
- `scene/Scene.js`, `Mesh.js`, `Primitives.js` - scene graph building blocks
- `input/Input.js` - keyboard, pointer lock, and mouse deltas
- `audio/AudioEngine.js` - minimal Web Audio entry point

## Start building

Run a local server from the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` for the blank engine shell or `http://localhost:8080/examples/park/` for the starter park scene.

## License

Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International. See `LICENSE`.



OLD

# Geo-chromakey Graphics Engine

**Geo-chromakey Graphics Engine** is a dependency-free browser graphics experiment built around CPU-side triangle rasterization, a software Z-buffer, near-plane clipping, vector-derived geometry, and a compact first-person park demo.

The repository is deliberately small: open one HTML file and the complete renderer, scene, controls, audio experiment, and HUD run locally in the browser.

## Ramanujan Park demo

`index.html` contains the interactive park scene. The demo includes polygonal trees, parabolic arch sculptures, vector-built skull forms, a fountain, path, bench, perspective camera, depth testing, lighting, and a small Web Audio layer.

### Controls

| Input | Action |
|---|---|
| `W A S D` | Move |
| Mouse | Look |
| `Shift` | Sprint |
| `Ctrl` | Crouch |
| `Space` | Jump |
| `1` | Voice tone |
| `2` | Pad/chord |
| `3` | Toggle sequencer |
| `Esc` | Release pointer lock |

Click the start screen to enable pointer lock and browser audio.

## Rendering pipeline

The demo implements its rendering path directly in JavaScript:

1. Scene primitives are defined as vertices and polygon faces.
2. World vertices are transformed into camera space.
3. Polygons crossing the near plane are clipped.
4. N-gons are triangulated at the final raster stage.
5. Triangle pixels are generated on the CPU with barycentric edge tests.
6. An inverse-depth software Z-buffer resolves visibility.
7. Per-face directional lighting produces the final RGB color.
8. The internal render buffer is scaled to the browser canvas.

This keeps the geometry vector-defined while the final visible frame is rasterized explicitly by the engine.

## Project structure

```text
geo-chromakey-graphics-engine/
├── assets/
│   └── logo.svg
├── index.html        # Complete engine + Ramanujan Park demo
├── README.md
├── LICENSE
└── .gitignore
```

## Run locally

No build step is required.

### Option 1: open directly

Open `index.html` in a modern desktop browser.

### Option 2: local HTTP server

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

A local server is useful when testing browser permission behavior such as audio and pointer lock.

## Engine characteristics

- **Runtime:** browser JavaScript
- **Display:** Canvas 2D
- **Geometry:** polygon/vector-defined meshes
- **Rasterization:** CPU triangle rasterizer
- **Visibility:** software inverse-depth Z-buffer
- **Clipping:** near-plane polygon clipping
- **Camera:** first-person yaw/pitch projection
- **Audio:** Web Audio API
- **Dependencies:** none
- **Build system:** none

## Design goal

Geo-chromakey treats geometry as the stable description of the scene and rasterization as the final presentation step. The demo is intended as a compact playground for experimenting with software rendering, unusual polygon construction, color fields, depth, and browser-native interactive graphics without WebGL or an external engine.

## Browser notes

A modern Chromium, Firefox, or Safari-derived browser with Canvas 2D, Pointer Lock, and Web Audio support is recommended. Audio generally requires a user interaction before playback, which is why the demo begins behind a click-to-start screen.
