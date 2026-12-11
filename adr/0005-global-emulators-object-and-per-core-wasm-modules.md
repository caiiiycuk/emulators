# ADR-0005: Deliver one global emulators object and load a WASM module per core on demand

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

Consumers load the SDK with a script tag in the browser or with `require` in Node.js. Each core is large: from 1.5 MB to 8.0 MB of WASM, and a page normally starts one core. The location of the files varies: a consumer can serve them from a path that differs from the page.

## Decision

`dist/emulators.js` is one script that sets the global `emulators` object on `window` or `global`. Each core is a separate file pair, `w<name>.js` and `w<name>.wasm` (`wlibzip`, `wdosbox`, `wdosbox-x`, `wdosbox-x-jspi`, `wdosbox-x-dbg`), which the SDK loads on first use from `pathPrefix` + file name + `pathSuffix`. The same `w<name>.js` file is the direct module and the worker script.

## Consequences

- The script has no module exports. A consumer reads the global object and takes types from `dist/types`.
- A consumer must serve all `w*` files from one location. It must set `emulators.pathPrefix` when that location differs from the page.
- A page downloads only the cores that it starts.
- A new core or build variant is a new `w*` file pair plus a factory function on `Emulators`.
- The build appends the worker bootstrap to each `w<name>.js` in `dist`. The files in `build/wasm` do not have it and work only in direct mode.
