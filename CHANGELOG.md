# Changelog

All notable changes to this project will be documented in this file.

## [0.5.1] - 2027-01-02

### Fixed
- `zircon_get_version` returned 0.4.0 (`0x000400`) in release 0.5.0. The packed number now comes from the version text that `zircon version` prints, so the two cannot differ again.
- Stepping back over a store, a branch or a fence could undo an edit made with `zircon_set_reg` after the step: these instructions have no result register, but the immediate bits in its place were taken for one (`sw x0, 10(x0)` reset `a0`).

### Changed
- `zircon.wasm` rebuilt (26,402 bytes).

## [0.5.0] - 2026-12-24

### Fixed
- `.align`, `.p2align` and `.balign` padded code with zero words, which are illegal instructions: a program that ran through the padding faulted. Code is now padded with `nop` (zeros only up to the next word boundary); data sections (`.data`, or `.section` with a name outside `.text*`) keep zeros.
- Numbers with a leading zero were read as decimal (`li a0, 010` gave 10). They are octal, as in GNU as and LLVM, and `08` is an error.
- `zircon asm x.s -o x.s` replaced the source with the binary image. The assembler refuses `.s` outputs and any output that is the source file through a link.
- `zircon_set_pc` before `zircon_init` was reset to 0 by the first `zircon_step`.
- A closed output pipe (`zircon run --trace | head -1`) printed a Zig stack trace; it is now one message and exit status 2.

### Added
- `--reg` accepts `fp` and negative values.

### Changed
- `zircon.wasm` rebuilt (26,395 bytes).

## [0.4.0] - 2026-12-22

### Changed
- Faster stepping: a step's history entry stores the old value of the one register the instruction writes (`Snapshot.rd`, `Snapshot.old_rd`) instead of the whole register file, and is written straight into the ring once the instruction is known to retire instead of being built on the stack and copied. Results, cycle counts and statistics are identical. Load/add/store/mul/branch loop on an Apple M-series laptop: `wasm32` ReleaseSmall in Node 16.3 -> 25.2 M instructions/s; native ReleaseFast about 31 -> 41 M/s (median of 7 interleaved runs on a busy machine). The WASM module shrank from 26,072 to 26,017 bytes.
- Step back undoes what instructions changed. A register edited with `zircon_set_reg` (or `CPU.writeReg`) between steps now keeps its edited value when stepping back past it, the same as RAM edited with `zircon_load_byte` always did; before, the whole register file from the step's start was restored. `CPU.saveSnapshot` still records and restores the whole register file (`Snapshot.full_regs`).

### Added
- Randomized step-back test over 40 random instruction streams (loads, stores, faults, ecall/ebreak) that checks the full machine state, RAM included, at every step back; and a test for `saveSnapshot`.

## [0.3.0] - 2026-11-27

### Added
- PC hardware breakpoint table (up to 16 breakpoints) in `CPU` (`addBreakpoint`, `removeBreakpoint`, `clearBreakpoints`, `hasBreakpoint`, `hit_breakpoint`) integrated into `CPU.run()`.
- CLI debugging options on `zircon run`: `--break ADDR` (repeatable, exits with status `4` / `"status":"breakpoint"`) and `--reg NAME=VALUE` (supports `x0..x31` and RISC-V ABI register names such as `a0`, `t0`, `sp`, `ra`).
- Five new freestanding WebAssembly exports (`zircon_set_reg`, `zircon_add_breakpoint`, `zircon_remove_breakpoint`, `zircon_clear_breakpoints`, `zircon_hit_breakpoint`) while preserving 100% ABI compatibility with all 22 v0.1.0/v0.2.0 exports.

## [0.2.0] - 2026-11-20

### Added
- RV32M multiply/divide extension (MUL, MULH, MULHSU, MULHU, DIV, DIVU, REM, REMU) with the specification's division-by-zero and signed-overflow results, checked by a differential test against 128-bit reference arithmetic.
- Read-only Zicntr counters (cycle, time, instret and their high halves) through CSRRS/CSRRC/CSRRSI/CSRRCI; FENCE, FENCE.TSO and FENCE.I retire as no-ops.
- Five-stage in-order pipeline timing model: load-use interlock, branch/JALR flushes (2 cycles) and JAL flushes (1 cycle), with counters for stalls, flush cycles, forwarded operands, branches, jumps, loads, stores and mul/div operations.
- Shared instruction table (`src/isa.zig`) used by the emulator, a new allocation-free disassembler and a new three-pass assembler with labels, data directives and common pseudo-instructions.
- Command-line interface: `zircon run` (with `--json`, `--trace`, `--max-steps`, `--base`), `zircon asm`, `zircon disasm` (with `--json`) and `zircon version`.
- WebAssembly exports: `zircon_get_version`, `zircon_get_trap_code`, `zircon_get_trap_value`, `zircon_get_stat`, `zircon_run`, `zircon_get_text_ptr`, `zircon_get_text_capacity`, `zircon_disasm`, `zircon_assemble`. All 0.1.0 exports keep their names and signatures.
- `zig build wasm-smoke`, a Node.js test that instantiates the built module with an empty import object and exercises every export; it also runs in CI.
- `examples/sort.s`.

### Changed
- Stepping backward now restores the bytes overwritten by a store, plus the pipeline state and statistics, instead of only registers and the PC.
- `cycles` now counts pipeline cycles (instructions retired plus stall and flush cycles) rather than equalling the instruction count.
- Faults (illegal instruction, access fault, misaligned fetch) halt the machine with a trap code and value and leave all architectural state untouched; previously `zircon_step` returned -1 without halting, so a run loop could spin forever. Stepping back from a fault clears it.
- Reserved encodings that 0.1.0 executed as something else (for example SLLI with a non-zero funct7, JALR with funct3 != 0, unknown SYSTEM instructions) now raise an illegal-instruction trap; jumps and taken branches to targets that are not 4-byte aligned raise a misaligned-fetch trap.
- The demo output of `zircon` with no arguments now goes to standard output.
- The WebAssembly artifact grows from 3.1 KB to about 25 KB.

### Fixed
- Memory bounds checks could overflow for addresses near 4 GiB on 32-bit targets such as wasm32, letting a hostile program read or write outside the emulated RAM.
- The last word of RAM (address 0xFFFC) could not be executed.
- Calling `zircon_reset` or `zircon_load_byte` before `zircon_init` let the first `zircon_step` wipe the loaded program.

## 0.1.0 - 2026-11-08

### Added
- Initial release of Zircon freestanding RISC-V (RV32I) micro-emulator and pipeline stepper.
- Freestanding WebAssembly compilation target yielding a 3.1 KB binary without libc imports.
- Reversible execution snapshot ring buffer supporting bidirectional scrubbing.
- Full base integer instruction set (R, I, S, B, U, J types and ECALL/EBREAK traps).
