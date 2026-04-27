# Plan

## Roadmap alignment

- This plan supports the single `Now` roadmap item by producing maintainer-reviewable options for abstracting the USB-sourced control interface toward I2C and UART support.

## Objective

- Document control-interface abstraction options, constraints, risks, and recommended next steps without changing firmware behavior.

## Assumptions

- The existing USB command structure remains the source of truth.
- The current USB implementation must not be changed during this options phase.
- I2C and UART support should be designed together, with implementation order decided later.
- Non-USB transports are configured at build time and can be disabled with priority `-1`.
- Bulk operations must be supported as one logical command even when transport framing chunks the bytes.
- Current USB semantics, including deferred accepted responses and weak error reporting, are preserved for now.

## Scenario mapping

- Scenario: Maintainers can review multiple viable abstraction options before implementation.
- Scenario: Maintainers can identify the strict 1:1 USB-alike option.
- Scenario: Maintainers can see how I2C and UART bulk transfers would work without changing USB.
- Scenario: Future implementation work has testing and documentation expectations recorded.

## Exit criteria

- A control-interface abstraction options document exists under `Documentation/Features/`.
- Root `DESIGN.md` exists and points to the current architecture and control-interface direction.
- Root `TESTING.md` describes the testing strategy for this planning phase and future implementation work.
- `tests/TESTS.md` and `tests/SCENARIOS.md` exist with initial coverage/scenario expectations.
- No firmware source behavior is changed.

## Promotion rule

- Promote this roadmap item only after maintainers select an abstraction direction and the developer replaces this plan with an implementation plan for the selected option.
