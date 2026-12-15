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

## TDR Working Principle

### 5.1 Transmission-Line Fundamentals

A coaxial cable is a transmission line designed to carry electrical signals in the form of electromagnetic waves. When a sufficiently fast voltage transition is applied at one end, the signal propagates along the cable rather than appearing instantaneously at the far end. Its propagation velocity depends primarily on the dielectric material surrounding the cable conductors.

A transmission line is characterized by its **characteristic impedance**, denoted by \(Z_0\). This parameter describes the voltage-to-current ratio of a travelling wave and is determined by the cable's distributed electrical properties.

The cable used in this project has a nominal characteristic impedance of **50 Ω**.

When a travelling wave encounters a load or an impedance discontinuity, a portion of the wave may be reflected back towards the source. Time Domain Reflectometry (TDR) uses these reflections to investigate impedance changes and estimate the distance to a reflecting point.

### 5.2 Characteristic Impedance

Characteristic impedance is the ratio of voltage to current for a travelling wave propagating along a transmission line. It is not equivalent to the DC resistance measured between the cable conductors.

For this project:

- Nominal cable characteristic impedance: \(Z_0 = 50\,\Omega\).
- Far-end termination conditions: open circuit, short circuit and nominal 50 Ω load.

When the load impedance matches the cable's characteristic impedance, the incident wave is ideally absorbed at the termination, minimizing voltage reflections.

### 5.3 Incident and Reflected Waves

The **incident wave** is the initial electrical transition launched by the pulse generator into the coaxial cable. It propagates from the launch point towards the far end at the cable's propagation velocity.

When the incident wave encounters an impedance discontinuity, a **reflected wave** is generated. This wave travels back towards the launch point through the same coaxial cable.

The oscilloscope is connected at the launch/measurement point and observes the voltage waveform produced by the incident and returning waves. It is connected as a measurement branch, not in series between the pulse generator and the cable.

The reflected waveform provides two important types of information:

- **Reflection polarity and amplitude:** Indicate the nature and magnitude of the impedance mismatch.
- **Reflection arrival time:** Indicates the propagation distance to the reflecting point.

### 5.4 Reflection Coefficient

The voltage reflection coefficient at the load is expressed as:

\[
\Gamma_L = \frac{Z_L-Z_0}{Z_L+Z_0}
\]

Where:

- \(Z_L\) = load or termination impedance.
- \(Z_0\) = characteristic impedance of the cable.
- \(\Gamma_L\) = load voltage reflection coefficient.

The reflected voltage-wave amplitude is related to the incident voltage-wave amplitude by:

\[
V_{\text{reflected}}=\Gamma_L V_{\text{incident}}
\]

For ideal termination conditions, the reflection coefficient produces the following behaviour:

| Termination | Load impedance | Reflection coefficient | Reflected-wave behaviour |
|---|---:|---:|---|
| Open circuit | \(\infty\) | +1 | Same polarity |
| Matched load | \(Z_0\) | 0 | No ideal reflection |
| Short circuit | 0 Ω | −1 | Opposite polarity |

A positive reflection coefficient indicates a load impedance greater than the cable's characteristic impedance, while a negative coefficient indicates a lower impedance.

In practical measurements, cable attenuation, imperfect terminations, connectors and instrument loading can affect the observed reflection amplitude.

### 5.5 Open, Short and Matched Terminations

**Open-Circuit Termination**

At an ideal open circuit, the load impedance approaches infinity. Consequently, the reflection coefficient approaches +1, producing a reflected voltage wave with the same polarity as the incident wave.

When the reflected transition returns to the measurement point, it produces a positive-going change in the observed waveform.

**Short-Circuit Termination**

At an ideal short circuit, the load impedance approaches zero. The reflection coefficient becomes −1, producing a reflected voltage wave with opposite polarity to the incident wave.

The returning transition therefore appears inverted relative to the open-circuit response.

**Matched-Load Termination**

When the load impedance equals the cable's characteristic impedance, the reflection coefficient becomes zero. Ideally, the incident wave is absorbed by the termination, preventing a reflected voltage wave from returning.

This condition minimizes reflections and provides a reference for evaluating the other termination conditions.

### 5.6 Multiple Reflections and Staircase Formation

A TDR waveform can contain multiple voltage transitions. Understanding a staircase-like waveform requires considering the impedance conditions at both the load end and the source/measurement end of the cable.

The process occurs as follows:

1. The pulse generator launches an incident voltage transition into the coaxial cable.
2. The incident wave propagates towards the far-end termination.
3. If the far-end impedance differs from the cable's characteristic impedance, a reflected wave is generated.
4. The reflected wave travels back towards the source/measurement point.
5. If the source impedance is also mismatched, part of the returning wave may be reflected back into the cable.
6. The reflected wave travels towards the far end, where further reflections may occur.
7. These repeated journeys produce successive voltage changes at the measurement point. Depending on the reflection coefficients and measurement configuration, the resulting waveform can appear as a staircase.

The source-end reflection coefficient is:

\[
\Gamma_S=\frac{Z_S-Z_0}{Z_S+Z_0}
\]

Where:

- \(Z_S\) = effective source impedance.
- \(Z_0\) = cable characteristic impedance.
- \(\Gamma_S\) = source-end voltage reflection coefficient.

When the source impedance matches the cable impedance, \(\Gamma_S=0\), and returning waves are ideally absorbed at the source. This reduces subsequent reflections.

When the source is mismatched, additional reflections can occur. Their amplitudes depend on both source and load reflection coefficients, as well as cable attenuation.

**Waveform interpretation:**

- The first returned transition represents the reflection from the impedance discontinuity.
- Subsequent transitions may result from repeated reflections between the source and far end.
- The voltage levels and polarities of successive steps depend on the reflection coefficients at both ends.

The simplified illustration below shows the initial launch and a returning transition:

```text
Measured
voltage
  ^
  |                         __________
  |             ___________|
  |____________|
  +------------------------------------> Time
              t₀          t₀ + Δt

              |<--- Round-trip delay --->|
```

The supplied open-circuit oscilloscope capture shows a positive-going returned response, while the short-circuit capture shows an inverted response. These observations agree with the expected reflection polarities.

The recorded approximately 400 ns timing result for the 40 m cable is consistent with the expected round-trip propagation delay. It is based on the project's recorded measurement calculation, not a cursor measurement extracted from the photographs.

### 5.7 Round-Trip Delay and Distance Estimation

When a voltage transition travels along a cable, encounters an impedance discontinuity and returns to the measurement point, the total propagation time represents a **round-trip delay**.

For a reflecting point located at a one-way distance \(d\), the relationship is:

\[
\Delta t=\frac{2d}{v_p}
\]

Rearranging for distance:

\[
\boxed{d=\frac{v_p\Delta t}{2}}
\]

The propagation velocity is determined using the cable's velocity factor:

\[
\boxed{v_p=VF\times c}
\]

Where:

- \(d\) = one-way distance to the reflecting point (m).
- \(\Delta t\) = measured round-trip delay (s).
- \(v_p\) = propagation velocity in the cable (m/s).
- \(VF\) = cable velocity factor.
- \(c\) = speed of light in free space, approximately \(3.0\times10^8\text{ m/s}\).

Combining the equations:

\[
\boxed{d=\frac{VF\times c\times\Delta t}{2}}
\]

**Example calculation**

For a 40 m cable with a velocity factor of 0.66:

\[
v_p=0.66\times3.0\times10^8
\]

\[
v_p=1.98\times10^8\text{ m/s}
\]

The theoretical round-trip delay is:

\[
\Delta t=\frac{2\times40}{1.98\times10^8}
\]

\[
\boxed{\Delta t\approx404\text{ ns}}
\]

This agrees approximately with the project's recorded 400 ns result.

**Interpreting repeated reflections:**

For a cable of total length \(L\), successive equivalent returns at the same measurement end, caused by repeated travel between both cable ends, are separated by:

\[
\boxed{T_{\text{round trip}}=\frac{2L}{v_p}}
\]

For an intermediate fault, the initial launch-to-return delay is used to calculate the one-way distance to that fault.

It is therefore important to distinguish the first reflection delay from the spacing between subsequent staircase steps. The correct time interval must be identified from the waveform before calculating distance.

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

## System Architecture

The system consists of three main paths: the power path,
the signal and reflection path, and the measurement path.

```mermaid
flowchart LR
    P["Regulated Supply"] --> G["74HC14 Generator"]
    G --> N["Launch Point"]
    N <-->|Incident and Reflected Waves| C["50 Ω Cable"]
    C --> T{"Termination"}
    T --> O["Open"]
    T --> S["Short"]
    T --> M["50 Ω Load"]
    N -.-> D["Oscilloscope"]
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
