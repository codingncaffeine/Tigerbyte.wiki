# Sound

The SM8521's sound generator has three channels plus a direct DAC. Sound is the machine's
weakest-documented subsystem and the hardest to get exactly right — even mature reference
emulators flag their Game.com audio as imperfect.

## Channels

- **SG0 / SG1 — wavetable.** Each plays a 32-step, 4-bit waveform (16 bytes of register space)
  at a rate set by a 12-bit period `n`; each step lasts `(n-1)/fCK` (datasheet), so the tone is
  `4,915,200 / (n-1) / 32` Hz. Each channel has a 5-bit output level. These produce the beeps,
  blips, and chiptune-style melodies. (Beware the widely-copied `2,764,800` constant — it
  derives from another emulator's wrong crystal.)
- **SG2 — noise.** A high-rate "almost periodic" noise channel clocked by a time-constant
  register. Long left unimplemented everywhere — MAME and the other emulators leave it silent.
  **Tigerbyte generates it** (an LFSR-based "false noise"), so noise sound effects play; the
  exact tap configuration is being refined against hardware, but it's the one channel that sets
  us apart from the prior emulation.
- **SGDA — 8-bit DAC.** A direct write-the-sample output. **Most games use this** for streamed
  music and speech, with the other channels stopped. The kernel drives it from the Timer-1
  interrupt — measured on the boot jingle: Timer 1 at ~23.6 kHz with the DAC written every
  third tick, ≈ 7.9 kHz of samples. The boot sound plays through here.

A master enable plus per-channel enables (`SGC`) gate everything.

## The TIM1 coupling — how the machine actually keeps up

The hard part isn't generating the waveforms — it's *timing* the DAC. The DAC's playback rate
is driven by the **Timer 1 interrupt**, the same timer that paces the kernel's logic, and the
service routine barely fits inside one timer period. Three pieces make the stream work, and an
emulator needs all of them:

1. **The doubled timer rate** — the datasheet's prescaler table describes the timer's toggling
   *output*, and interrupts fire per coincidence, at twice it (see
   [[Interrupts & Timers|Interrupts-and-Timers]]).
2. **Level-latched requests** — a tick that lands during the ISR stays pending and re-vectors
   right after `IRET`, so the stream never drops a beat. Emulators that consume masked
   requests lose a fraction of every second and play flat.
3. **Per-instruction cycle honesty** — with the ISR saturating its period, the ISR's own
   cycle cost *is* the sample period; every cycle-count error bends the pitch
   (see [[The SM8521 CPU|The-SM8521-CPU]]).

## In Tigerbyte

All four sources are generated — both wavetable channels, the streaming DAC, and the **SG2
noise channel that no other emulator implements** — mixed to stereo and delivered through the
libretro audio callback. The DAC is reconstructed by **cycle-stamped resampling**: every write
is captured with its exact cycle position in the frame and interpolated onto the output rate,
with the level carried across frame seams — pitch stability by construction instead of
per-frame stretching.

Fidelity is measured against a **clean recording of the real console's boot jingle**: activity
mapping and pitch probes (`tools/wav_span.c`, `tools/wav_pitch.c`) compare span and pitch, and
the emulated jingle's length now lands within a fraction of a percent of the recording's span.
The recording — not another emulator's output — is the arbiter.
