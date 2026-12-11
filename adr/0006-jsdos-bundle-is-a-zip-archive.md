# ADR-0006: Use a ZIP archive as the js-dos bundle and libzip in WASM as the only ZIP implementation

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

A program for the emulator is a file tree plus an emulator configuration. Consumers must create this unit, store it, send it, and save the changes that the user made. Common tools must be able to read the format.

## Decision

A js-dos bundle (`.jsdos`) is a ZIP archive that contains the program files, `.jsdos/dosbox.conf` and an optional `.jsdos/jsdos.json`. libzip compiled to WebAssembly does all ZIP work: the standalone `wlibzip` module on the page, and the same library linked into each core. `persist()` returns a ZIP archive that a later start accepts as an additional bundle.

## Consequences

- The initial file system is an ordered list of bundles, files and configuration. The emulator extracts bundles in order, so a later bundle replaces files of an earlier bundle.
- A start without `.jsdos/dosbox.conf` fails.
- The SDK has no JavaScript ZIP dependency. Bundle operations on the page (`bundle()`, `bundleConfig()`, `bundleUpdateConfig()`) need the `wlibzip` module.
- The emulator extracts bundles into an in-memory file system, so a bundle must fit in WASM memory. Large disk images use sockdrive (ADR-0007).
- An initial entry that does not start with the ZIP signature is a sockdrive changes blob (ADR-0007), not a bundle.
