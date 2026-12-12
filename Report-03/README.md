# Report 03 — CMOS Applications

## Design overview
Transistor-level CMOS circuits are examined through inverter transfer characteristics, pulse response, switching current and binary DC analysis.

```mermaid
flowchart TD
    VDD[5 V supply] --> P[PMOS pull-up network]
    P --> O[Output node]
    O --> N[NMOS pull-down network]
    N --> GND[Ground]
    I[Logic inputs] -.-> P
    I -.-> N
```

## CMOS inverter
The report records an input pulse of 0–5 V and an output swing of approximately 0–5 V. The transfer curve identifies a high-output region at approximately 0–1.5 V input and a low-output region at approximately 2–5 V input. PMOS source current is concentrated around switching transitions and is nearly zero between them in the recorded simulation.

## Logic gate behavior
The reported DC simulations produce the following logical outputs.

| A | B | NOR | OR | NAND | AND |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 1 |

NOR uses series PMOS and parallel NMOS devices; NAND uses parallel PMOS and series NMOS devices. An inverter following NOR or NAND produces OR or AND respectively.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
