# Roland SH-101 Software Synthesizer — Pure Data

A full-featured software synthesizer modeled after the classic Roland SH-101, built entirely in Pure Data (Pd). Recreates the complete analog signal chain: oscillator, filter, amplifier, envelope, and modulation — all from scratch using DSP primitives. Built as a course project for BA Sound Technology at Azad University of Tehran.

![SH-101 Synthesizer Patch](https://iili.io/qKgX18x.md.png)

---

## What It Does

The Roland SH-101 (1982) is one of the most iconic monophonic analog synthesizers ever made. This project rebuilds its entire signal architecture in software:

**Signal chain:**
```
MODULATOR → VCO → SOURCE MIXER → VCF → VCA → OUTPUT
              ↑                          ↑
           LFO/ENV                     ADSR
```

### Modules

**MODULATOR (LFO)**
- Rate control with visual feedback
- Waveform modes: Triangle, Square, Random, Noise
- Routes to VCO and VCF for modulation

**VCO (Voltage-Controlled Oscillator)**
- Mod depth control
- Range selector (2', 4', 8', 16' octave transposition)
- Pulse Width (PW) control with PWM
- Modulation source: LFO, Manual, Envelope

**SOURCE MIXER**
- Blends oscillator waveforms: Square, Saw, Sub, Noise
- Independent level control for each source

**VCF (Voltage-Controlled Filter)**
- Frequency cutoff and Resonance controls
- Envelope depth modulation
- Modulation depth control
- Keyboard tracking (Kbd)

**VCA (Voltage-Controlled Amplifier)**
- Gate mode (organ-style on/off)
- Envelope mode (shaped by ADSR)

**ENV (ADSR Envelope)**
- Attack, Decay, Sustain, Release
- Routes to VCF and VCA

**Additional features:**
- Portamento (glide between notes)
- Note tester subpatch for auditioning
- WAV file export (`writesf~`)

---

## How to Run

1. Install [Pure Data](https://puredata.info/downloads) (Pd Vanilla or Purr Data)
2. Clone this repo:
   ```bash
   git clone https://github.com/YKasra/sh101-pure-data-synth.git
   cd sh101-pure-data-synth
   ```
3. Open the main `.pd` patch file in Pure Data
4. Use the `pd note_tester` subpatch to play notes
5. Adjust knobs and switches to shape your sound

---

## Tech Stack

**Pure Data (Pd)** — Visual programming language for real-time audio

Key DSP concepts: subtractive synthesis, oscillator waveforms (`osc~`, `phasor~`), resonant filtering (`bp~`, `lop~`, `hip~`), envelope generation (`vline~`), amplitude modulation, LFO routing, keyboard tracking

---

## About the Original

The Roland SH-101 was released in 1982 and became legendary in electronic music for its fat bass sounds, simple interface, and distinctive character. Units regularly sell for $1,000+ on the vintage market today. This Pure Data recreation captures its architecture and signal flow in software.

---

## Author

**Kasra Yaraei** — BA Sound Technology, Azad University of Tehran

[LinkedIn](https://linkedin.com/in/kasrayaraei) · [GitHub](https://github.com/YKasra)
