# Fully differential op amp and current mirrors in SKY130

A telescopic cascode op amp with common-mode feedback, plus three current mirrors and three common-source amplifiers. Designed in the open SKY130 (130 nm) process with Cadence Virtuoso and Spectre.

![Op amp schematic](images/opamp_schematic.png)

## Op amp results

Schematic-level simulation, 2.5 V supply, 1 pF on each output.

| Quantity | Result | Target | How it was found |
| --- | --- | --- | --- |
| DC gain | 72.6 dB | 70 to 80 dB | AC simulation |
| DC gain, hand check | 73.0 dB | 70 to 80 dB | Gm x (RN \|\| RP) |
| Tail current | 552.7 uA | - | DC simulation |
| Slew rate | 0.55 V/ns | 0.5 V/ns | Calculated from tail current |
| Differential swing | About 2.6 V peak to peak | 2 V | Headroom estimate |

![Gain and phase against frequency](images/gain_and_phase.png)

## What I fixed

The starting design reached only 40.9 dB. These changes raised it to 72.6 dB:

1. Added the missing bias voltages for the PMOS gates and NMOS cascodes.
2. Moved the NMOS cascode bulk connections from the drains to VSS.
3. Took the outputs from the cascode drains instead of their sources.
4. Removed a DC source that fought the common-mode feedback loop.
5. Lengthened and resized the devices.

## Current mirrors

Results for the 1x output at a 10 uA reference.

| Mirror | Output impedance | Accuracy | Compliance voltage |
| --- | --- | --- | --- |
| Simple | 1.945 Mohm | 95.3% | 0.386 V |
| Cascode | 46.99 Mohm | 99.95% | 1.409 V |
| High-swing cascode | 195.6 Mohm | 99.56% | 0.508 V |

The high-swing mirror needs about 1.1 V at its output to stay above 99% accuracy.

![Accuracy of the high-swing cascode mirror against output voltage](images/mirror_accuracy.png)

## Common-source amplifiers

| Load | Gain | Pole |
| --- | --- | --- |
| 5 kohm resistor | 11.59 dB | 37.6 MHz |
| PMOS diode | 5.27 dB | 89.5 MHz |
| NMOS diode | 4.66 dB | 400 MHz |

Hand-calculated gain matched simulation within 0.02 dB.

## Limits and next steps

- The common-mode feedback uses an ideal voltage-controlled source, not a transistor circuit.
- Slew rate and swing still need a transient simulation.
- Phase margin looks low on the AC plot. Next: measure it and improve the stability.
- There is no layout yet, and no corner or Monte Carlo results.
