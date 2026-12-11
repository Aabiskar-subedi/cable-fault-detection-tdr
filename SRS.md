# System Requirements Specification (SRS)

## Cable Fault Detection Using Time Domain Reflectometry (TDR)

| Document field | Detail |
|---|---|
| Document type | System Requirements Specification |
| Document version | 1.0 |
| Project status | Completed |
| Prepared by | Aabiskar Subedi |
| Discipline | Electronics and Communication Engineering |
| Date | December 2026 |

---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements for the completed **Cable Fault Detection Using Time Domain Reflectometry (TDR)** project. It defines the system's intended functions, hardware interfaces, operating conditions, performance expectations, constraints, and verification criteria.

The SRS describes the actual oscilloscope-based implementation: a 74HC14 pulse-generation circuit, a BNC-connected 50 Ω coaxial test cable, selectable cable-end terminations, and a digital oscilloscope for observing reflections and measuring propagation delay.

### 1.2 Scope

The system is designed to demonstrate basic TDR measurements on a nominal 50 Ω coaxial cable. It generates a repetitive, fast-transition electrical waveform, launches it into the cable, and uses reflected waveform polarity and round-trip delay to interpret the termination condition and estimate the distance to the reflecting point.

The completed project scope includes:

- A 74HC14 Schmitt-trigger RC oscillator.
- A buffered output stage and BNC cable interface.
- A 50 Ω coaxial cable with a physical test length of 40 m.
- Open-circuit, short-circuit, and matched 50 Ω termination tests.
- Oscilloscope-based waveform observation and time-delay measurement.
- Distance calculation using the cable velocity factor.

The oscilloscope is the measurement and observation instrument in the completed implementation. Automated microcontroller timing, firmware-based classification, and an OLED display are not requirements of this completed baseline.

### 1.3 Intended audience

This document is intended for project evaluators, electronics students, engineers reviewing the design, and anyone reproducing or maintaining the prototype.

### 1.4 Definitions and abbreviations

| Term | Definition |
|---|---|
| TDR | Time Domain Reflectometry |
| 74HC14 | Hex inverter IC with Schmitt-trigger inputs |
| RC | Resistor-capacitor timing network |
| BNC | Bayonet Neill–Concelman coaxial connector |
| \(Z_0\) | Characteristic impedance of the transmission line |
| \(Z_L\) | Load or termination impedance |
| \(\Gamma\) | Voltage reflection coefficient |
| \(VF\) | Cable velocity factor |
| \(v_p\) | Signal propagation velocity in the cable |
| \(\Delta t\) | Round-trip time between the incident and reflected transitions |
| TUT | Transmission line / cable under test |

## 2. Overall description

### 2.1 Product perspective

The project is a standalone laboratory measurement arrangement. The 74HC14 circuit generates the test transitions; the BNC interface couples the waveform to the coaxial cable; and the digital oscilloscope displays the incident and returning waveforms. The user interprets reflection polarity and measures the time interval from the oscilloscope display.

### 2.2 Product functions

At system level, the completed arrangement shall:

1. Generate repetitive transitions suitable for demonstrating TDR behaviour.
2. Connect the generated waveform to a nominal 50 Ω coaxial cable.
3. Allow the cable end to be tested in open, short, and matched 50 Ω conditions.
4. Make the incident and reflected waveform behaviour observable on a digital oscilloscope.
5. Support identification of the three tested termination conditions from reflection behaviour.
6. Support a distance estimate using the measured round-trip delay and the cable velocity factor.

### 2.3 User characteristics

The intended operator is a student or technician with basic knowledge of low-voltage electronics, coaxial connections, transmission-line termination, and safe use of a digital oscilloscope. The system does not provide an automated user interface; the operator selects the termination and reads the waveform and time interval from the oscilloscope.

### 2.4 Operating environment

- Indoor, low-voltage electronics laboratory or controlled bench environment.
- Stable, regulated low-voltage DC supply for the 74HC14 circuit; nominal 5 V is shown in the project circuit notes.
- Nominal 50 Ω coaxial cable connected through BNC connectors.
- Digital oscilloscope with suitable timebase, trigger, bandwidth, and input configuration for observing the transitions.
- Dry, clean bench with appropriate electrical isolation from mains and other energized circuits.

### 2.5 Design and implementation constraints

- The signal-generation circuit is based on a 74HC14 Schmitt-trigger inverter.
- The documented RC timing network uses a 6.8 kΩ resistor and a 47 nF capacitor.
- The buffered output arrangement uses 220 Ω series resistors.
- A 100 nF capacitor is used for local supply decoupling at the IC.
- The test cable is nominally 50 Ω.
- Distance estimation depends on the cable's velocity factor and a correctly measured round-trip delay.
- The completed baseline uses an oscilloscope for waveform interpretation; it does not require embedded firmware or automatic digital readout.

### 2.6 Assumptions and dependencies

- The operator uses a cable whose characteristic impedance is known or identified from its documentation.
- The velocity factor used for distance calculation is appropriate for the cable under test. The project calculation uses a nominal value of 0.66 for an RG-58-type 50 Ω cable.
- The oscilloscope is configured correctly and its probes, input impedance, and connection arrangement do not introduce misleading reflections.
- The incident and reflected transitions can be identified consistently on the displayed waveform.
- The cable is de-energized and isolated from mains or unknown power sources.

## 3. System requirements

Requirements are identified by stable IDs to support verification and traceability.

### 3.1 Functional requirements

| ID | Requirement | Verification method |
|---|---|---|
| FR-01 | The system shall generate a repetitive electrical waveform using the 74HC14-based RC oscillator. | Observe the generator output on the oscilloscope. |
| FR-02 | The output stage shall provide a buffered signal path to the BNC cable interface. | Inspect the circuit and observe the signal at the cable interface. |
| FR-03 | The system shall provide a connection to a nominal 50 Ω coaxial cable under test. | Inspect the BNC connections and cable specification. |
| FR-04 | The test arrangement shall support an open-circuit termination test. | Leave the far cable end unconnected and observe the reflection. |
| FR-05 | The test arrangement shall support a short-circuit termination test. | Short the cable centre conductor to the shield at the far end and observe the reflection. |
| FR-06 | The test arrangement shall support a matched-load test using a 50 Ω termination. | Connect a 50 Ω load and observe the reflected response. |
| FR-07 | The digital oscilloscope shall display the incident and reflected waveform behaviour used for interpretation. | Inspect the oscilloscope waveform capture. |
| FR-08 | The operator shall be able to identify an open termination from its positive-going reflected response. | Compare the observed waveform with the expected open-circuit polarity. |
| FR-09 | The operator shall be able to identify a short termination from its inverted reflected response. | Compare the observed waveform with the expected short-circuit polarity. |
| FR-10 | The operator shall be able to identify a matched termination from its minimized reflected response. | Compare the matched-load waveform with the open and short observations. |
| FR-11 | The system shall support measuring the time interval between the incident and reflected transitions. | Use oscilloscope time cursors or the scope's time measurement function. |
| FR-12 | The measured round-trip delay and cable velocity factor shall be usable to calculate one-way distance. | Recalculate distance using the specified equation and recorded values. |

### 3.2 External interface requirements

#### 3.2.1 Electrical and power interface

- The 74HC14 circuit shall be powered from a regulated low-voltage DC supply.
- The supply shall be connected with correct polarity and remain within the IC's permitted operating limits.
- A 100 nF decoupling capacitor shall be placed across the IC supply rails close to the IC.
- The system shall not be connected to live mains conductors or unknown energized cables.

#### 3.2.2 Cable interface

- The cable interface shall use BNC coaxial connections.
- The cable under test shall be nominally 50 Ω for the documented test configuration.
- Open, short, and matched 50 Ω terminations shall be applied at the far end for the corresponding tests.

#### 3.2.3 Measurement interface

- A digital oscilloscope shall be used to observe the launched and reflected transitions.
- The oscilloscope's vertical scale, trigger, timebase, and input configuration shall be selected to make the relevant transitions distinguishable.
- The oscilloscope is an external measurement instrument; the completed baseline does not send measurement data to a microcontroller.

#### 3.2.4 User interface

The completed system has no dedicated software GUI, keypad, or display module. The oscilloscope screen is the waveform observation interface. The operator changes the cable termination and interprets the displayed response.

### 3.3 Performance requirements and measured project result

The values below document the completed experiment. They are not universal specifications for other cables or setups.

| Parameter | Project value |
|---|---:|
| Physical cable length | 40.0 m |
| Nominal cable impedance | 50 Ω |
| Velocity factor used | 0.66 |
| Approximate observed round-trip delay | 400 ns |
| Calculated propagation velocity | \(1.98\times10^8\) m/s |
| Calculated one-way distance | 39.6 m |
| Absolute difference from physical length | 0.4 m |
| Relative difference from physical length | Approximately 1.0% |

No general measurement tolerance is specified for arbitrary cables. The observed 1.0% difference applies only to the documented 40 m test and the assumptions used in that calculation.

### 3.4 Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Safety | The prototype shall be operated only on isolated, de-energized, low-voltage test cables. |
| NFR-02 | Electrical integrity | Supply polarity, current limits, common reference, and instrument input limits shall be checked before operation. |
| NFR-03 | Observability | The signal and reflection shall be observable on a digital oscilloscope with suitable settings. |
| NFR-04 | Repeatability | The same termination arrangement and measurement procedure should be used when comparing open, short, and matched tests. |
| NFR-05 | Maintainability | Component values and the test setup shall be documented so the circuit can be inspected and reproduced. |
| NFR-06 | Measurement transparency | Distance results shall record the measured delay and the velocity factor used in the calculation. |
| NFR-07 | Portability | The hardware shall be usable as a bench-top laboratory prototype with appropriate low-voltage supply and oscilloscope access. |

## 4. TDR calculation and interpretation

### 4.1 Reflection coefficient

The voltage reflection coefficient is:

\[
\Gamma=\frac{Z_L-Z_0}{Z_L+Z_0}
\]

The ideal cases are:

| Condition | Load impedance | Ideal \(\Gamma\) | Interpretation |
|---|---:|---:|---|
| Open | \(Z_L\rightarrow\infty\) | +1 | Positive reflection |
| Matched | \(Z_L=Z_0=50\,\Omega\) | 0 | No ideal reflection |
| Short | \(Z_L=0\) | −1 | Negative reflection |

### 4.2 Propagation velocity

\[
v_p=VF\times c
\]

For the project calculation:

\[
v_p=0.66\times3.0\times10^8=1.98\times10^8\;m/s
\]

### 4.3 Distance calculation

\[
d=\frac{v_p\times\Delta t}{2}
\]

Using the approximate observed round-trip delay:

\[
d=\frac{1.98\times10^8\times400\times10^{-9}}{2}=39.6\;m
\]

The result is compared with the 40.0 m physical cable length. The difference is 0.4 m, or about 1.0% of the physical length.

## 5. Verification and acceptance criteria

The system is considered to meet its documented project objectives when the following checks are satisfied.

| Test ID | Requirement(s) | Test procedure | Expected / recorded outcome | Status in project report |
|---|---|---|---|---|
| TC-01 | FR-01 | Power the 74HC14 circuit and inspect its output. | Repetitive square-like transitions are visible. | Demonstrated |
| TC-02 | FR-02, FR-03 | Inspect the buffered output and connect the BNC cable path. | Signal is available at the cable interface and the 50 Ω cable is connected. | Demonstrated |
| TC-03 | FR-04, FR-08 | Leave the cable end open and observe the returned waveform. | Positive-going reflection. | Demonstrated |
| TC-04 | FR-05, FR-09 | Short the cable centre conductor to its shield at the far end. | Inverted reflected response. | Demonstrated |
| TC-05 | FR-06, FR-10 | Terminate the cable with 50 Ω. | Reflected response is minimized relative to the open and short cases. | Reported in the test results |
| TC-06 | FR-07, FR-11 | Display the launched and returning transitions and determine their time separation. | Approximate round-trip interval of 400 ns for the recorded 40 m test. | Demonstrated |
| TC-07 | FR-12 | Calculate distance with \(VF=0.66\) and \(\Delta t\approx400\,ns\). | Estimated distance of 39.6 m, compared with 40.0 m physical length. | Demonstrated |
| TC-08 | NFR-01, NFR-02 | Review the laboratory setup and safety procedure. | Low-voltage, de-energized test arrangement with supply and instrument checks. | Required operating condition |

### 5.1 Acceptance summary

The documented test results satisfy the project's principal demonstration objectives:

- The 74HC14 circuit generated the repetitive test waveform.
- Open- and short-circuit reflection polarities were observed as expected.
- A matched 50 Ω termination was used as the low-reflection reference condition.
- The approximate 400 ns round-trip interval produced a 39.6 m distance estimate for a 40 m cable using a velocity factor of 0.66.

The 39.6 m result is a project measurement outcome and should not be interpreted as a calibrated accuracy guarantee for other cable types, lengths, or test arrangements.

## 6. Safety requirements

> **WARNING — LOW-VOLTAGE LABORATORY USE ONLY.**

- Never connect the prototype to live mains wiring, energized conductors, or unknown power cables.
- Confirm that the cable under test is isolated and de-energized before making connections.
- Verify supply polarity and current limits before powering the 74HC14 circuit.
- Confirm the oscilloscope input and probe voltage ratings before connecting the instrument.
- Ensure the signal reference and instrument grounding arrangement are appropriate for the test setup.
- Disconnect power before changing or repairing the circuit.

## 7. Out-of-scope items and possible extensions

The following features are not part of the completed baseline described by this SRS:

- Automatic edge timing using an ESP32, NodeMCU, or another microcontroller.
- Firmware-based automatic fault classification.
- Automatic cable-distance display on an OLED or other embedded display.
- A calibrated accuracy specification across multiple cable types and lengths.
- Field use on energized infrastructure or mains wiring.

These may be considered in a future revision, but they are not needed to describe or verify the completed oscilloscope-based project.

## 8. Requirements traceability

| Project objective | Related requirements | Verification |
|---|---|---|
| Generate a fast-transition test signal | FR-01, FR-02 | TC-01, TC-02 |
| Connect to the coaxial test cable | FR-03 | TC-02 |
| Observe open, short, and matched responses | FR-04 to FR-10 | TC-03 to TC-05 |
| Measure round-trip delay | FR-07, FR-11 | TC-06 |
| Estimate distance to the reflecting point | FR-12 | TC-07 |
| Operate safely in the laboratory | NFR-01, NFR-02 | TC-08 |

## 9. References

1. Tektronix, [TDR Test — TDR Primer](https://www.tek.com/en/documents/primer/tdr-test).
2. Texas Instruments, [SNx4HC14 Hex Inverters with Schmitt-Trigger Inputs — Datasheet](https://www.ti.com/lit/ds/symlink/sn74hc14.pdf).
3. VIMCOM AG, [RG 58 C/U — General Technical Data](https://www.vimcom.ch/tl_files/bilder/antenna_solutions/antennen/datenblaetter/rg_58.pdf). The referenced datasheet lists a nominal velocity ratio of 66%.

---

**End of document**
