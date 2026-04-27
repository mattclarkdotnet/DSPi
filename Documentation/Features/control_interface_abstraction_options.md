# Control Interface Abstraction Options

## Purpose

This document captures maintainers' options for adding I2C and UART control interfaces to DSPi while preserving the existing USB vendor command surface. It is an options document, not an implementation plan.

The active roadmap item is to review the codebase and identify ways to abstract control so that I2C and UART can be implemented with minimal duplicated behavior. The existing USB command structure remains the source of truth and the current USB implementation must keep its behavior.

## Constraints

- Do not change the USB command IDs, USB payload formats, USB response payloads, or current USB host expectations.
- Do not require USB hosts to adopt a new protocol.
- Design for both I2C and UART, even if implementation ordering is decided later.
- Configure non-USB control transports at build time. The expected use case is a separate controller MCU, not a runtime user-selectable console.
- Support bulk operations (`REQ_GET_ALL_PARAMS` / `REQ_SET_ALL_PARAMS`) on I2C and UART.
- Match current USB command semantics, including fire-and-forget "accepted" responses for deferred commands.
- Avoid command queues and broad locking. Multiple live control transports are not the common case.
- Document current USB semantic issues as future work rather than solving them in this roadmap item.

## Current Control Shape

The command IDs live in `firmware/DSPi/config.h` and cover several groups:

- Legacy DSP parameters (`0x42`-`0x57`)
- Loudness and crossfeed (`0x58`-`0x67`)
- Matrix, output, pin, platform, and clip commands (`0x70`-`0x83`)
- Presets and channel names (`0x90`-`0x9C`)
- Bulk state transfer (`0xA0`-`0xA1`)
- Buffer and USB error diagnostics (`0xB0`-`0xB3`)
- Volume leveller (`0xB4`-`0xBF`)
- I2S / MCK configuration (`0xC0`-`0xC9`)
- Per-channel preamp and master volume (`0xD0`-`0xD7`)
- Bootloader entry (`0xF0`)

The current USB handler has two important layers mixed together in `firmware/DSPi/usb_audio.c`:

- USB transport mechanics: EP0 setup packets, control IN/OUT transfers, stream transfers for `WireBulkParams`, and response writes.
- Command semantics: parsing `bRequest`, `wValue`, payload bytes, applying live state, setting pending flags, and returning response bytes.

Long or disruptive operations are already partly non-blocking at the USB handler boundary. Flash writes, preset save/load/delete, factory reset, output type changes, and bulk SET are accepted from USB and completed later in the main loop. The main loop owns the pipeline reset, Core 1 synchronization, flash mute windows, and output type switching.

The existing code therefore has useful pieces to reuse:

- Request IDs and packet structs in `config.h`
- `WireBulkParams`, `bulk_params_collect()`, and `bulk_params_apply()`
- Preset and flash APIs in `flash_storage.c`
- Main-loop pending flags for disruptive operations
- Existing audio ring and pipeline reset patterns

It also has behavior that should be treated as compatibility behavior for now:

- Some invalid SET payloads are ignored rather than reported.
- Several action commands return "accepted" before completion.
- Some pending flags are last-writer-wins for repeated same-command SETs.
- Documentation still contains older bulk-size wording in places, while the current `WireBulkParams` struct is the authoritative size.

## Shared Transport Model

All options should use an explicit control transaction state machine for non-USB transports:

```mermaid
stateDiagram-v2
    [*] --> Disabled
    Disabled --> Idle: build-time priority >= 0
    Idle --> Receiving: request bytes arrive by IRQ
    Receiving --> Accepted: complete frame parsed
    Accepted --> Executing: main loop claims transaction
    Executing --> ResponseReady: response buffer filled
    ResponseReady --> Draining: controller reads or UART TX starts
    Draining --> Idle: response consumed
    Receiving --> Error: malformed frame
    Executing --> Error: command cannot be accepted
    Error --> Idle: error drained
```

The state machine avoids queues: each enabled non-USB transport has at most one in-flight logical command. Transport ISRs should only move bytes into or out of fixed buffers and publish state with memory barriers. Command execution should happen in the main loop so transport activity does not block audio processing or flash-sensitive paths.

Build-time controls can follow this shape:

```c
#define DSPI_CONTROL_I2C_PRIORITY   (-1)
#define DSPI_CONTROL_UART_PRIORITY  (-1)
#define DSPI_CONTROL_I2C_INSTANCE   0
#define DSPI_CONTROL_I2C_ADDR       0x2A
#define DSPI_CONTROL_I2C_SDA_PIN    4
#define DSPI_CONTROL_I2C_SCL_PIN    5
#define DSPI_CONTROL_I2C_BAUD       400000
#define DSPI_CONTROL_UART_INSTANCE  0
#define DSPI_CONTROL_UART_TX_PIN    12
#define DSPI_CONTROL_UART_RX_PIN    13
#define DSPI_CONTROL_UART_BAUD      1000000
```

A priority of `-1` means the transport is not built. If more than one non-USB transport is built, the main loop can prefer the highest-priority ready transaction and leave lower-priority transports in `Accepted` or `Busy` state until the current command completes. USB remains the existing implementation path.

## Option A: USB-Alike Framing

This is the strict 1:1 option. I2C and UART carry a logical USB vendor request:

- Direction: IN or OUT
- `bRequest`
- `wValue`
- `wLength`
- Payload bytes for OUT commands
- Response bytes for IN commands

The non-USB frame is only a transport wrapper. Command IDs, `wValue` packing, payload structs, little-endian floats, response lengths, and accepted/error behavior match USB as closely as possible.

Bulk transfers stay one logical command. I2C exposes the response through repeated controller reads of the prepared response buffer. UART transmits response chunks until the logical response is complete.

**Fit**

- Best match for the roadmap's "USB is source of truth" requirement.
- Easiest for host/control software to share one command library across USB, I2C, and UART.
- Preserves current quirks intentionally, which reduces behavioral surprises.

**Cost**

- Needs careful framing around I2C read timing. A controller MCU may need to write a request, poll/read a status byte, then read response chunks when ready.
- UART needs length, sequence, and error framing around a byte stream even though command semantics are USB-alike.
- If implemented without touching the current USB handler, a separate non-USB executor must duplicate or mirror the USB switch behavior.

**Risks**

- Exact compatibility can preserve current weak spots, such as silent ignores for malformed SET payloads.
- A strict `wLength` model is awkward for I2C because slave transmit length is controller-driven.

**When To Choose**

Choose this if maintainers value protocol parity and simple host-side reuse more than internal elegance. This is the safest first public contract.

## Option B: USB IDs With Transport-Native Transactions

This option keeps USB command IDs and payload structs, but gives I2C and UART their own transaction envelope:

- Request ID is still `REQ_*`.
- Parameters still use existing USB payload structs and `wValue` packing where applicable.
- The transport envelope adds sequence, payload length, chunk index, total length, and a small transport status.
- The command result bytes remain the USB result bytes.

This is not byte-for-byte USB framing, but it is still command-for-command compatible.

**Fit**

- Keeps the USB command namespace as source of truth.
- Gives I2C and UART better chunking, retry, and response-ready behavior.
- Makes bulk operations more natural without changing `WireBulkParams`.

**Cost**

- Host/control software needs a small transport adapter instead of directly replaying USB requests.
- Maintainers must define and document transport statuses separately from command responses.

**Risks**

- The extra envelope can blur which errors are transport errors and which are USB-command-compatible responses.
- If the envelope is too expressive, it can become a second protocol instead of a transport wrapper.

**When To Choose**

Choose this if maintainers want USB-compatible command semantics but a cleaner link layer for MCU-to-MCU control.

## Option C: Shared Command Executor, USB Left As-Is

This option introduces a new `control_executor` module used only by future I2C/UART transports at first. The executor mirrors the current USB command behavior through normal C inputs and outputs:

```c
typedef struct {
    uint8_t request;
    uint8_t direction;
    uint16_t value;
    uint16_t length;
    const uint8_t *payload;
} ControlRequest;

typedef struct {
    uint8_t *payload;
    uint16_t length;
    uint8_t transport_status;
} ControlResponse;
```

The current USB handler is not changed. Non-USB transports call the executor from the main loop. The executor uses the same globals, packet structs, `bulk_params_collect()`, `bulk_params_apply()`, flash APIs, and pending flags as USB.

**Fit**

- Respects the "do not change USB implementation" constraint.
- Gives I2C and UART one shared semantic implementation.
- Creates a later migration path where USB can be switched to the executor only after parity tests prove behavior.

**Cost**

- Initial implementation will copy a meaningful amount of logic from `usb_audio.c`.
- Until USB is migrated in a future roadmap item, there are two semantic implementations to keep in sync.

**Risks**

- Drift between USB and non-USB behavior is the main risk.
- Parity tests become mandatory before adding many new commands.

**When To Choose**

Choose this as a conservative implementation path if maintainers insist that current USB code remain untouched in the first pass, but still want I2C and UART to share logic with each other.

## Option D: Command Manifest And Generated Non-USB Dispatcher

This option adds a machine-readable manifest for command metadata:

- Request ID
- Direction
- `wValue` layout
- Expected payload length
- Expected response length
- Whether execution is immediate or deferred
- Whether it can touch flash, output topology, or Core 1 state
- Whether invalid inputs stall, return status, or are ignored

The manifest generates non-USB dispatch tables and conformance checks. USB remains manually implemented and unchanged.

**Fit**

- Makes the large command surface reviewable.
- Helps maintainers spot undocumented behavior and doc drift.
- Can generate parity tests for USB versus non-USB behavior where the code is host-testable.

**Cost**

- More upfront documentation work.
- Generation tooling must not become the main design goal.
- The manifest can only describe behavior; C handler code still needs to implement it.

**Risks**

- If the manifest gets out of sync with USB, it creates false confidence.
- Some existing USB behavior is callback-oriented and awkward to describe declaratively.

**When To Choose**

Choose this as an add-on to Option A, B, or C if maintainers want a maintainable long-term command contract.

## Option E: Bulk-First Control

This option treats `REQ_GET_ALL_PARAMS` and `REQ_SET_ALL_PARAMS` as the preferred non-USB control path. Individual commands remain supported, but the controller MCU is encouraged to read the full state, modify it locally, and write it back as one logical operation.

**Fit**

- Reuses the existing `WireBulkParams` collect/apply code.
- Reduces command count for common controller MCU synchronization.
- Makes UART chunking and I2C repeated reads part of one well-known path.

**Cost**

- Heavyweight for small changes such as volume or mute.
- `REQ_SET_ALL_PARAMS` is disruptive and deferred, so the controller still needs a completion strategy.
- Does not remove the need to support individual commands for full parity.

**Risks**

- More frequent full-state writes may increase the chance of user-visible changes if the external controller has stale state.
- Bugs in one bulk payload can affect many parameters at once.

**When To Choose**

Choose this as a usage recommendation, not as the only abstraction. It pairs best with Option A or B.

## Comparison

| Option | USB behavior | I2C/UART parity | Code duplication | Bulk support | Maintainer risk |
|--------|--------------|-----------------|------------------|--------------|-----------------|
| A. USB-alike framing | Unchanged | Highest | Medium to high unless paired with C | Yes | Low protocol risk, medium implementation risk |
| B. USB IDs with native envelope | Unchanged | High | Medium | Yes | Medium protocol risk |
| C. Shared executor for non-USB | Unchanged | High if tested | Low between I2C/UART, medium versus USB | Yes | Medium drift risk |
| D. Manifest/generated dispatcher | Unchanged | Depends on paired option | Low for metadata, handler code still needed | Yes | Medium tooling risk |
| E. Bulk-first usage | Unchanged | Partial by itself | Low for bulk paths | Strong | Not sufficient alone |

## Recommended Direction

The lowest-risk maintainable direction is a combination:

1. Adopt Option A as the compatibility contract: non-USB transports carry USB-alike logical commands.
2. Implement Option B's chunking details inside the transport layer where needed, especially for UART and I2C bulk reads.
3. Use Option C for implementation: add a non-USB shared executor for I2C/UART first, leaving USB untouched.
4. Add a small Option D manifest later to document command metadata and drive parity tests.
5. Treat Option E as controller MCU guidance: use bulk transfer for full-state synchronization, individual commands for low-latency parameter changes.

This direction preserves the USB implementation, gives maintainers a 1:1 semantic contract to review, and avoids building queues or broad locks before there is evidence they are needed.

## Future Roadmap Items

These issues should be explicit follow-up work rather than solved during the first abstraction pass:

- Define whether USB should eventually call the same executor as I2C/UART.
- Replace silent invalid SET ignores with explicit status semantics, if host compatibility allows it.
- Add a command completion/status query for deferred operations.
- Decide whether transport priority should ever arbitrate against active USB, which would require touching the USB path.
- Add hardware-in-loop tests for I2C and UART timing under active audio playback.
- Reconcile old documentation wording for bulk payload size with the current `WireBulkParams` definition.
