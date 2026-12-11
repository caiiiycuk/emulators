# ADR-0003: Develop the DOSBox-X fork as the main core and keep DOSBox as a legacy core behind the native/jsdos layer

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

The project started with DOSBox and added DOSBox-X in November 2022 (`git log`). DOSBox-X has the features that DOSBox does not have in this project: sockdrive disks, 3Dfx emulation, save states and the debugger. DOSBox is small: `wdosbox.wasm` is 1.5 MB, and `wdosbox-x.wasm` is 8.0 MB (sizes from `src/build.ts`, version 8.5.3). The public API still exposes the DOSBox factory functions, and the Node.js test suite needs the DOSBox artifacts. Both upstream projects assume their own frontend and their own build system.

## Decision

DOSBox-X is the main core and gets all new features, and DOSBox is a legacy core that the project ships but does not develop further. Each core is a js-dos fork kept as a git submodule (`native/dosbox`, `native/dosbox-x`) behind the contracts of ADR-0001 and ADR-0002, with fork patches guarded by the `JSDOS` define. The `native/jsdos` layer replaces the upstream frontend, and `targets/*.cmake` lists the compiled source files instead of the upstream build systems.

## Consequences

- A consumer selects the core by the factory function: `dosbox*` or `dosboxX*`. Both return the same `CommandInterface`.
- A new feature goes into DOSBox-X only. A change must not add a feature to DOSBox.
- A change to a shared contract (ADR-0001, ADR-0002) must keep DOSBox in a state that builds and starts. A no-op implementation is sufficient for DOSBox.
- A DOSBox-X upstream update is a submodule update in the fork. It also needs an update of the file list in `targets/dosbox-x-sdl2.cmake` and of the asyncify list of ADR-0004.
- A core change belongs in the fork repository under `#ifdef JSDOS`. Host-specific code belongs in `native/jsdos`.
- The WASM binaries link GPL-2.0 code. The package license is GPL-2.0, and all linked code must be compatible with it.
