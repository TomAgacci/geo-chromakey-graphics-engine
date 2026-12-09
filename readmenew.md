# Geo-chromakey Graphics Engine

A blank, dependency-free starter repository for building software-rendered 3D projects in the browser.

This package separates the reusable engine from examples. Start in `src/` for engine work or copy `examples/park/` when creating a scene.

## Core geometry stability

The renderer clips polygons against the complete camera frustum before projection. Shared mesh vertices are transformed once per frame, which prevents near-plane wedges and tree-facet drift. See `BUGFIX.md`.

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


## Included complete demo

The repository now includes a self-contained fixed park demo at `park-demo.html` and `demos/fixed-park/index.html`. Both contain the full demo in one HTML file, while `src/` contains the reusable engine modules.

The demo uses the corrected camera-space clipping path and does not require the module tree to run.

## Start building

Run a local server from the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` for the blank engine shell or `http://localhost:8080/examples/park/` for the starter park scene.

## License

Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International. See `LICENSE`.
