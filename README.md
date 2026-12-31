# Multistage Amplifier and Audio Signal Mixer

A transistor-based analog electronics laboratory project focused on amplifying low-level audio signals to drive a loudspeaker, examining transistor biasing, interstage coupling, gain, waveform distortion and power-supply noise. Audio mixing is discussed as an extension to the demonstrated amplifier.

**Course:** 23ECE282 — Analog Electronics Lab, Amrita School of Engineering, Bengaluru  
**Academic period:** July–November 2024  
**Team:** Talisetti Chakri, V Sivani and Patnam Yasaswini

## Objective

Design and implement a two-stage audio amplifier with discrete NPN transistors, accepting an audio signal through an audio jack and delivering an output to an 8 Ω speaker. Study how a signal can be amplified in stages and how multiple audio sources could be combined ahead of the amplification chain.

![Breadboard amplifier connected to the speaker](images/report/breadboard-speaker-amplifier.jpeg)

## Circuit architecture

The main academic design uses two 2N2222 NPN transistor stages with voltage-divider biasing, emitter resistors, bypass capacitors and AC coupling.

```text
Audio input → Input coupling → Transistor stage 1
                                      ↓
                             Interstage coupling
                                      ↓
                            Transistor stage 2
                                      ↓
                             Output coupling
                                      ↓
                                8 Ω speaker
```

- **Stage 1:** Amplifies the low-level input signal.
- **Stage 2:** Provides additional amplification before the output coupling capacitor and speaker.
- **Biasing:** Establishes the operating point of each transistor.
- **Coupling capacitors:** Pass the varying audio signal while blocking DC between stages.
- **Emitter bypass capacitors:** Provide an AC bypass around emitter resistance over the relevant frequency range.

![9 V two-stage amplifier schematic from the report](images/report/9v-two-stage-amplifier-schematic.jpeg)

## Components

Component values are transcribed from the academic report and its circuit diagram.

| Component | Specification | Quantity |
|---|---|---:|
| Q1, Q2 | 2N2222 NPN transistor | 2 |
| R1 | 5 kΩ | 1 |
| R2, R3 | 1 kΩ | 2 |
| R4, R6, R8 | 2 kΩ | 3 |
| R5, R7 | 10 kΩ | 2 |
| CE1, CE2 | 100 µF | 2 |
| C2, C3, C4 | 10 µF | 3 |
| SP1 | 8 Ω speaker | 1 |
| DC supply | 9 V | 1 |
| Other | Audio jack, prototyping board, wires | As required |

## Audio signal mixing

An audio mixer combines separate audio input signals into one signal before amplification. A conceptual two-input summing stage can be represented as:

```text
Audio A → Individual input level ─┐
                                  ├→ Summing stage → Amplifier → Speaker
Audio B → Individual input level ─┘
```

A linear mixer aims for an output of the form `v_mix = k1*v1 + k2*v2`, where the weights set the relative input levels. In a practical design, input impedance, isolation, biasing, headroom and clipping must be considered. The submitted report shows a single-input two-stage amplifier; it does **not** provide a verified two-input mixing circuit or measured mixed-audio output. This section is a conceptual extension, not a new claimed hardware result.

## Laboratory observations

The supplied report documents a working breadboard circuit, function generator and separate oscilloscope captures for input and output. Values below are transcribed directly from the displayed measurements.

| Evidence | Visible instrument reading |
|---|---:|
| Report input capture (CH2) | 0.700 V peak-to-peak |
| Report input capture frequency | 3.704 kHz |
| Report output capture | 4.88 V peak-to-peak |
| Report output capture frequency | 3.676 kHz |
| Report function generator photograph | Approximately 1.07 kHz displayed |
| Separate DC measurement photo | 4.99 V DC |
| Separate oscilloscope photograph (CH2) | 1.00 V peak-to-peak; frequency displayed approximately 1.3131 kHz |

Comparing the two report voltage captures produces an illustrative peak-to-peak ratio of 4.88 / 0.700 ≈ **6.97** (approximately 16.9 dB). The captures are separate, so this is not a calibrated, same-condition gain measurement. Some waveforms have visible flattening or pulse-like shapes; no verified THD, frequency-response sweep or output-power measurement was supplied.

### Function generator

![Function generator photograph included in the report](images/report/function-generator.jpeg)

### Input signal

![Input-voltage measurement from the report](images/report/input-voltage-oscilloscope.jpeg)

### Output signal

![Output-voltage measurement from the report](images/report/output-voltage-oscilloscope.jpeg)

## Supporting lab materials

The supplied additional bench photo, oscilloscope capture, reference circuit and video are retained below as separate evidence. The 30 V reference schematic uses different transistor identifiers from the 9 V two-stage report; the DC supply setup and video are not presented as an independently verified audio-mixing test.

### Breadboard and DC measurement

![Additional breadboard and digital multimeter photo](images/lab/breadboard-dc-measurement.webp)

### Oscilloscope capture

![Additional oscilloscope waveform photo](images/lab/oscilloscope-waveforms.webp)

### Additional reference schematic

![Separate 30 V audio-amplifier reference schematic](images/lab/30v-amplifier-reference-schematic.webp)

## Hardware demonstration video

[Watch or download the full hardware demonstration](video/hardware-demonstration.mp4).

The approximately 82-second supplied recording shows a prototyping board, supply connections, LED indication and multimeter testing. The video has been compressed for GitHub, with its full duration and audio track retained. It is supporting hardware evidence, not a measurement of audio fidelity or confirmed mixer functionality.

## Troubleshooting from the report

| Problem | Reported action |
|---|---|
| Signal distortion at larger input levels | Adjusted transistor biasing to improve operation in the active region |
| Power-supply noise affecting output clarity | Added supply filtering capacitors |

## Project files

| Folder | Content |
|---|---|
| [docs](docs/) | Seven-page laboratory report; registration numbers removed from the public copy |
| [images/report](images/report/) | Six original report images, including schematic, breadboard, equipment and input/output captures |
| [images/lab](images/lab/) | Three additional supplied images |
| [video](video/) | Full-length compressed hardware demonstration |
| [docs/observations.csv](docs/observations.csv) | Transcribed instrument readings |

## Notes

This is a hardware-based analog electronics project, so no firmware source code was supplied or invented. The repository preserves the provided project evidence and distinguishes the report's demonstrated amplifier from the separate schematic, power-supply demonstration and proposed audio mixing concept. No additional circuit measurements were performed. The report's team attribution was retained and student registration numbers were removed for public sharing.
