---
title: 'Expt. 3 — Two Rotor System'
description: 'Natural frequency of torsional vibrations of a two rotor system, theoretical vs experimental.'
pubDate: 'December 15 2026'
expt: 3
tags: ['Lab-Record', 'Vibrations']
category: 'Dynamics of Machines'
---

## Aim

To determine the natural frequency of torsional vibrations of a two rotor system.

## Apparatus

Universal vibration apparatus.

**Instruments, tools and accessories**

1. Steel shaft
2. Rotor discs
3. Vernier caliper
4. Steel rule
5. Stop watch
6. Spanner

## Procedure

1. Fix the steel shaft to the apparatus and attach a rotor disc at each end.
2. Measure the diameter and length of the shaft.
3. Twist the two rotors in opposite directions and release them. The rotors vibrate torsionally as the shaft twists and untwists repeatedly due to its torsional stiffness.
4. Record the time taken for a fixed number of oscillations using a stop watch.
5. Repeat the observations and calculate the average time.

## Diagram

**Fig 1: Two rotor system.** Rotor A (mass $M_A$, radius of gyration $K_A$) and rotor B (mass $M_B$, radius of gyration $K_B$) at the two ends of a shaft of diameter $d$ and length $L$.

**Fig 2: Torsional vibration of two rotor system.**

- **(a)** Rotors A and B a distance $L$ apart on the shaft.
- **(b)** Mode shape: the rotors twist in opposite directions, so the angle of twist varies linearly along the shaft and passes through zero at the node $N$. The node divides the shaft into lengths $L_A$ and $L_B$.
- **(c)** Equivalent single rotor system for rotor A: shaft of length $L_A$ fixed at the node.
- **(d)** Equivalent single rotor system for rotor B: shaft of length $L_B$ fixed at the node.

## Nomenclature

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $d$ | Diameter of shaft | m |
| $L$ | Length of shaft between the rotors | m |
| $L_A$, $L_B$ | Distance of rotor A, B from the node | m |
| $G$ | Modulus of rigidity of the shaft | N/m² |
| $J$ | Polar moment of inertia of the shaft | m⁴ |
| $M_A$, $M_B$ | Mass of rotor A, B | kg |
| $R_A$, $R_B$ | Radius of rotor A, B | m |
| $K_A$, $K_B$ | Radius of gyration of rotor A, B | m |
| $m_a$ | Each of the two attached masses on rotor B | kg |
| $r_a$ | Radius at which the attached masses are fixed | m |
| $I_A$, $I_B$ | Mass moment of inertia of rotor A, B | kg·m² |
| $N$ | Number of oscillations | — |
| $t_N$ | Time taken for $N$ oscillations | s |
| $f_{th}$ | Theoretical natural frequency | Hz |
| $f_{exp}$ | Experimental natural frequency | Hz |

## Specifications

| Quantity | Value |
| --- | --- |
| Modulus of rigidity, $G$ | 80 GPa |
| Diameter of shaft, $d$ | 3 mm |
| Length of shaft, $L$ | 1.05 m |
| Rotor A: mass $M_A$, radius $R_A$ | 3.12 kg, 112.5 mm |
| Rotor B: mass $M_B$, diameter $D_B$ | 2.035 kg, 190 mm |
| Attached masses on rotor B: $m_a$ (each), $r_a$ | 0.25 kg, 127 mm |

## Formulae

$$
J = \frac{\pi d^4}{32} \quad \text{(m}^4\text{)}
$$

$$
K = \frac{R}{\sqrt{2}} \quad \text{(m)}
$$

$$
I_A = M_A K_A^2, \qquad I_B = M_B K_B^2 + 2 m_a r_a^2 \quad \text{(kg·m}^2\text{)}
$$

Both rotors vibrate at the same frequency, so the node is where the two equivalent single rotor systems have equal frequencies:

$$
I_A L_A = I_B L_B, \qquad L_A + L_B = L \quad \Rightarrow \quad L_A = \frac{I_B L}{I_A + I_B}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{GJ}{I_A L_A}} = \frac{1}{2\pi}\sqrt{\frac{GJ}{I_B L_B}} \quad \text{(Hz)}
$$

$$
f_{exp} = \frac{N}{t_N} \quad \text{(Hz)}
$$

$$
\text{Deviation} = \frac{\lvert f_{th} - f_{exp} \rvert}{f_{th}} \times 100\%
$$

## Observations

$N = 5$ oscillations.

| S.No | Rotor A | Rotor B | $t_N$ Trial 1 (s) | $t_N$ Trial 2 (s) | $t_N$ Trial 3 (s) | $t_N$ Mean (s) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Clockwise | Anticlockwise | 3.41 | 3.63 | 3.56 | 3.533 |
| 2 | Anticlockwise | Clockwise | 3.75 | 3.50 | 3.12 | 3.457 |

## Calculations

### Polar moment of inertia

$$
J = \frac{\pi \times (0.003)^4}{32} = 7.952 \times 10^{-12} \text{ m}^4
$$

$$
GJ = 80 \times 10^9 \times 7.952 \times 10^{-12} = 0.6362 \text{ N·m}^2
$$

### Rotor A

$$
K_A = \frac{0.1125}{\sqrt{2}} = 0.07955 \text{ m}
$$

$$
I_A = 3.12 \times (0.07955)^2 = 0.01974 \text{ kg·m}^2
$$

### Rotor B

$$
K_B = \frac{0.095}{\sqrt{2}} = 0.06718 \text{ m}
$$

$$
I_B = 2.035 \times (0.06718)^2 + 2 \times 0.25 \times (0.127)^2 = 0.009184 + 0.008065 = 0.01725 \text{ kg·m}^2
$$

### Position of the node

$$
L_A = \frac{0.01725 \times 1.05}{0.01974 + 0.01725} = 0.4897 \text{ m}
$$

$$
L_B = 1.05 - 0.4897 = 0.5603 \text{ m}
$$

### Theoretical frequency

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{0.6362}{0.4897 \times 0.01974}} = 1.291 \text{ Hz}
$$

Check using rotor B:

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{0.6362}{0.5603 \times 0.01725}} = 1.291 \text{ Hz}
$$

### Experimental frequency and deviation

$$
f_{exp_1} = \frac{5}{3.533} = 1.415 \text{ Hz}, \qquad \text{Deviation}_1 = \frac{\lvert 1.291 - 1.415 \rvert}{1.291} \times 100 = 9.60\%
$$

$$
f_{exp_2} = \frac{5}{3.457} = 1.446 \text{ Hz}, \qquad \text{Deviation}_2 = \frac{\lvert 1.291 - 1.446 \rvert}{1.291} \times 100 = 12.01\%
$$

## Results

| S.No | Rotor A / Rotor B | $f_{th}$ (Hz) | $f_{exp}$ (Hz) | Deviation (%) |
| --- | --- | --- | --- | --- |
| 1 | CW / ACW | 1.291 | 1.415 | 9.60 |
| 2 | ACW / CW | 1.291 | 1.446 | 12.01 |

Node position: $L_A = 0.490$ m from rotor A, $L_B = 0.560$ m from rotor B.

## Conclusions

- The two rotors vibrate in opposite directions at a single natural frequency, with a node 0.490 m from rotor A. The node lies closer to rotor A because rotor A has the larger moment of inertia.
- The experimental frequency is 9.6–12.0% higher than the theoretical frequency in both runs. Reversing the starting directions makes no real difference: the two mean times differ by only 2%, which is within the scatter between trials.
- As in the single rotor experiment with the same 3 mm shaft, the measured frequency is consistently higher than predicted. This points to a systematic error, most likely in the shaft diameter ($J \propto d^4$), the effective length at the chucks, or the assumed value of $G$, plus stopwatch reaction time over only 5 oscillations.

## Precautions

- Handle the equipment carefully.
- Twist the rotors through small angles only.
- Tighten the rotors and attached masses firmly before starting.
- Conduct the experiment within the permissible limits of the apparatus.
