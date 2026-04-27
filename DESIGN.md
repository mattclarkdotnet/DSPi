# DSPi Design

This is the root design reference required by `AGENTS.md`. The detailed firmware architecture currently lives in `Documentation/current_architecture.md`; this file records the top-level design decisions that should stay stable across feature work.

## Architecture References

- `README.md` documents product goals and user-visible capabilities.
- `Documentation/current_architecture.md` documents the firmware architecture and command reference.
- `Documentation/Features/` contains feature-specific design notes and specifications.
- `Documentation/Features/control_interface_abstraction_options.md` records the current control-interface abstraction options under maintainer review.

## Current Design Decisions

- DSPi is a USB Audio Class firmware with real-time DSP processing and S/PDIF, I2S, and PDM output support.
- The existing USB vendor command surface is the source of truth for control commands.
- Long or disruptive operations are accepted from the control interface and completed through main-loop deferred work where needed.
- Audio packet processing is decoupled from USB IRQ context through a ring buffer so the main loop owns the full DSP pipeline.
- Flash writes and output topology changes must be bracketed with mute, pipeline reset, and feedback reset handling to avoid audible artifacts.
- Runtime control state is stored once in the live DSP globals and persisted through the preset/flash layer; derived values such as coefficients and linear gains are recalculated from source parameters.

## Control Interface Direction

Future I2C and UART control interfaces should preserve USB command semantics. Non-USB transports may add link framing and chunking, but command IDs, payloads, response bytes, and deferred-operation behavior should remain aligned with USB unless the roadmap explicitly changes that contract.

The first planning deliverable for this direction is an options document for maintainer feedback. Implementation should not start until the developer selects an option and promotes a new implementation plan.
