# ADR-0001: Run every backend through CommandInterface over a TransportLayer

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

The same emulator must run in three hosts: on the page thread, in a Web Worker, and in Node.js. Each host exchanges data with the emulator in a different way. A separate API for each host would force every consumer to handle each host. The public API also lets a consumer supply its own transport.

## Decision

Every backend exposes one public contract, `CommandInterface`. One implementation, `CommandInterfaceOverTransportLayer`, builds this contract on a `TransportLayer` that carries named messages: `wc-*` from the client to the emulator and `ws-*` from the emulator to the client. Each message carries a `sessionId`, and each side ignores a message with a different `sessionId`.

## Consequences

- A new host needs only a new `TransportLayer`. `emulators.backend(init, transportLayer)` accepts a transport that the consumer supplies.
- The direct backend and the worker backend share all command logic. The Node.js backend is the direct backend.
- A new emulator feature needs a new message name on both sides of the transport. Consumer-facing code must not call the WASM module directly.
- Message payloads must be compatible with structured clone, because the worker transport uses `postMessage`.
- A change to an existing message name or payload breaks external transports. Treat it as a breaking change.
- Several emulator instances can share one message channel, because `sessionId` isolates them.
