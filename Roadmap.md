These are some areas that need some attention and improvement.

## Extensions

There is a backlog of extensions that need to be merged.  Relevant PRs are tagged with the [`extension` label](../pulls?q=is%3Apr+is%3Aopen+label%3Aextension). See [Extension Roadmap](Extension-Roadmap) for the full details.

## Testing & Infrastructure

The tests that are run in CI take up significant time, and are quite inefficient: tests are run for multiple versions of CMake, with little benefit. This should transition to a test CI workflow that is quicker and ideally does not depend on `ctest` from CMake.  Updating `riscv-arch-tests` will bring in a much larger number of tests, which makes addressing this a priority.

## Benchmarking workflow

It would be good to add a benchmarking workflow that runs either per-commit, or weekly, to track performance regressions.  This could build on https://github.com/riscv/sail-riscv/pull/1674 or start afresh.

## Documentation 

There needs to be some discussion around how the Sail model is integrated into the specification.  The upstream specification is considering the use of UDB to generate a page per-instruction section, where the Sail instruction semantics could be integrated.  Could the Sail instruction encoding diagrams also be integrated that way?  What about CSR encodings?  Addressing this would involve strategizing with UDB to figure out the best way and avoid duplicated effort.

## Improving GDB support

The GDB interface does not currently support vector registers and CSRs.   When the Sdext extension is integrated, how would it integrate with the GDB interface? The GDB support also does not have any unit tests; it would be good to fix this.

## Integrating the RVVTS vector test suite

The RVVTS test suite seems quite valuable but has not been integrated.  See https://github.com/riscv/sail-riscv/issues/1800

## Factoring out non-hart components into separate Sail projects

The CLINT interrupt controller and HTIF device are currently part of the hart in the generated model.  They need to be factored out in a way that makes it easier to integrate other controllers such as the IMSIC and APLIC from the AIA specification, and interact well with components such as the IOMMU and custom devices such as a UART.

## Integrating the RISC-V litmus tests

The litmus tests are not being run against the model, which has resulted in some things breaking (e.g. https://github.com/riscv/sail-riscv/issues/1761).  These tests should be run in CI.

## Verification Interface

Currently the only programmatic verification interface is RVFI-DII, but it only works over TCP and is quite limited. The goal is to expose a library interface, and a machine readable execution log.

* ~~Add callbacks for state change events. [#494](../issues/494)~~
  * Add C++ library interface for instantiating the model, stepping it, and retreiving state change events.
  * Add support for logging state changes to a machine readable (e.g. Protobuf) file. [#545](../issues/545)
  * Add DPI compatible interface for RVVI Trace data.
  * Add RVVI API support for lockstep execution.