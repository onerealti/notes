---
title: 'Expt. 2 — Single Rotor System'
description: 'Natural frequency of torsional vibrations of a single rotor system, theoretical vs experimental.'
pubDate: 'December 15 2026'
expt: 2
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

1. Measure the shaft diameter using a vernier caliper.
2. Measure the length of the shaft using a steel rule.
3. Measure the diameter and mass of the disc.
4. Mount the disc at the free end of the shaft using a spanner.
5. Twist the shaft through a small angle and release it.
6. Record the time taken for a fixed number of oscillations using a stop watch.
7. Repeat the experiment and calculate the average time.

## Diagram

**Fig: Single rotor system.** A shaft fixed to a wall at one end, with a rotor (disc) attached at the free end.

**Fig: Torsional vibration of single rotor system.** Shaft of length $L$ fixed at $A$ with the rotor at $B$. The angle of twist varies linearly along the shaft: zero at the fixed end $A$ (the node) and maximum, $a$, at the rotor $B$.

## Nomenclature

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $d$ | Diameter of shaft | m |
| $L$ | Length of the shaft | m |
| $D$ | Diameter of the disc | m |
| $M$ | Mass of the disc | kg |
| $G$ | Modulus of rigidity of the shaft | N/m² |
| $J$ | Polar moment of inertia of the shaft | m⁴ |
| $I$ | Mass moment of inertia of the disc | kg·m² |
| $K$ | Radius of gyration of the disc | m |
| $N$ | Number of oscillations | — |
| $t_N$ | Time taken for $N$ oscillations | s |
| $f_{th}$ | Theoretical natural frequency | Hz |
| $f_{exp}$ | Experimental natural frequency | Hz |

## Specifications

| Quantity | Value |
| --- | --- |
| Modulus of rigidity, $G$ | 80 GPa |
| Mass of disc, $M$ | 2.825 kg |
| Diameter of disc, $D$ | 240 mm |
| Diameter of shaft, $d$ | 3 mm |

## Formulae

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

$N = 5$ oscillations.

| S.No | $L$ (m) | $t_N$ Trial 1 (s) | $t_N$ Trial 2 (s) | $t_N$ Trial 3 (s) | $t_N$ Mean (s) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.355 | 2.97 | 2.84 | 2.69 | 2.833 |
| 2 | 0.268 | 2.50 | 2.56 | 2.47 | 2.510 |
| 3 | 0.215 | 2.12 | 2.37 | 2.35 | 2.280 |

## Calculations

### Common values

$$
J = \frac{\pi \times (0.003)^4}{32} = 7.952 \times 10^{-12} \text{ m}^4
$$

$$
K = \frac{0.240}{2\sqrt{2}} = 0.08485 \text{ m}
$$

$$
I = 2.825 \times (0.08485)^2 = 0.02034 \text{ kg·m}^2
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{80 \times 10^9 \times 7.952 \times 10^{-12}}{L \times 0.02034}} = \frac{0.8901}{\sqrt{L}} \text{ Hz}
$$

### For L = 0.355 m

$$
f_{th} = \frac{0.8901}{\sqrt{0.355}} = 1.494 \text{ Hz}
$$

$$
f_{exp} = \frac{5}{2.833} = 1.765 \text{ Hz}
$$

$$
\text{Deviation} = \frac{\lvert 1.494 - 1.765 \rvert}{1.494} \times 100 = 18.14\%
$$

### For L = 0.268 m

$$
f_{th} = \frac{0.8901}{\sqrt{0.268}} = 1.719 \text{ Hz}
$$

$$
f_{exp} = \frac{5}{2.510} = 1.992 \text{ Hz}
$$

$$
\text{Deviation} = \frac{\lvert 1.719 - 1.992 \rvert}{1.719} \times 100 = 15.88\%
$$

### For L = 0.215 m

$$
f_{th} = \frac{0.8901}{\sqrt{0.215}} = 1.920 \text{ Hz}
$$

$$
f_{exp} = \frac{5}{2.280} = 2.193 \text{ Hz}
$$

$$
\text{Deviation} = \frac{\lvert 1.920 - 2.193 \rvert}{1.920} \times 100 = 14.22\%
$$

## Results

| S.No | $L$ (m) | $f_{th}$ (Hz) | $f_{exp}$ (Hz) | Deviation (%) |
| --- | --- | --- | --- | --- |
| 1 | 0.355 | 1.494 | 1.765 | 18.14 |
| 2 | 0.268 | 1.719 | 1.992 | 15.88 |
| 3 | 0.215 | 1.920 | 2.193 | 14.22 |

## Conclusions

- The natural frequency increases as the shaft gets shorter, as $f_{th} \propto 1/\sqrt{L}$ predicts.
- The experimental frequency is 14–18% higher than the theoretical frequency for all three lengths. Because it is consistently higher, the cause is a systematic error, not friction (friction would not raise the frequency).
- The most likely causes are:
  - **Shaft diameter:** $J \propto d^4$, so a 1% error in $d$ gives about a 2% error in frequency. A shaft only 0.2 mm thicker than 3 mm would explain most of the gap.
  - **Effective length:** the clamp does not hold the shaft at a perfectly sharp point, so the twisting length differs from the measured $L$.
  - **Assumed $G$:** 80 GPa is a handbook value, not measured for this shaft.
  - **Timing:** with only 5 oscillations in about 2.5 s, a stopwatch reaction error of ±0.2 s changes $f_{exp}$ by about 8%. Timing 20 or more oscillations would reduce this.

## Precautions

- Handle the equipment carefully.
- Twist the rotor through a small angle only.
- Tighten the disc and chuck firmly before starting.
- Conduct the experiment within the permissible limits of the apparatus.
