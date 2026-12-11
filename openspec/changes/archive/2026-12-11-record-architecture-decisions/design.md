## Context

The motivation is in `proposal.md`. No `adr/` directory exists, so no ADR is in force and the `Supersedes` graph is empty.

Sources checked during preparation: `README.md`, `CHANGELOG.md`, `package.json`, `.gitmodules`, `CMakeLists.txt`, `targets/*.cmake`, `gulpfile.ts/*`, `src/**`, `native/jsdos/**`, `native/sokol/**`, `.github/workflows/build.js.yml`, `openspec/specs/**`, archived changes and `git log`. The internal code of the `native/dosbox` and `native/dosbox-x` submodules was checked only at the `#ifdef JSDOS` points.

## Goals / Non-Goals

**Goals:**
- Record the architectural decisions that are already in force, so that later changes are checked against them.
- Give each ADR evidence in the repository that a reader can check.

**Non-Goals:**
- Make new decisions or change decisions that are in force.
- Describe behavior that belongs to `openspec/specs`.
- Describe algorithms: audio DSP, the OPFS cache format, chunk sizes, the asyncify list.

## Decisions

### Selection criterion

A decision gets an ADR when all three conditions of the `adr` schema hold: it is a long-term commitment (pattern, technology, boundary, contract), it constrains future changes, and a violation needs changes in several modules. The alternative "record everything found in the code" was rejected: an ADR about implementation details becomes stale at the first refactoring and devalues the other ADRs.

### One ADR is one boundary or one technology

Related facts are merged when they cannot change separately. Example: Asyncify and the JSPI variant are in one ADR, because both implement one cooperative execution model. The TypeScript contract (`TransportLayer`) and the C contract (`protocol.h`) are recorded separately: they can change independently.

### ADR set

| ADR | Decision | Evidence |
|---|---|---|
| 0001 | Every backend runs through `CommandInterface` over a `TransportLayer` with `wc-*`/`ws-*` messages and a `sessionId` | `src/protocol/protocol.ts`, `src/emulators.ts`, `src/dos/dosbox/ts/{direct,worker}.ts` |
| 0002 | The emulator core is separated from the host by the C contract `client_*`/`server_*` | `src/protocol/protocol.h`, `worker-protocol.cpp`, `native/sokol/*`, `targets/sokol.cmake` |
| 0003 | DOSBox-X is the main core, DOSBox is a legacy core without further development; both are forks in submodules behind the `native/jsdos` layer | `.gitmodules`, `targets/dosbox.cmake`, `targets/dosbox-x-sdl2.cmake`, `native/jsdos/*` |
| 0004 | Cooperative single-thread emulation loop: Asyncify with an explicit function list, JSPI as a permanent build variant | `targets/*.cmake`, `targets/*-asyncify.txt`, `native/jsdos/jsdos-asyncify.cpp`, `gulpfile.ts/asyncify.ts` |
| 0005 | Delivery: the global `emulators` object and a separate WASM module per core, loaded from `pathPrefix` | `src/emulators.ts`, `src/impl/modules.ts`, `gulpfile.ts/emulators.ts`, `worker-server.js` |
| 0006 | A js-dos bundle is a ZIP archive with `.jsdos/dosbox.conf`; libzip in WASM is the only ZIP implementation | `src/impl/emulators-impl.ts`, `src/dos/bundle/dos-bundle.ts`, `worker-protocol.cpp`, `targets/zip.cmake` |
| 0007 | Sockdrive: a block device that loads ranges from static HTTP hosting, with an OPFS cache and writes as an overlay | `src/sockdrive/*`, `native/jsdos/sockdrive/*`, `CHANGELOG.md` v8.4.0 |
| 0008 | The SDK does not own presentation: frames and sound are events; OffscreenCanvas and AudioWorklet are options | `src/emulators.ts` (`BackendOptions`, `CommandInterfaceEvents`), `audio-worklet.ts`, `worker-protocol.cpp` |
| 0009 | 3Dfx: Voodoo OpenGL through gl4es on WebGL 1 | `CMakeLists.txt` (ExternalProject `gl4es`), `targets/dosbox-x-sdl2.cmake`, `native/jsdos/jsdos-voodoo-vogl.cpp` |
| 0010 | The consumer supplies the network transport (`BackendOptions.net`); the SDK only forwards packets | `src/protocol/protocol.ts` (`Net`), `native/jsdos/jsdos-net.cpp`, `CHANGELOG.md` v8.4.0 |
| 0011 | The debugger exists only in a separate DOSBox-X debug build | `gulpfile.ts/wasm.ts`, `targets/dosbox-x-sdl2.cmake` (`DOSBOX_DEBUG`), `CHANGELOG.md` v8.5.0 |

### What does not get an ADR

- The audio lifecycle and the delivery of Worker errors: these are behavior requirements, and `openspec/specs` already records them.
- The test strategy (Node through the direct backend, the browser through Playwright): a process, not architecture. `AGENTS.md` already records the mandatory checks.
- The OPFS cache format, LZ4 compression, the 4 MiB chunk size, request retries: implementation details inside the boundaries of ADR 0006 and 0007.
- The GPL-2.0 license: an external constraint from DOSBox, not a project decision. ADR 0003 states it as a consequence.
- The build tools (Emscripten SDK, CMake + Ninja, gulp): implementation, not an architectural commitment. The user decided this on 2026-12-11.
- `BackendOptions.ports` and `sockdrive3`: decisions of the change `add-sockdrive3-hook`, which is not accepted yet.

### Language, date and status

The `adr/` files are in English. The schema rule forbids edits of an accepted ADR, so a translation at archive time is not possible. The change artifacts stay Russian until archive time, by the `openspec-ru` rules.

All ADRs get `Status: accepted` and `Date: 2026-12-11`, the record date. The Context section of each ADR states that the decision was in force before the record. The alternative "restore the date from `git log`" was rejected: `git log` does not contain the moment of most decisions. Example: `src/protocol/protocol.h` was created on 27.02.2020 (comment in the file), and the history has no entries between the commits of 2019-01-04 and 2021-04-01 (checked with `git log --reverse`).

### User answers of 2026-12-11

- JSPI is a permanent build variant. It does not replace Asyncify. Recorded in ADR 0004.
- DOSBox is a legacy core that gets no further development. Only DOSBox-X gets new features. Recorded in ADR 0003.

### Number order

The numbers go from fundamental boundaries to specific technologies: 0001–0004 describe contracts and the execution model, 0005–0008 describe delivery and data, 0009–0011 describe individual technologies. No ADR supersedes another, and no file has a `Supersedes` line.

## Risks / Trade-offs

- [An ADR records an accident of the implementation as a commitment] → the user reviews each ADR before apply. A wrong ADR is deleted before the first commit; after the commit a new ADR supersedes it.
- [The reasons for the decisions are reconstructed from code and CHANGELOG, not from the author's words] → the Context section contains only forces that a reader can check. The user confirmed the status of JSPI and DOSBox on 2026-12-11.
- [11 ADRs start to constrain the active change `add-sockdrive3-hook`] → checked: its proposal does not contradict ADR 0001, 0003 and 0007.
