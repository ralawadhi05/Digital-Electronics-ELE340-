# Report 05 — BiCMOS Inverter

## Design overview
The BiCMOS inverter combines MOS control circuitry and bipolar transistor switching. The pulse-response study compares input and output voltage levels and transistor conduction states.

```mermaid
flowchart LR
    I[Digital input] --> M[CMOS control stage]
    M --> B[Bipolar output stage]
    B --> O[Inverted output]
```

## Recorded simulation results
| Parameter | Voltage |
|---|---:|
| Input low | 0 V |
| Input high | 5 V |
| Output low | 0.43435 V |
| Output high | 4.48467 V |

## Theoretical switching states
| Input | T1 | T2 | T3 | T4 | Ideal output |
|---|---|---|---|---|---|
| 0 V | ON | OFF | ON | OFF | 5 V |
| 5 V | OFF | ON | OFF | ON | 0 V |

The recorded output demonstrates inversion with nonideal output voltage levels, illustrating the difference between ideal logic states and transistor-level circuit behavior.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
