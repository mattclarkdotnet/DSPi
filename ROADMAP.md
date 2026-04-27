# Roadmap

## Now

- Review the entire codebase and come up with options to abstract the control interface (currently strictly done through USB vendor commands, and documented at [Documentation/Features/user_presets_spec.md]), so that I2C and UART control interfaces can be implemented with minimal code duplication.  The existing USB command structure must remain unchanged, and be treated as the source of truth.  To avoid disruptions to audio playback all commands must be interrupt driven and non-blocking.
 
## Later

## Completed
