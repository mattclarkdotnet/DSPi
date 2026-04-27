# Testing Strategy

## Current roadmap item

The current roadmap item is documentation and design analysis for abstracting the control interface. Verification is therefore review-based rather than firmware-execution-based: the deliverable should accurately describe current USB command behavior, identify reuse points, and capture risks before implementation starts.

## Testing priorities

- Preserve USB behavior and host compatibility.
- Verify that future I2C and UART transports use the same command IDs, payload structs, response bytes, and deferred-operation semantics unless a later roadmap item explicitly changes them.
- Prioritize behavioral tests around command effects rather than implementation-specific handler structure.
- Exercise audio playback continuity when future implementations touch flash writes, preset load/save/delete, output type switching, and bulk SET operations.

## Research validation

For this options phase, validation means cross-checking the documentation against:

- `firmware/DSPi/config.h` for command IDs and wire packet structs.
- `firmware/DSPi/usb_audio.c` for current USB request dispatch behavior.
- `firmware/DSPi/main.c` for deferred command handling and pipeline reset behavior.
- `firmware/DSPi/bulk_params.h` and `firmware/DSPi/bulk_params.c` for bulk transfer layout and apply/collect behavior.

## Future application testing

Future implementation work should add tests or hardware-in-loop checks for:

- USB command parity before and after any shared executor work.
- I2C single-command reads/writes, repeated reads, busy handling, and bulk response chunking.
- UART frame parsing, chunked response transmission, malformed frame recovery, and bulk transfer integrity.
- Deferred command acceptance and completion behavior while audio is streaming.
- Build-time transport configuration, including disabled transports with priority `-1`.

## Promotion expectations

The options document can be promoted for maintainer review when documentation structure is complete and no firmware source behavior has changed. Implementation should not be promoted until maintainers choose an option and the developer approves a new plan with concrete test scenarios.
