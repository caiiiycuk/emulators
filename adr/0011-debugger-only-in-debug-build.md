# ADR-0011: Keep the debugger in a separate DOSBox-X debug build

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date. `CHANGELOG.md` lists the split of regular and debug DOSBox-X builds as a change of v8.5.0.

An investigation of a guest failure needs breakpoints, the CPU state and access to guest memory. The DOSBox-X debugger adds code to the core. Most users never debug.

## Decision

Debugger sources compile only when the CMake option `DOSBOX_DEBUG` is on. The debug core is a separate artifact, `wdosbox-x-dbg`, that only the `debug` and `production` gulp tasks build and only `dosboxXDebugWorker` starts. It connects as a WebSocket client to an MCP bridge on the port in `BackendOptions.mcpServerPort`.

## Consequences

- The regular cores contain no debugger code.
- A debug feature must not go into `wdosbox`, `wdosbox-x` or `wdosbox-x-jspi`.
- In the browser, the debugger exists only for DOSBox-X in worker mode.
- The emulator opens the connection, so the page needs no server. The MCP bridge is an external process.
- The debug core has its own CMake build directory, `build/debug`. The production build compiles DOSBox-X one more time for it.
