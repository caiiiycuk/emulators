# ADR-0007: Load large disks as sockdrive with HTTP range files, an OPFS cache and a write overlay

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

Windows 9x guests and large games need disk images of hundreds of megabytes. A bundle of ADR-0006 must fit in memory, and the browser downloads all of it before the start. Legacy drive addresses use the WebSocket scheme `wss://sockdrive.js-dos.com`, and the code rewrites them to HTTPS addresses. The cache was IndexedDB until the commit "replace indexed db with opfs" of 2026-03-05.

## Decision

A sockdrive is a block device for DOSBox-X. Its image is a directory of fixed-size range files on static HTTP hosting: `sockdrive.metaj`, `preload.raw` and `<range>.raw`. JavaScript code that runs beside the WASM module loads ranges on demand, caches them in OPFS, and keeps written sectors as an overlay that `persist()` returns.

## Consequences

- Any static file host or CDN can serve a drive. The project runs no drive server.
- The hosted image is read-only. User changes exist only as the overlay. The consumer must store the overlay and pass it as an initial entry at the next start.
- Range data does not cross the transport of ADR-0001. Only statistics and the saved overlay cross it.
- The persistent cache needs OPFS. Without OPFS the cache is in memory only.
- A read of a range that is not loaded blocks the core in a sleep loop (ADR-0004). Preload lists decrease these waits.
- Only DOSBox-X mounts a sockdrive. The classic DOSBox build does not include the sockdrive code.
- The core gets sectors through the sockdrive functions of `protocol.h` (ADR-0002), so the desktop host has its own implementation.
