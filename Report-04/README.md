# Report 04 — Op-Amp Applications

## Binary-weighted DAC
A four-bit inverting DAC uses a 5 V reference and 1 kΩ feedback resistance. The output changes by 0.625 V in magnitude for each code increment.

| Digital input | Reported output |
|---|---:|
| 0000 | 0 V |
| 0001 | −0.625 V |
| 0101 | −3.125 V |
| 1010 | −6.25 V |
| 1111 | −9.375 V |

```mermaid
flowchart LR
    D[4-bit digital input] --> W[Binary-weighted resistor network]
    W --> A[Inverting summing amplifier]
    A --> O[Analog output]
```

## Comparator threshold circuit
Four comparator outputs encode the input as a thermometer-style sequence rather than a conventional binary number.

| Input | Reported output code |
|---:|---|
| 0.9 V | 0000 |
| 1.1 V | 0001 |
| 2.1 V | 0011 |
| 3.1 V | 0111 |
| 4.1 V | 1111 |

## Square-wave generator
A feedback divider sets the switching thresholds, while the RC network governs charging and discharging.

```mermaid
flowchart LR
    A[Op-amp output] --> R[RC timing network]
    R --> C[Capacitor voltage]
    C --> S[Op-amp comparator]
    A --> F[Positive feedback divider]
    F --> S
    S --> A
```

| Test | R | R1 | Calculated frequency in report |
|---|---:|---:|---:|
| 1 | 5.1 kΩ | 4.3 kΩ | 2.373 kHz |
| 2 | 5.1 kΩ | 5.1 kΩ | 2.734 kHz |
| 3 | 5.6 kΩ | 4.3 kΩ | 2.161 kHz |

All tests use C = 100 nF and R2 = 1.1 kΩ. Increasing R1 reduces the feedback fraction and raises the predicted frequency; increasing the timing resistance lowers it.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
