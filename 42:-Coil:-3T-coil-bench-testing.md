Here are steps to test coil(s) on the bench to see if they are properly tuned and matched. Please refer to [the schematics](https://github.com/fahsuanlin/labmanual/wiki/41.-Coil:-3T-coil-schematics) for components.

## Resonance frequency tuning

Changing the capacitor value on the coil with switches SW1 and SW2 off can change the resonance frequency. Here we use the double probe to measure S12.

[![Video demo](https://github.com/fahsuanlin/labmanual/blob/master/images/coil_tuning.png)](https://drive.google.com/file/d/1StqJwQycTzeJRBOxIA8UMymn4baw3u3W/view?usp=sharing)

## Pre-amplifier decoupling
Turning on switches SW1 and SW2 connects the coil with the pre-amplifier via the impedance matching network. A characteristic "M" shape waveform will be shown in the S21 plot when the coil is matched to the low input-impedance pre-amplifier.

[![Video demo](https://github.com/fahsuanlin/labmanual/blob/master/images/coil_preamp_matching.png)](https://drive.google.com/file/d/1NofRST2D2_wINmvueHl9cOuROYe1AY-4/view?usp=sharing)

## Overlapping coils to reduce the mutual coupling
Appropriate overlapping between the neighboring coils is the most common approach to reduce the mutual inductance of neighboaring coils. In this demo, we first turned off SW1 and SW2. Then the distance between two coils was adjusted until the S21 plot shows a nice peak.

[![Video demo](https://github.com/fahsuanlin/labmanual/blob/master/images/coil_overlapping.png)](https://drive.google.com/file/d/1v6NJLv4arA76gZk1VTXTQwooH-J1p50J/view?usp=sharing)



## Testing two coils on tuning and matching
With separately tuned and matched coils, connect both of them to the pre-amplifier. Turn on and off SW1 and SW2 switches to make sure that both coils are tuned (SW1 and SW2 off; single peak S12), decoupled between each other (SW1 and SW2 off; single peak S12), and matched (SW1 and SW2 on; M-shape S12).

[![Video demo](https://github.com/fahsuanlin/labmanual/blob/master/images/coil_preamp_overlapping_matching.png)](https://drive.google.com/file/d/14_YsfJlf_e3SzKQQXsoPXov67f7VG7RG/view?usp=sharing)

