# riscv-baremetal-framework

> 🚧 **In development.** The checklist below shows what is built so far.

A bare-metal (no-OS) boot and test framework for a 64-bit RISC-V `virt` SoC on QEMU, written in C and RISC-V assembly. It's the kind of infrastructure used to run hardware tests directly on an SoC before any OS exists.

## Scope
- **Boot:** machine-mode reset/startup code in assembly (stack setup, `.bss` zeroing, `mtvec` trap vector) and a custom linker script
- **Drivers:** 16550 UART, CLINT timer, PLIC interrupt controller (priority, enable, claim/complete)
- **Traps:** a handler that decodes `mcause` to separate synchronous exceptions from interrupts
- **Test framework:** self-registering tests, pass/fail exit codes through QEMU's `sifive_test` device, and GitHub Actions CI that runs the full suite on every commit
- **Stretch:** Sv39 paging, plus page-fault tests

## Roadmap
- [ ] Toolchain + QEMU smoke test (`riscv64-unknown-elf-gcc`, `qemu-system-riscv64 -machine virt`)
- [ ] `start.S` + `link.ld`: boot to `main()` and print over UART
- [ ] 16550 UART driver (polled TX/RX)
- [ ] Trap handler with `mcause` decoding; illegal-instruction and ecall tests
- [ ] CLINT timer driver + timer-interrupt test
- [ ] PLIC driver (priority / enable / claim / complete) + UART RX interrupt test
- [ ] Self-registering test framework, exit through `sifive_test`
- [ ] `make test` + GitHub Actions CI
- [ ] README: boot-flow and memory-map diagrams, test results
- [ ] Stretch: Sv39 page tables + page-fault test

## Build (planned)
```sh
make          # build kernel.elf
make run      # boot on qemu-system-riscv64 -machine virt -nographic
make test     # run all tests, non-zero exit on failure
```
