# ADR-0009: Render 3Dfx through the DOSBox-X OpenGL Voodoo path, gl4es and WebGL 1

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date. `CHANGELOG.md` lists 3Dfx acceleration through WebGL as an addition of v8.4.0.

The OpenGL Voodoo path of DOSBox-X needs desktop OpenGL. A browser supplies only WebGL, which is an OpenGL ES API.

## Decision

3Dfx acceleration uses the OpenGL Voodoo path of DOSBox-X. gl4es translates its desktop OpenGL calls to OpenGL ES 2, and Emscripten maps these calls to a WebGL 1 context on the canvas of ADR-0008. CMake builds gl4es as a static library from a pinned commit.

## Consequences

- The OpenGL Voodoo path needs a WebGL context, which exists only with the `canvas` option of ADR-0008.
- The 2D frame blit and the 3Dfx renderer share one WebGL context. Each must keep the GL state of the other intact.
- The build is limited to WebGL 1 features: `MIN_WEBGL_VERSION=1` and `MAX_WEBGL_VERSION=1`.
- A gl4es update is a change of the pinned commit in `CMakeLists.txt`.
- Only DOSBox-X has 3Dfx (ADR-0003).
