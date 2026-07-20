# The SM8521 CPU

The Game.com runs on a **Sharp SM8521**, an 8-bit single-chip microcontroller that
integrates the CPU core (Sharp's "SM85CPU"), an LCD controller, a DMA blitter, timers,
a sound generator, and I/O ports. There is very little public documentation for the CPU
itself; the instruction set below was reconstructed from the datasheet's instruction
summary plus reverse-engineering.

## Core model

- **8-bit data, 16-bit address space** (64 KB).
- **Clock: 4.9152 MHz nominal** (a 9.8304 MHz crystal divided by two), supported by timing
  loops in the official development kit. **But**: real-console boot recordings pace the whole
  machine almost exactly **4/3 faster** than a cycle model anchored to those loops — either
  the console drives the part past its rated 5 MHz, or the opcodes the SDK loops don't cover
  are collectively cheaper than the reconstructed counts. Tigerbyte therefore defaults to a
  **calibrated effective clock of 6.30 MHz**, which reproduces a real console's boot-jingle
  tempo exactly (verified by ear and by span measurement against two independent recordings);
  a core option offers fine steps around it plus the nominal and 5.5296 MHz values for
  measurement work. Settling which explanation is true needs instruction-level measurements
  on real hardware.
- **67 instructions** across the full 256-byte opcode space, with **23 addressing modes**.
  Instructions are variable length (1–4 bytes), so getting each opcode's length exactly
  right is essential.

## Registers

The register file lives in low memory and is **banked**: the working registers `r0`–`r15`
are a window into an internal register RAM, and the window's base is `PS0 & 0xF8`. This
means changing `PS0` swaps the entire register context, and ordinary RAM writes to the
low addresses alias the registers.

| Register | Purpose |
|---|---|
| `PC` | 16-bit program counter |
| `SP` (`SPH`/`SPL`) | stack pointer; 8- or 16-bit per a `SYS` bit |
| `PS0` | selects the register bank / interrupt priority |
| `PS1` | flags: **C Z S V D H B I** (carry, zero, sign, overflow, decimal, half-carry, ?, interrupt-enable) |
| `R0`–`R15` | general registers (also addressable as 8 pairs `RR0`…`RR14`) |
| `IE0/IE1`, `IR0/IR1` | interrupt enable / request |
| `P0`–`P3` | I/O ports (buttons, touch scan, cartridge slot select) |
| `MMU0`–`MMU4` | memory bank registers (see [[Memory & the MMU|Memory-and-the-MMU]]) |

Two operand notations matter: lowercase `r`/`rr` are **bank-relative** (resolved through
`PS0`), while uppercase `R`/`RR` are **absolute** register-file addresses.

## Instruction set

Arithmetic (`ADD/ADC/SUB/SBC/CMP/MULT/DIV/DA/INC/DEC` and 16-bit `…W` forms), logic
(`AND/OR/XOR/COM/NEG`), shifts/rotates (`RR/RL/RRC/RLC/SRL/SRA/SLL/SWAP`), bit operations
(`BSET/BCLR/BTST/BBC/BBS/BMOV/BCMP/BAND/BOR/BXOR`), moves (`MOV/MOVW/MOVM`), and control
flow (`BR`/`JMP`/`CALL`/`CALS`/`RET`/`IRET`/`DBNZ`) with 16 condition codes.

### Notes & gotchas

- **`CLR` and `SWAP` affect no flags** — easy to get wrong if you reuse a flag-setting
  helper for them.
- **`MULT`** uses the *odd* byte of the destination register pair as the multiplicand.
- **`DIV`** stores the quotient in the dividend pair and the remainder in the high byte of
  the divisor pair; division by zero sets the overflow flag.
- Two opcodes (`0x5A`/`0x5B`) have indexed sub-modes that some references implement
  incompletely.
- The 8-bit ALU at `0x40`–`0x47` and the 16-bit ALU at `0x60`–`0x67` use the **same**
  two-byte register-pair-address operand form — a subtle place to introduce a
  wrong-length bug.

## Cycle timing

The clock itself is settled: **4.9152 MHz**, proven by back-solving the official SDK's
calibrated delay loops (the same loops give exact hardware cycle counts for the instructions
they use — `DECW`=8, `BR`-taken=8, …). That's the anchor everything else is checked against.

A long-standing hope was that the Sharp datasheet hides a full per-instruction cycle table.
It does not — all 56 pages are accounted for, and the instruction-set section lists functions
only. What the datasheet *does* document is the **bus-access timing model** (2 cycles per
byte access, with the opcode fetch overlapped into the previous instruction's execution), and
that model exactly reproduces every known anchor, including the datasheet's own worked
example (`MOV R,r` = 4 cycles) and the SDK loop values.

Tigerbyte therefore derives most instructions' cycles **from their actual bus accesses**, and
keeps an explicit table only where the bus rule can't see the cost: branches and calls carry
taken/not-taken and stack-width variants (`BR` 8 taken / 4 not — the taken case is
SDK-proven), and `MULT`/`DIV`/interrupt entry carry internal sequencing costs calibrated
against a real-hardware recording. A regression tool (`tools/cycle_test.c`) executes the
SDK's hardware-calibrated 20 ms delay loop and fails the build if the model drifts. Timing
couples directly into the sound (the DAC rate is Timer-1-driven), so this is where audio
fidelity is won.
