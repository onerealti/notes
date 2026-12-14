---
title: 'Expt. 2 — Single Rotor System'
description: 'Natural frequency of torsional vibrations of a single rotor system, theoretical vs experimental.'
pubDate: 'December 15 2026'
tags: ['Lab-Record', 'Vibrations']
category: 'Dynamics of Machines'
---

## Aim

To determine the natural frequency of torsional vibrations of a single rotor system.

## Apparatus

Universal vibration apparatus.

**Instruments, tools and accessories**

1. Vernier calipers
2. Thread
3. Steel rule
4. Stop watch
5. Spanner

## Procedure

1. The shaft diameter was measured using a vernier caliper.
2. The length of the shaft was measured using a steel rule.
3. The diameter and mass of the disc were measured.
4. The disc was mounted at the free end of the shaft using a spanner.
5. The shaft was twisted through a small angle and released.
6. The time taken for a fixed number of oscillations was measured using a stop watch.
7. The experiment was repeated, and the average time was calculated.

## Diagram

**Fig: Single rotor system.** A cylindrical shaft fixed to a wall on the left, with a rotor attached at the right end along the centreline.

**Fig: Torsional vibration of single rotor system.** Shaft of length $l$ fixed at $A$ with the rotor disc at $B$. The mode shape below it is a triangle: a node at $A$ and amplitude $a$ at $B$.

## Nomenclature

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $d$ | Diameter of shaft | m |
| $L$ | Length of the shaft | m |
| $D$ | Diameter of the disc | m |
| $M$ | Mass of the disc | kg |
| $G$ | Modulus of rigidity of the shaft | N/m² |
| $J$ | Polar moment of inertia of the shaft | m⁴ |
| $k$ | Stiffness of spring | N·m |
| $I$ | Mass moment of inertia of disc | kg·m² |
| $K$ | Radius of gyration of the disc | m |
| $N$ | Number of oscillations made by the shaft | — |
| $t_N$ | Time taken for $N$ oscillations | s |
| $f_{exp}$ | Experimental natural frequency | Hz |
| $f_{th}$ | Theoretical natural frequency | Hz |

## Specifications

| Quantity | Value |
| --- | --- |
| Modulus of rigidity, $G$ | 80 GPa |
| Mass of disc, $M$ | 2.825 kg |
| Diameter of disc, $D$ | 240 mm |
| Diameter of shaft, $d$ | 3 mm |

## Formulae

$$
G = 80 \text{ GPa} = 80 \times 10^9 \quad \text{(N/m}^2\text{)}
$$

$$
J = \frac{\pi d^4}{32} \quad \text{(m}^4\text{)}
$$

$$
K = \frac{D}{2\sqrt{2}} \quad \text{(m)}
$$

$$
I = MK^2 \quad \text{(kg·m}^2\text{)}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{GJ}{LI}} \quad \text{(Hz)}
$$

$$
f_{exp} = \frac{N}{t_N} \quad \text{(Hz)}
$$

$$
\text{Deviation} = \frac{\lvert f_{th} - f_{exp} \rvert}{f_{th}} \times 100\%
$$

## Observations

| S.No | $L$ (m) | $N$ | $t_N$ Trial 1 (s) | $t_N$ Trial 2 (s) | $t_N$ Trial 3 (s) | $t_N$ Avg (s) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.355 | 5 | 2.97 | 2.84 | 2.69 | 2.83 |
| 2 | 0.268 | 5 | 2.50 | 2.56 | 2.47 | 2.51 |
| 3 | 0.215 | 5 | 2.12 | 2.37 | 2.35 | 2.28 |

## Calculations

### Common values

$$
G = 80 \times 10^9 \text{ N/m}^2
$$

$$
J = \frac{\pi}{32}(0.003)^4 = 7.95 \times 10^{-12} \text{ m}^4
$$

$$
K = \frac{0.24}{2\sqrt{2}} = 0.084 \text{ m}
$$

$$
I = 2.825 \times (0.084)^2 = 0.019 \text{ kg·m}^2
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{80 \times 10^9 \times 7.95 \times 10^{-12}}{L \times 0.019}} = \frac{0.92}{\sqrt{L}} \text{ Hz}
$$

### For L = 0.355 m

$$
f_{th_1} = \frac{1}{2\pi}\sqrt{\frac{80 \times 10^9 \times 7.95 \times 10^{-12}}{0.355 \times 0.019}} = 1.54 \text{ Hz}
$$

$$
f_{exp_1} = \frac{5}{2.83} = 1.76 \text{ Hz}
$$

$$
\text{Deviation}_1 = \frac{\lvert 1.54 - 1.76 \rvert}{1.54} \times 100 = 14.2\%
$$

### For L = 0.268 m

$$
f_{th_2} = \frac{1}{2\pi}\sqrt{\frac{80 \times 10^9 \times 7.95 \times 10^{-12}}{0.268 \times 0.019}} = 1.77 \text{ Hz}
$$

$$
f_{exp_2} = \frac{5}{2.51} = 1.99 \text{ Hz}
$$

$$
\text{Deviation}_2 = \frac{\lvert 1.77 - 1.99 \rvert}{1.77} \times 100 = 12.42\%
$$

### For L = 0.215 m

$$
f_{th_3} = \frac{1}{2\pi}\sqrt{\frac{80 \times 10^9 \times 7.95 \times 10^{-12}}{0.215 \times 0.019}} = 1.98 \text{ Hz}
$$

$$
f_{exp_3} = \frac{5}{2.28} = 2.19 \text{ Hz}
$$

$$
\text{Deviation}_3 = \frac{\lvert 1.98 - 2.19 \rvert}{1.98} \times 100 = 10.6\%
$$

## Results

| S.No | $L$ (m) | $f_{th}$ (Hz) | $f_{exp}$ (Hz) | Deviation (%) |
| --- | --- | --- | --- | --- |
| 1 | 0.355 | 1.54 | 1.76 | 14 |
| 2 | 0.268 | 1.77 | 1.99 | 12.42 |
| 3 | 0.215 | 1.98 | 2.19 | 10.60 |

## Discussion

The deviations in frequency are found to be in close range, within 10%. This means the experimental results are fair and precise. Lower deviation values are preferred for more accurate results.

## Precautions

- Handle equipment carefully.
- Avoid higher values of experimental parameters.
- Conduct the experiment within permissible limits.
