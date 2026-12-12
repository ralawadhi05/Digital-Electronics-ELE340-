# Digital Electronics — ELE340L

**Analog and Digital Circuit Design | CMOS | BiCMOS | Circuit Simulation**

A laboratory portfolio from the American University of Sharjah (AUS) exploring circuit behavior from operational amplifiers and bipolar transistor stages to transistor-level digital logic and mixed-signal conversion.

## Laboratory portfolio

| Report | Topic | Engineering focus |
| --- | --- | --- |
| [01 — Operational Amplifiers](Report-01/) | Inverting and noninverting amplifiers, adder, integrator | Feedback, voltage gain, phase and saturation |
| [02 — BJT Darlington Pair](Report-02/) | Emitter follower and Darlington configuration | DC bias, junction voltage and current amplification |
| [03 — CMOS Applications](Report-03/) | Inverter, NOR, OR, NAND and AND | Transfer characteristics, switching current and transistor networks |
| [04 — Op-Amp Applications](Report-04/) | DAC, comparator thresholds and oscillator | Mixed-signal conversion, feedback and timing |
| [05 — BiCMOS Inverter](Report-05/) | Transistor-level pulse response | Logic levels and conduction states |

## Engineering approach

```mermaid
flowchart LR
    A[Circuit topology] --> B[Component selection]
    B --> C[DC or transient simulation]
    C --> D[Voltage and current analysis]
    D --> E[Comparison with theoretical behavior]
```

## Selected simulation observations

| Circuit | Engineering result recorded in reports |
| --- | --- |
| Inverting amplifier | Gain approximately −5.1 |
| Noninverting amplifier | Predicted gain +6.1 |
| Inverting adder | −10 V for a combined 10 V input |
| Darlington pair | Approximate emitter/base current ratio of 11,000 |
| CMOS logic | Approximately 0 V and 5 V output levels |
| Four-bit DAC | 0.625 V step magnitude; −9.375 V full-code output |
| BiCMOS inverter | Low output 0.434 V; high output 4.485 V |

## Transistor-level digital logic

The CMOS laboratory examines complementary pull-up and pull-down networks and the relationship between transistor conduction and logic output.

```mermaid
flowchart TD
    V[Supply] --> P[PMOS pull-up]
    P --> Y[Logic output]
    Y --> N[NMOS pull-down]
    N --> G[Ground]
    A[Input signals] -.-> P
    A -.-> N
```

| A | B | NOR | OR | NAND | AND |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 1 |

## Mixed-signal systems

```mermaid
flowchart LR
    D[Digital code] --> DAC[Weighted DAC]
    DAC --> A[Analog voltage]
    A --> C[Comparator thresholds]
    C --> T[Thermometer-style output]
```

The mixed-signal work connects binary-weighted voltage conversion, threshold detection and op-amp feedback. Oscillator experiments examine the effect of resistor values on RC timing and frequency.

## Technical skills

- Operational amplifier feedback and gain analysis
- DC operating-point and transient response interpretation
- BJT current amplification and biasing
- CMOS and BiCMOS transistor-level logic
- Digital-to-analog conversion and comparator circuits
- Oscillator frequency and threshold analysis
- Comparison of theoretical predictions and recorded simulation measurements

## Repository organization

Each report folder contains a focused technical summary, explanatory diagrams and relevant reported results. Diagrams are conceptual illustrations; values are taken from the supplied laboratory reports, not from a new simulation run.

## Academic context

Rouda Alawadhi — Computer Engineering, American University of Sharjah. Laboratory work completed with Mariam Al Nuaimi. This portfolio summarizes the five supplied reports; original assessment sheets, student identifiers and unredacted screenshots are kept private.
