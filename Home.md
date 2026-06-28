# Tigerbyte — Tiger Game.com Notes

A from-scratch [libretro](https://www.libretro.com/) core for the **Tiger Game.com**
(1997) — Tiger Electronics' cartridge handheld built on a Sharp SM8521, a 200×160
four-level grayscale LCD, and a resistive touchscreen.

The Game.com is barely documented, so most of this wiki is **original
reverse-engineering** — the real problems hit while building the emulator and the
solutions that worked. If you're emulating this machine (or just curious how it works),
start here.

## Using the core

- [[Building & Setup|Building-and-Setup]] — build for Windows / Linux / Android, and where
  the system ROMs go.
- **Controls** — d-pad and A/B/C/D map to the RetroPad; Menu/Pause/Sound map to
  Start/Select/L. The touchscreen is a standard pointer device, so a mouse, a phone
  screen, or a bezel overlay all drive the stylus.

## Hardware notes

- [[The SM8521 CPU|The-SM8521-CPU]] — 8-bit core, banked register file, 67 instructions /
  23 addressing modes, and the cycle-timing caveat.
- [[Boot Sequence|Boot-Sequence]] — internal ROM → signature handshake → clock-stabilization
  STOP → the interrupt-driven shell.
- [[Memory & the MMU|Memory-and-the-MMU]] — the address space and the four paged windows.
- [[Video: VRAM & the DMA blitter|Video-VRAM-and-the-DMA-blitter]] — the column-major
  framebuffer, the grayscale palette modes, and the hardware sprite blitter.
- [[Interrupts & Timers|Interrupts-and-Timers]] — the priority model and the timing sources
  that drive the kernel.
- [[Sound|Sound]] — the wavetable channels and the streaming DAC.

## Accuracy & how it was built

- [[Accuracy & Reverse-Engineering|Reverse-Engineering-with-Lockstep]] — the accuracy bar is
  **real hardware**, not another emulator: the official SDK's timing routines, the datasheet,
  and direct console captures. Where Tigerbyte already passes MAME (correct clock, the noise
  channel), and how lockstep bootstrapped the CPU early on.
