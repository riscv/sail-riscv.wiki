## Overview

This page is meant to track progress, TODOs, and issues for the Hypervisor extensions implementation. The goal is to coordinate the work for adding Hypervisor support to the Sail RISC-V Model and to provide contributors a clear overview of ongoing progress, open tasks, and known issues.

## Reference Implementation 

A full implementation and continuously updated, (though not yet officially merged) implementation of the Hypervisor specification is available at https://github.com/nadime15/sail-riscv/tree/hypervisor. This version is open for testing and review, with the goal of gradually merging it piecewise into the master branch.

## Extensions that interact with the Hypervisor extension

Due to the complexity and intrusive nature of the hypervisor extension, many extensions interact with the hypervisor extension in one way or another and need to be reviewed. In particular, beyond adding the hypervisor-only components, extensions may need to:

1. be slightly modified to handle additional complexity and functionality (e.g. Smstateen, Sdext, etc.) , or

2. remain unmodified, with the hypervisor instead adding control mechanisms that allow or restrict access (e.g. Vector and Floating-Point).

The following tables list the extensions that need to be reviewed.

#### Unprivileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| F | | | | 
| V | | | |
| Zicbom | | |
| Zicboz | | |
| Zicfilp | | |
| Zicfiss | | |

#### Privileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Smstateen/Ssstateen | | | |
| Smcsrind/Sscsrind | | | |
| Smcdeleg/Ssccfg | | | |
| Smctr | | | | 
| Svinval | | |
| Svrsw60t59b | | |
| Sstc | | | |
| Ssdbltrp | | | 
| Ssnpm/Smnpm | | |
| Smcntrpmf | | |
| Svadu | | |
| Sscofpmf | | |
| Shlcofideleg | | 

#### Debug

| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sdext | | | |
| Sdtrig | | | | 


#### Advanced Interrupt Architecture
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Smaia/Ssaia | | | | 

## Status overview for the Hypervisor components

Besides revising existing extensions, the Hypervisor extension introduces a significant amount of new code that needs to be implemented. This includes granular CSR access handling, two-stage address translation, virtualization of exceptions and timers, support for new instructions, and more.

A draft PR for the Hypervisor extension has already been opened by [defermelowie](https://github.com/defermelowie). It can serve as a starting point for follow-up PRs, whether contributors want to extract smaller pieces or build on top of the existing work: https://github.com/riscv/sail-riscv/pull/612 (see also the Reference Implementation section above for a more complete, continuously updated version). 

The tables below list tasks with their current status, TODOs, and known issues for contributors to reference. 

> **Note:** The table is a work in progress and will continue to evolve. It is not yet complete and will be expanded as additional tasks, TODOs, and issues are identified. 

### Tasks

| Title | Status |  Developer | PR | Begin | End |
| :--------- | :--------: | :---------------------- | :------: | :-------: | :-------: | 
| Add Hypervisor Extension | Draft PR | [trdthg](https://github.com/trdthg) | [1419](https://github.com/riscv/sail-riscv/pull/1419) | 2025-12 | - |
| Add Hypervisor CSR and virtual Supervisor CSR handling | PR in Review | [trdthg](https://github.com/trdthg) | [1110](https://github.com/riscv/sail-riscv/pull/1110) | 2025-06 | - |
| Add H_ext trap_handler support | PR in Review | [KotorinMinami](https://github.com/KotorinMinami) | [1290](https://github.com/riscv/sail-riscv/pull/1290) | 2025-09 | - | 
| add except context for H extension | PR in Review | [KotorinMinami](https://github.com/KotorinMinami) | [1451](https://github.com/riscv/sail-riscv/pull/1451) | 2025-12 | - | 
| Add Hypervisor exception causes | Merged | [nadime15](https://github.com/nadime15) | [1480](https://github.com/riscv/sail-riscv/pull/1480) | 2026-01 | 2026-01 | 
| Add Hypervisor interrupt causes | Merged | [nadime15](https://github.com/nadime15) | [1481](https://github.com/riscv/sail-riscv/pull/1481) | 2026-01 | 2026-01 |
| Add hypervisor helper to check if privilege level is virtual mode | Merged | [nadime15](https://github.com/nadime15) | [1482](https://github.com/riscv/sail-riscv/pull/1482) | 2026-01 | 2026-01 |
| Fix CSR privilege check for hypervisor mode | Merged | [pmundkur](https://github.com/pmundkur) | [1504](https://github.com/riscv/sail-riscv/pull/1504) | 2026-01 | 2026-01 |
| Add Hypervisor 2-Stage Address Translation | Draft PR | [nadime15](https://github.com/nadime15) | [1513](https://github.com/riscv/sail-riscv/pull/1513) | 2026-01 | - |
| Add Hypervisor Instructions | Draft PR | [nadime15](https://github.com/nadime15) | [1545](https://github.com/riscv/sail-riscv/pull/1545) | 2026-02 | - |
| Add Hypervisor Virtual Instruction Exception Handling for CSR Accesses | Merged | [nadime15](https://github.com/nadime15) | [1624](https://github.com/riscv/sail-riscv/pull/1624) | 2026-03 | 2026-04 |

### TODOs

| Title | Note |
| :--------- | :-----------: |
| Adapt system instructions (ECALL, SRET, WFI, SFENCE_VMA) | See base_insts.sail |
| Handle hart reset appropriately (set hgatp.MODE and vsatp.MODE to 0) | |

### Open issues

| Title | Developer | Issue |
| :--------- | :------: | :------: |
| |  |  |