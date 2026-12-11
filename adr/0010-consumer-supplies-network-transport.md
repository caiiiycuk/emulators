# ADR-0010: Let the consumer supply the network transport through BackendOptions.net

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date. `CHANGELOG.md` lists the networking layer for WebRTC-NET as an addition of v8.4.0.

DOS multiplayer uses IPX. A browser has no raw sockets. Peer discovery, signalling and NAT traversal need servers and policy that belong to the product, not to the emulator SDK.

## Decision

The SDK contains no network transport: the consumer passes a `Net` object in `BackendOptions.net`. This object supplies a peer identity, alias registration and lookup, and binary send and receive between peers. The SDK moves packets between this object and the IPX emulation in the core through the messages of ADR-0001.

## Consequences

- The SDK has no dependency on WebRTC or on a signalling server. Any transport that implements `Net` works.
- Without `BackendOptions.net`, an emulator instance has no network.
- Packets cross the page thread: the page polls `Net` and sends each packet as a message. Network latency includes this step.
- The IPX client and server logic stays in the core layer (`native/jsdos/jsdos-ipx*.cpp`). The transport only carries bytes between peers.
- The desktop host connects to HumbleNet directly when the build sets `USE_HUMBLENET`.
