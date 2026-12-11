# ADR Review Manifest

## ADR Review Completed

- Date: 2026-12-11
- Reviewer: AI agent (OpenCode). The user review is task 1.1 in `tasks.md`.
- Change: record-architecture-decisions

## In-Force ADR Context Reviewed

- None: no existing repository-level ADRs were present.

## Repository-Level ADRs Created

- adr/0001-command-interface-over-transport-layer.md - every backend runs through `CommandInterface` over a `TransportLayer`
- adr/0002-core-host-boundary-in-protocol-h.md - the C contract in `protocol.h` separates the core from the host
- adr/0003-two-forked-cores-behind-jsdos-layer.md - DOSBox-X as the main core, DOSBox as a legacy core without further development, both behind the `native/jsdos` layer
- adr/0004-cooperative-loop-with-asyncify.md - cooperative single-thread emulation loop on Asyncify, JSPI as a permanent build variant
- adr/0005-global-emulators-object-and-per-core-wasm-modules.md - the global `emulators` object and a separate WASM module per core
- adr/0006-jsdos-bundle-is-a-zip-archive.md - a js-dos bundle as a ZIP archive, libzip in WASM as the only ZIP implementation
- adr/0007-sockdrive-range-loaded-block-device.md - sockdrive: ranges from static HTTP hosting, an OPFS cache, a write overlay
- adr/0008-consumer-presents-frames-and-sound.md - frames and sound as events, OffscreenCanvas and AudioWorklet as options
- adr/0009-3dfx-through-gl4es-on-webgl1.md - 3Dfx through OpenGL Voodoo, gl4es and WebGL 1
- adr/0010-consumer-supplies-network-transport.md - the consumer supplies the network transport through `BackendOptions.net`
- adr/0011-debugger-only-in-debug-build.md - the debugger only in a separate DOSBox-X debug build

## Notes

- All 11 ADRs record decisions that were in force before this change. The change introduces no new decisions.
- No ADR supersedes another: no file has a `Supersedes` line.
- The `adr/` files are in English and are not edited after the first commit. `design.md` gives the reason.
- On 2026-12-11 the user confirmed the status of JSPI (ADR 0004) and DOSBox (ADR 0003) and excluded the ADR about the build tools.
