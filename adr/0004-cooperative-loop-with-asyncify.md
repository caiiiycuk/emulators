# ADR-0004: Run the emulation loop cooperatively on one thread with Asyncify

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

The emulator cores run a blocking main loop. A browser thread must return to the event loop to receive messages, timers and network data. WebAssembly threads need cross-origin isolation of the embedding page, which the SDK cannot guarantee. Asyncify instruments functions and increases code size and run time, so the instrumented set must stay small.

## Decision

Each emulator instance runs on one thread and yields to the event loop through the `syncSleep` import. The default builds use Emscripten Asyncify with an explicit function list: `targets/dosbox-asyncify.txt` and `targets/dosbox-x-asyncify.txt`. `wdosbox-x-jspi` is a permanent build variant of the same model that uses JSPI and does not replace the Asyncify builds.

## Consequences

- The WASM targets use no pthreads and no `SharedArrayBuffer`. The SDK works on pages without cross-origin isolation.
- Every function that can be on the call stack during `syncSleep` must be in the asyncify list. A missing function fails at run time with `RuntimeError: unreachable`.
- `gulp dosboxAsyncify` and `gulp dosboxXAsyncify` add functions to the list from a captured stack trace. A core update needs a refresh of the list.
- A blocking wait in the core, for example a wait for a sockdrive range, is a loop around `asyncify_sleep`.
- Pause is a property of the sleep: a paused emulator does not return from `syncSleep`.
- The JSPI variant needs no function list, but it needs a browser that supports JSPI.
- The project maintains both DOSBox-X variants. A DOSBox-X change must work in the Asyncify build and in the JSPI build.
