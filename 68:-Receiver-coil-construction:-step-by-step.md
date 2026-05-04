## 1. Preparation

### 1.1 Calibrate your VNA

VNA must be calibrated to for both ports. Quick check if the open circuit condition is satisfied in both port 1 and 2.

### 1.2 Have a rough idea about the coil layout, housing design, and cable length

This includes the number of RF coils to be constructed. How different channels will be arranged. This will prioritize between minimizing the mutual inductance and maximizing the coil sensitivity. The cable length is also important to be decided as early as possible, because the cable length will change the reflection coefficient seen by a coil.

### 1.3 Measure pre-amplifier spec

This step includes the measurement of S11 of the pre-amp. While the nominal value can be given, it is always good to measure that. When you measure the S11, remember two things: 1) lower your VNA power to -30 dBm or so to avoid damaging the preamp. 2) measure the S11 with your desired cable. So the S11 will include the cable and pre-amp.


## 2. Coil

### 2.1 Coil inductance

Assemble the coil with one or few capacitors with known value. Measure the S21 from the double probe. Given the resonance frequency and capacitance, the inductance of the coil can be calculated analytically.

This is also the step to understand the unloaded quality factor (Q).

### 2.2 Coil resonance capacitor

Choosing appropriate capacitors for the coil. Here a 'balanced' design: two identical coil with the ground in the middle is preferred. Previous measurement shows that a 5-cm diameter coil can use two 56 pF capacitors to resonance at 123 MHz. 

**NOTE:** Once you have tuned coil, this is a good time to measure the unloaded Q and loaded Q (with a phantom or moving your body under the coil). Practically this ratio around 3 and higher indicates a good coupling between the sample and the coil.

### 2.3 Coil input impedance

Attach a short connector to the coil across one of the capacitor to measure the S11. This will be the input impedance of the coil. Note that due to transformation of a parallel circuit, the resistance of the coil can be larger than expected.

### 2.4 matching circuit design

Here is the tricky part. On one hand we want to have the input impedance at the matching cicruit + cable + pre-amp as large as possible. This is for maximizing the pre-amp decoupling. On the other hand we want to have the source impedance of the matching circuit + coil to match the optimal impedance for the best sensitivity (noise matching; typically 50 ohm). This is for minimizing the noise figure. Because we are assembling the matching network with passive elements, these two conditions can't be achieved at the same time.

Usually in a receiver coil array design, we want more about pre-amp decoupling than maximizing the sensitivity. 







