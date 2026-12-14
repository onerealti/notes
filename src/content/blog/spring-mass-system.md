---
title: 'Expt. 1 — Spring Mass System'
description: 'Natural frequency of longitudinal vibrations of a spring–mass system, theoretical vs experimental.'
pubDate: 'December 15 2026'
expt: 1
tags: ['Lab-Record', 'Vibrations']
category: 'Dynamics of Machines'
---

## Aim

To determine the natural frequency of longitudinal vibrations of a spring–mass system.

## Apparatus

Universal vibration apparatus.

**Instruments, tools and accessories**

1. Tension spring
2. Masses
3. Steel rule
4. Stop watch

## Procedure

1. Set up the apparatus as shown in the diagram.
2. Attach the spring to the main frame.
3. Measure the initial length of the spring using a steel rule.
4. Place a known mass in the weight pan.
5. Let the spring come to rest and measure its final length.
6. Pull the mass down slightly and release it. Record the time taken for a fixed number of oscillations using a stop watch.
7. Repeat for different masses.

## Diagram

**Fig: Spring mass system.** 1. Main frame, 2. Bolt, 3. Lock nut, 4. Weight pan, 5. Spring, 6. Weight set, 7. Weight-pan hanger.

**Fig: Static deflection of spring.** Rigid support, spring, mass, static deflection $\delta_{st}$.

**Fig: Longitudinal vibration.** The mass oscillates about the mean position between two extreme positions.

## Nomenclature

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $L_i$ | Initial length of the spring | m |
| $L_f$ | Final length of the spring | m |
| $\delta$ | Deflection of the spring | m |
| $m$ | Mass added in weight pan | kg |
| $g$ | Acceleration due to gravity | m/s² |
| $k$ | Stiffness of the spring | N/m |
| $f_{th}$ | Theoretical natural frequency | Hz |
| $N$ | Number of oscillations | — |
| $t_N$ | Time taken for $N$ oscillations | s |
| $f_{exp}$ | Experimental natural frequency | Hz |

## Formulae

$$
\delta = L_f - L_i \quad \text{(m)}
$$

$$
k = \frac{mg}{\delta} \quad \text{(N/m)}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{k}{m}} \quad \text{(Hz)}
$$

$$
f_{exp} = \frac{N}{t_N} \quad \text{(Hz)}
$$

$$
\text{Deviation} = \frac{f_{th} - f_{exp}}{f_{th}} \times 100\%
$$

## Observations

$g = 9.81$ m/s², $N = 10$ oscillations.

| S.No | $m$ (kg) | $L_i$ (m) | $L_f$ (m) | $t_N$ Trial 1 (s) | $t_N$ Trial 2 (s) | $t_N$ Trial 3 (s) | $t_N$ Mean (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 | 0.110 | 0.138 | 3.40 | 3.60 | 3.72 | 3.573 |
| 2 | 4 | 0.110 | 0.150 | 4.03 | 4.09 | 4.24 | 4.120 |
| 3 | 5 | 0.110 | 0.158 | 4.44 | 4.56 | 4.78 | 4.593 |

## Calculations

### For 3 kg

$$
\delta = 0.138 - 0.110 = 0.028 \text{ m}
$$

$$
k = \frac{3 \times 9.81}{0.028} = 1051.07 \text{ N/m}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{1051.07}{3}} = 2.979 \text{ Hz}
$$

$$
f_{exp} = \frac{10}{3.573} = 2.799 \text{ Hz}
$$

$$
\text{Deviation} = \frac{2.979 - 2.799}{2.979} \times 100 = 6.04\%
$$

### For 4 kg

$$
\delta = 0.150 - 0.110 = 0.040 \text{ m}
$$

$$
k = \frac{4 \times 9.81}{0.040} = 981.00 \text{ N/m}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{981.00}{4}} = 2.492 \text{ Hz}
$$

$$
f_{exp} = \frac{10}{4.120} = 2.427 \text{ Hz}
$$

$$
\text{Deviation} = \frac{2.492 - 2.427}{2.492} \times 100 = 2.61\%
$$

### For 5 kg

$$
\delta = 0.158 - 0.110 = 0.048 \text{ m}
$$

$$
k = \frac{5 \times 9.81}{0.048} = 1021.88 \text{ N/m}
$$

$$
f_{th} = \frac{1}{2\pi}\sqrt{\frac{1021.88}{5}} = 2.275 \text{ Hz}
$$

$$
f_{exp} = \frac{10}{4.593} = 2.177 \text{ Hz}
$$

$$
\text{Deviation} = \frac{2.275 - 2.177}{2.275} \times 100 = 4.31\%
$$

## Results

| S.No | $m$ (kg) | $k$ (N/m) | $f_{th}$ (Hz) | $f_{exp}$ (Hz) | Deviation (%) |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 1051.07 | 2.979 | 2.799 | 6.04 |
| 2 | 4 | 981.00 | 2.492 | 2.427 | 2.61 |
| 3 | 5 | 1021.88 | 2.275 | 2.177 | 4.31 |

## Conclusions

- The experimental frequency is 2.6–6.0% lower than the theoretical frequency for all three masses.
- The main reason is that the formula ignores the mass of the spring itself. A common correction adds about one third of the spring's mass to $m$, which lowers $f_{th}$ towards the measured value.
- Reading the spring length is the next largest source of error: 1 mm on a 28 mm deflection is already a 3.6% change in $k$. This is also why $k$ differs slightly between loads, although it is the same spring.
- As expected, the natural frequency falls as the mass increases.

## Precautions

- Wear safety shoes.
- Handle instruments and tools carefully.
- Keep a safe distance while the system is oscillating.
- Read the spring length at eye level to avoid parallax.
