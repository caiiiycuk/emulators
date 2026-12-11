# ADR-0008: Keep presentation in the consumer: emit frames and sound as events, with opt-in fast paths

- Status: accepted
- Date: 2026-12-11

## Context

This ADR records a decision that was already in force on the record date.

A consumer such as js-dos owns the player UI: the canvas, the scaling, the audio policy and the input devices. The emulator also runs in Node.js, which has no canvas and no audio output. Each message that carries a frame or samples to the page uses time on the page thread.

## Decision

By default the SDK creates no canvas and no audio output. It emits frames (`onFrame`, `onFrameSize`) and samples (`onSoundPush`) as events, and it receives input as commands (`sendKeyEvent`, `sendMouse*`). Two fast paths are opt-in through `BackendOptions`: `canvas`, an `OffscreenCanvas` that the emulator draws with WebGL, and `audioWorklet`, an `AudioWorklet` that receives samples through a `MessagePort`.

## Consequences

- The SDK reads no input devices and maps no keyboard layouts. The consumer converts device input to commands.
- When a fast path is on, the emulator does not emit the matching frame or sound events.
- The SDK owns the resources that a fast path creates. It must release them at exit, as `openspec/specs/audio-worklet-lifecycle` requires.
- A new output type starts as an event. A fast path is an addition that needs its own `BackendOptions` field.
- The default path works in every host, including Node.js. Tests can compare frames without a browser.
