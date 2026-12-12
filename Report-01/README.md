# Report 01 — Operational Amplifiers

## Design overview
Four op-amp circuits demonstrate feedback, amplification, summation and integration.

| Configuration | Design parameters | Reported result |
|---|---|---|
| Inverting amplifier | 1 kΩ input, 5.1 kΩ feedback | Gain −5.1, 180° phase shift |
| Noninverting amplifier | 1 kΩ ground, 5.1 kΩ feedback | Theoretical gain +6.1 |
| Inverting adder | Equal 50 kΩ resistors | −10 V for a 10 V input sum |
| Practical integrator | 15 kΩ input, 47 nF feedback capacitor, 30 kΩ parallel feedback | Pulse-to-ramp conversion |

## Feedback architecture

```mermaid
flowchart LR
    I[Input signal] --> R[Input network]
    R --> S[Summing node]
    S --> A[Operational amplifier]
    A --> O[Output]
    O --> F[Feedback network]
    F --> S
```

## Engineering analysis
The inverting amplifier follows the resistor-ratio gain law, while the noninverting configuration adds unity gain. The adder illustrates supply-limited behavior: an ideal −18 V output becomes approximately −14.58 V in the recorded simulation with ±15 V supplies.

The practical integrator uses a parallel feedback resistor to provide a DC feedback path. Its input resistance and capacitance give an RC time constant of 0.705 ms.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
