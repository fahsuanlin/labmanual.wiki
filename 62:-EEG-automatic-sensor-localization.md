Automatic determine the locations of EEG scalp sensors using 10-20 system using scalp mesh extracted from MRI. Refer to [wiki](https://en.wikipedia.org/wiki/10%E2%80%9320_system_(EEG)) for the definition of electrodes in the 10-20 system.

## 1. Determine the landmarks
Four landmarks are needed: LPA, RPA, Nasion, Inion. These four landmarks can be manually localized with the procedure below.

**NOTE:** etc_render_fsbrain can open an electrode/sensor localization GUI by pressing the <kbd>b</kbd> key.

[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_1020_LPANasion.png]]

[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_1020_RPAInion.png]]


## 2. Automatic determination of sensor locations on the scalp

Given the four landmarks, sensors in [Modified Combinatorial Nomenclature](https://en.wikipedia.org/w/index.php?title=Modified_Combinatorial_Nomenclature&action=edit&redlink=1) (MCN) high-definition EEG can be marked automatically. [[This script file](https://github.com/fahsuanlin/labmanual/blob/master/scripts/eeg_auto1020_072922.m)] defines 61 sensors over the scalp.

In this script, a variable `sensor` with field named `coords` must be provided in the file (sensor_landmarks.mat in this example). The (x,y,z) coordinates of LPA, Nasion, RPA, and Inion are at the following:

  sensor.coords(1,:): coordinates for LPA
  sensor.coords(2,:): coordinates for Nasion
  sensor.coords(3,:): coordinates for RPA
  sensor.coords(4,:): coordinates for Inion

Successful localization will show the electrodes and arcs over the scalp in electrode localization. The coordinates and names of electrodes and four landmarks will be stored in variables `p` and `labels`, respectively. Both will be saved in a matlab mat file (eeg_auto1020_077922.mat in this example).

The arcs are auxiliary guides for placing electrodes.
[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_1020_arc.png]]

All 63 electrodes and 4 landmarks.
[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_1020_electrodes.png]]

The GUI for all 63 electrodes and 4 landmarks.
[[https://github.com/fahsuanlin/labmanual/blob/master/images/eeg_1020_electrodes_gui.png]]



