# Report 02 — BJT Darlington Pair

## Design overview
A DC operating-point study compares a single BJT emitter follower with a two-transistor Darlington configuration.

```mermaid
flowchart LR
    IN[Base input] --> Q1[First BJT]
    Q1 -->|Emitter drives base| Q2[Second BJT]
    Q2 --> OUT[Emitter output]
```

## Recorded simulation analysis

| Parameter | Single BJT | Darlington pair |
|---|---:|---:|
| Input base current | 45.1265 µA | 304.318 nA |
| Output emitter current | 4.70819 mA | 3.34706 mA |
| Base-to-emitter voltage | 0.78264 V | 1.42685 V |
| Approximate emitter/base current ratio | 104.33 | 10,998.56 |

The report compares the Darlington current ratio with the approximate product of individual transistor gains (about 10,792). The pair demonstrates substantial current amplification, with the combined base-emitter drop equal to the sum of both junction drops.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
