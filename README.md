# Cable Fault Detection Using Time Domain Reflectometry (TDR)

<p align="center">
  <strong>A low-cost 50 Ω coaxial-cable testing system using a 74HC14 pulse generator and oscilloscope-based reflection analysis.</strong>
</p>

<p align="center">
  <img alt="Project status: complete" src="https://img.shields.io/badge/status-complete-2ea44f" />
  <img alt="Project type: hardware" src="https://img.shields.io/badge/project-hardware-blue" />
  <img alt="Technique: TDR" src="https://img.shields.io/badge/technique-TDR-orange" />
</p>

**Author:** Aabiskar Subedi  
**Discipline:** Electronics and Communication Engineering  
**Project:** Independent engineering project  
**Completion:** December 2026

---

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Key experimental result](#key-experimental-result)
- [How the system works](#how-the-system-works)
- [System architecture](#system-architecture)
- [Hardware and components](#hardware-and-components)
- [Experimental procedure](#experimental-procedure)
- [Results](#results)
- [Repository contents](#repository-contents)
- [Technical documentation](#technical-documentation)
- [Safety](#safety)
- [References](#references)

## Project overview

Time Domain Reflectometry (TDR) is a technique for examining a transmission line by sending a fast electrical transition into a cable and observing the signal that returns when it encounters an impedance discontinuity. The reflection provides information about the termination or discontinuity, while the time between the launched and returned signal can be used to estimate its distance from the measurement point.

This project implements a TDR cable-testing arrangement around a **74HC14 Schmitt-trigger inverter**. An RC network configures the IC as a repetitive transition generator. Buffered outputs connect to a nominal **50 Ω coaxial cable** through a BNC interface. A digital oscilloscope is used to observe the incident and reflected waveforms and measure their time separation.

The completed experimental setup was evaluated with open-circuit, short-circuit, and matched 50 Ω termination conditions. A 40 m cable was used for the distance-estimation test.

## Objectives

1. Generate a repetitive, fast-transition test waveform using a 74HC14 Schmitt-trigger inverter.
2. Couple the generated signal to a 50 Ω coaxial cable through a BNC connection.
3. Observe the incident and reflected waveforms on a digital oscilloscope.
4. Distinguish open-circuit, short-circuit, and matched-load responses from their reflection behaviour.
5. Estimate the distance to the reflecting point from the measured round-trip delay.
6. Compare the calculated distance with the cable's known physical length.

## Key experimental result

<details open>
<summary><strong>40 m cable distance test</strong></summary>

| Parameter | Value |
|---|---:|
| Physical cable length | 40.0 m |
| Nominal characteristic impedance | 50 Ω |
| Velocity factor used | 0.66 |
| Approximate round-trip delay | 400 ns |
| Calculated one-way distance | **39.6 m** |
| Absolute difference | 0.4 m |
| Difference relative to physical length | **1.0%** |

The 39.6 m result is calculated from the approximate oscilloscope timing observation and the nominal velocity factor used for the test cable. It is an experimental result for this setup, not a guaranteed accuracy specification for other cable types or lengths.

</details>

## How the system works

### 1. Reflection principle

When a travelling signal reaches a load that does not match the cable's characteristic impedance, part of the signal is reflected. The reflection coefficient describes the size and polarity of that reflection.

**Voltage reflection coefficient**

```text
Γ = (Zₗ - Z₀) / (Zₗ + Z₀)
```

where:

- `Zₗ` is the load or termination impedance.
- `Z₀` is the characteristic impedance of the cable.
- `Γ` is the voltage reflection coefficient.

The ideal reflection behaviour for the three test conditions is:

| Termination | Ideal reflection coefficient | Expected reflected response |
|---|---:|---|
| Open circuit | +1 | Positive-going reflection |
| Matched 50 Ω load | 0 | Reflection minimized |
| Short circuit | −1 | Negative-going / inverted reflection |

### 2. Distance calculation

The signal travels from the measurement point to the discontinuity and then returns. The oscilloscope therefore measures the **round-trip delay**. To calculate the one-way distance, the total travel time must be divided by two.

**Cable propagation velocity**

```text
vₚ = VF × c
```

**One-way distance to the reflection point**

```text
d = (vₚ × Δt) / 2
```

where:

- `VF` is the cable velocity factor.
- `c` is the speed of light in free space (approximately 3.0 × 10⁸ m/s).
- `Δt` is the measured round-trip delay.
- `vₚ` is the signal propagation velocity in the cable.

The division by two accounts for the signal's outward and return journeys.

### 3. Project calculation

Project values:

- Velocity factor: `VF = 0.66`
- Speed of light: `c ≈ 3.0 × 10⁸ m/s`
- Measured round-trip delay: `Δt ≈ 400 ns`

**Step 1 — Calculate the propagation velocity**

```text
vₚ = VF × c
   = 0.66 × 3.0 × 10⁸
   = 1.98 × 10⁸ m/s
```

**Step 2 — Calculate the one-way distance**

```text
d = (vₚ × Δt) / 2
  = (1.98 × 10⁸ × 400 × 10⁻⁹) / 2
  = 39.6 m
```

The calculated distance is **39.6 m**. Compared with the 40.0 m physical cable length, the difference is 0.4 m, or approximately 1.0%.

## System architecture

The completed prototype has **three distinct paths**: the low-voltage power path, the signal/reflection path, and the oscilloscope measurement path. The oscilloscope observes the waveform at the launch/measurement end; it is **not connected in series** between the pulse generator and the cable. The incident and reflected transitions travel along the same coaxial cable in opposite directions.

```mermaid
flowchart LR
    PSU["Regulated low-voltage DC supply"] -->|Powers circuit| GEN["74HC14 RC oscillator (6.8 kΩ, 47 nF)"]
    GEN --> BUF["Buffered output stage (220 Ω series resistors)"]
    BUF --> NODE["BNC launch / measurement point"]
    NODE -->|Incident transition| CABLE["50 Ω coaxial cable under test (40 m)"]
    CABLE --> TERM["Far-end condition: open / short / matched 50 Ω"]
    TERM -->|Reflected transition| CABLE
    CABLE -->|Returns through same cable| NODE
    NODE -.->|Parallel waveform observation| SCOPE["Digital oscilloscope"]
    SCOPE --> READ["Operator reads reflection polarity and Δt"]
    READ --> RESULT["Manual interpretation and distance calculation"]
```

**How to read the diagram:**

- **Power path:** the regulated DC supply powers the 74HC14 circuit.
- **Incident signal path:** the 74HC14 RC oscillator generates transitions; the buffered output drives the BNC launch point and the 50 Ω cable.
- **Reflection path:** the selected far-end condition (open, short, or matched 50 Ω) determines the reflected response. The reflection returns through the same coaxial cable to the launch/measurement point.
- **Measurement path:** the digital oscilloscope is connected at the measurement end to observe the incident and returning transitions. The operator interprets the polarity and measures Δt; the distance is calculated from the measured round-trip delay and cable velocity factor.

The system does not contain an embedded receiver, automatic fault-classification firmware, or an OLED readout. Waveform interpretation and distance calculation are performed using the oscilloscope and the operator's analysis.

### Operating sequence

1. A regulated low-voltage supply powers the 74HC14 circuit.
2. The 6.8 kΩ resistor and 47 nF capacitor form the RC timing network. The Schmitt-trigger input converts the changing capacitor voltage into repeating logic transitions.
3. Additional 74HC14 gates buffer the generated waveform. The documented output arrangement uses 220 Ω series resistors.
4. The waveform is coupled to the 50 Ω coaxial test cable through the BNC interface.
5. The selected cable-end termination produces a corresponding reflected waveform.
6. The digital oscilloscope displays the incident and reflected transitions. Reflection polarity is interpreted to identify the termination response, and the time separation is used to estimate distance.

## Hardware and components

| Component | Value / description | Function |
|---|---|---|
| 74HC14 | Schmitt-trigger hex inverter | RC oscillator and output buffering |
| Timing resistor | 6.8 kΩ | RC oscillator timing network |
| Timing capacitor | 47 nF | RC oscillator timing network |
| Output resistors | 220 Ω each | Series isolation in the buffered output arrangement |
| Decoupling capacitor | 100 nF | Local IC supply decoupling |
| Power supply | Regulated low-voltage supply; nominal 5 V in the circuit notes | Powers the circuit |
| Cable connectors | BNC | Coaxial cable connection |
| Test cable | 50 Ω coaxial cable, 40 m | Transmission line under test |
| Measurement instrument | Digital oscilloscope | Waveform observation and time-interval measurement |

## Experimental procedure

1. Inspect the 74HC14 orientation, supply connections, and RC timing components before powering the circuit.
2. Apply the regulated low-voltage supply and verify that the oscillator produces a repetitive waveform.
3. Connect the output to the 50 Ω coaxial test cable using the BNC interface.
4. Connect the oscilloscope at the measurement point. Adjust the trigger, vertical scale, and timebase to display the launched transition and its reflection.
5. Leave the far end of the cable open and record the reflected waveform.
6. Repeat the observation with the cable end short-circuited.
7. Connect a 50 Ω termination and record the reduced-reflection response.
8. Measure the time interval between the corresponding incident and reflected transitions.
9. Calculate the one-way distance using the cable velocity factor and compare it with the physical cable length.

## Results

| Test condition | Observed response | Interpretation |
|---|---|---|
| Open circuit | Positive-going reflected transition | Consistent with a high-impedance termination (`Γ` approaches +1) |
| Short circuit | Inverted reflected response | Consistent with a low-impedance termination (`Γ` approaches −1) |
| Matched 50 Ω load | Minimal reflected response reported during the test | Consistent with impedance matching (`Γ` approaches 0) |

The recorded oscilloscope evidence includes the periodic drive waveform and the open- and short-circuit responses. The distance calculation for the 40 m cable produced an estimate of 39.6 m using the approximate 400 ns round-trip interval and a nominal velocity factor of 0.66.

## Repository contents

```text
.
├── README.md
└── docs/
    └── SRS.md
```

Add the final project report, circuit diagram, and original oscilloscope captures to the repository as supporting evidence when available. Keep image filenames and links in this README synchronized with the files actually committed to the repository.

## Technical documentation

- **[System Requirements Specification (SRS)](docs/SRS.md)** — defines the system scope, functional and non-functional requirements, interfaces, constraints, and verification criteria.

## Safety

> **Low-voltage laboratory use only.** Never connect this prototype to live mains wiring, energized conductors, or unknown power cables. Before testing, verify supply polarity, current limits, common reference connections, and the voltage limits of the oscilloscope and all connected equipment.

## References

1. Tektronix, [TDR Test — TDR Primer](https://www.tek.com/en/documents/primer/tdr-test).
2. Texas Instruments, [SNx4HC14 Hex Inverters with Schmitt-Trigger Inputs — Datasheet](https://www.ti.com/lit/ds/symlink/sn74hc14.pdf).
3. VIMCOM AG, [RG 58 C/U — General Technical Data](https://www.vimcom.ch/tl_files/bilder/antenna_solutions/antennen/datenblaetter/rg_58.pdf). The referenced datasheet lists a nominal velocity ratio of 66%.

---

*This repository documents the completed 74HC14-based TDR test arrangement and its oscilloscope-based experimental evaluation.*
