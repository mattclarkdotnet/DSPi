# Test Suite Notes

## Current State

There is no automated test suite in this repository yet. The current roadmap item is an options/design deliverable, so its immediate verification is documentation review and source cross-checking.

## Coverage Goals

Future control-interface implementation should build coverage around behavior visible to a controller, not the private shape of the dispatch code:

- Command ID, direction, `wValue`, payload, and response parity with USB.
- Deferred command acceptance for flash, preset, output topology, and bulk SET operations.
- Bulk transfer integrity for `WireBulkParams` over USB, I2C, and UART.
- Transport framing errors that do not corrupt live DSP state.
- Audio continuity around operations that currently require mute and pipeline reset handling.

## Notable Edge Cases

- `REQ_GET_ALL_PARAMS` / `REQ_SET_ALL_PARAMS` use a large `WireBulkParams` payload and need chunking outside USB.
- Some current USB SET commands silently ignore invalid payloads; parity tests should capture that behavior before any future semantic cleanup.
- Preset and flash commands may return accepted before work completes.
- Same-command pending flags can be last-writer-wins in current behavior.
- I2C controller read timing may request bytes before a main-loop response is ready.

## Future Tooling

Useful future tooling would include a host-side command corpus derived from the USB command reference, a firmware test build with transport stubs, and hardware-in-loop scripts for I2C/UART stress tests during active audio playback.
