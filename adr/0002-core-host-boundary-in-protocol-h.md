# ADR-0002: Separate the emulator core from its host with the C contract in protocol.h

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

DOSBox and DOSBox-X expect a frontend that owns the window, the audio device, the input devices and the main loop. A browser worker has none of these. The project also needs a native desktop build, so that developers can debug the same core code with native tools.

## Decision

`src/protocol/protocol.h` is the only boundary between an emulator core and its host for frames, sound, input, logs, network packets and sockdrive data. It declares every function that crosses this boundary, in two groups: `client_*` and `server_*`. Two hosts implement the contract: `src/dos/dosbox/cpp/worker-protocol.cpp` for WebAssembly and `native/sokol` for desktop.

## Consequences

- A new host feature needs a declaration in `protocol.h` and an implementation in each host. A host that does not support the feature supplies a no-op implementation.
- The desktop targets `dosbox-sokol` and `dosbox-x-sokol` run the same core code as the WebAssembly targets.
- Both cores share one contract. A function that only one core uses is still part of the shared header.
- Core code must not call browser APIs or sokol APIs for the data listed above. The cooperative sleep of ADR-0004 is outside this contract.
- `worker-protocol.cpp` is the single place that translates the C contract to the messages of ADR-0001.
