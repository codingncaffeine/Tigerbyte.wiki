# Interrupts & Timers

The kernel is **interrupt-driven**, so the timing peripherals aren't optional — without them
the shell boots and then waits forever for events that never arrive (see [[Boot Sequence|Boot-Sequence]]).

## Interrupt model

There are 11 interrupt sources with fixed vector addresses in the internal ROM and a strict
priority order:

| Priority | Source | |
|---|---|---|
| highest | DMA complete | a blit finished |
| | Timer 0 | |
| | External | |
| | UART | the "Web Link" serial port (transmit-complete emulated) |
| | LCD (vblank) | once per frame |
| | Timer 1 | the kernel's main heartbeat |
| | Clock | the real-time clock tick |
| | PIO | |
| lowest | Watchdog / NMI / illegal-op | non-maskable |

Delivery is gated by three things: the source's enable bit (`IE0`/`IE1`), the global
interrupt flag (`PS1.I`), and a priority threshold encoded in `PS0`. On entry the CPU pushes
`PC` and `PS1`, clears the interrupt flag, and vectors; `IRET` restores them.

### Requests are level-latched in IR0/IR1 — and software owns the flags

This is the subtle bit that derails emulators (we got it wrong twice before landing on the
hardware model). A request **sets its flag in the `IR0`/`IR1` registers and stays pending
while masked** — it is *not* dropped. The flag clears in exactly two ways: the CPU vectors
the interrupt, or software writes the bit away in `IR0`/`IR1`.

Three kernel behaviors only work under this model:

- **Poll-after-wake:** the kernel frequently `HALT`s with global interrupts *disabled* and
  one enable bit set (e.g. waiting on a DMA blit). The request releases the HALT without
  vectoring; the kernel then polls `IR0`/`IR1` to see what happened and clears the flag
  itself.
- **Back-to-back timer service:** a Timer-1 tick that lands while its own ISR is running
  stays pending and re-vectors immediately after `IRET`. This is what lets the sample
  stream keep pace with the timer (see [[Sound]]).
- **Wake semantics:** `HALT` and `STOP` are released by *any* request, masked or not — the
  startup STOP is released by a clock-timer request the kernel hasn't even enabled yet.

If you instead consume masked requests (as some emulators do), idle waits oversleep and the
audio stream runs measurably slow; if you latch them *without* honoring software clears of
`IR0`/`IR1`, stale requests fire at the kernel's first `ei` and boot derails. The register
IS the request state — model it that way and both problems disappear.

## Timers

Two general timers (TM0, TM1) each have a prescaler-selected input divisor feeding an 8-bit
up-counter compared against a time-constant register. Writing `TM*D` sets the time constant;
reading it returns the *running counter*. On each counter/time-constant coincidence the
counter resets and the timer's interrupt is raised (if enabled).

### The divisor trap

The datasheet's prescaler table (fCK/2, fCK/1024, … fCK/65536) is ambiguous two ways, and
both resolutions are pinned empirically against real-console recordings:

- **Select 0 is the direct tap.** The kernel programs sel 0 / time-constant 208 for its
  audio heartbeat, and only 4.9152 MHz/208 ≈ 23.6 kHz reproduces the boot recording's
  pitch and length — reading "fCK/2" as a divisor leaves it an octave slow (the well-known
  "countdown goes twice as fast as it should" confusion in other emulators of this chip).
- **Selects 1+ are table-exact** (/1024 onward). Game music engines tick on these slow
  taps (a typical menu tune runs sel 1 / TC 24 = 200 Hz), and halving them plays music at
  2–3× speed. The boot jingle's inter-phrase gap length independently confirms the sel-1
  rate.

### The timer block is crystal-fed

Timer rates do **not** follow the CPU clock. With the CPU-speed calibration dialed up or
down, music tempo on real hardware stays fixed — so Tigerbyte clocks the timers and the
sound generator from the fixed 4.9152 MHz crystal rate regardless of the CPU-speed option.
(This is also what makes the CPU-speed option safe to tune per game: it changes game
pacing and CPU throughput, never the soundtrack.)

**Timer 1 is the kernel's heartbeat** — its interrupt service routine drives the menu
animation, the event queue, and the streamed audio, so a game that "boots but never
animates" usually means the timers aren't ticking.

There's also a separate real-time clock (`CLKT`, sub-clock driven) that ticks once per
second or minute and raises the clock interrupt. It runs even in STOP mode — it's the wake
that resumes the startup clock-stabilization STOP — and boot pacing depends on it being a
real 1 Hz source, not a fake always-ready signal.
