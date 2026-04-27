# Control Interface Scenarios

## Scenario: Maintainer Reviews Abstraction Options

GIVEN the roadmap calls for I2C and UART control with USB as the source of truth  
WHEN the maintainer reads `Documentation/Features/control_interface_abstraction_options.md`  
THEN they can compare multiple options, including one strict USB-alike option, without needing to inspect firmware source first.

## Scenario: USB Behavior Remains Stable

GIVEN existing users rely on the USB vendor command interface  
WHEN a future control abstraction is implemented  
THEN USB command IDs, payloads, responses, and accepted/deferred behavior remain compatible unless a later roadmap item explicitly changes them.

## Scenario: Non-USB Transports Are Build-Time Features

GIVEN a product build may not need I2C or UART control  
WHEN transport priorities are configured at build time  
THEN a priority of `-1` disables that transport, and enabled transports use explicit build-time pins, speed, and instance settings.

## Scenario: Bulk State Transfer Works Off USB

GIVEN a controller MCU needs the full DSP state  
WHEN it requests `REQ_GET_ALL_PARAMS` over I2C or UART  
THEN the firmware treats the bytes as one logical response even if the transport returns them in chunks.

## Scenario: Deferred Commands Match USB Semantics

GIVEN a command such as preset save, preset load, factory reset, output type change, or bulk SET cannot complete safely in interrupt context  
WHEN the command arrives over I2C or UART  
THEN the transport returns the same accepted-style result as USB and the main loop completes the operation through the established deferred path.

## Scenario: Malformed Transport Frames Do Not Change DSP State

GIVEN a controller sends an incomplete or malformed I2C/UART frame  
WHEN the transport parser rejects the frame  
THEN no command handler mutates live DSP state, and the transport returns or exposes a transport-level error.
