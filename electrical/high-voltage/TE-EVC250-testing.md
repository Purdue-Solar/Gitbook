# Transient Current Analysis of TE EVC 250

**Summary** The objective of this report is to investigate the transient behavior of current supplied to the TE EVC 250 contactor on startup. Results suggest the TE EVC 250 draws a peak current of **2.48 A @ 12 V** within **235ms** when opening. Closing the contactor required significantly less current. The contactor failed to open when less than **3.575 As⁻¹** was supplied.

**Equipment Used**

1. Keysight DSOX1204G : Oscilloscope to measure voltage
2. Fluke 115 Multimeter : Ammeter to measure current
3. Jesverty SPS-3010 : Benchtop power supply
4. Wire spool : Used in lieu of a current shunt
5. TE EVC 250 : Device under test

## 1. Shunt Resistor Characterization

### 1.1. Background

<figure><img src="../../.gitbook/assets/spool.png" alt=""><figcaption><p>Fig 1. Wire Spool Used During Testing</p></figcaption></figure>

A calibrated shunt resistor was not available for testing. As a result, a spool of wire was used instead. Resistance is governed by Ohm's law: $$V = IR$$ Rewritten, the unknown resistance of the wire spool can be found through: $$\boxed{R = \frac V I}$$

### 1.2. Method

DC voltage across the wire spool was measured using the Keysight oscilloscope and the current was measured using the Fluke multimeter. Using the rewritten Ohm's law, the resistance of the spool was calculated.

### 1.3. Results & Conclusion

| Trial | Current (A) | Voltage (V) | Resistance (Ω) |
| ----- | ----------- | ----------- | -------------- |
| 1     | 0.500       | 0.48106     | 0.962          |
| 2     | 0.187       | 0.17790     | 0.951          |
| 3     | 0.369       | 0.35417     | 0.960          |
| 4     | 0.869       | 0.83885     | 0.965          |
| 5     | 1.015       | 0.98410     | 0.970          |
| 6     | 1.355       | 1.31150     | 0.968          |
| 7     | 1.550       | 1.50170     | 0.969          |
| 8     | 1.761       | 1.70980     | 0.971          |
| 9     | 2.082       | 2.02510     | 0.973          |
| 10    | 2.160       | 2.10530     | 0.975          |

Table 1. Current & Voltage Across Wire Spool

The calculated line of best fit going through the origin suggests the wire spool has a resistance of \*\*971 mΩ\*\*. Future attempts at characterization should consider purchasing a calibrated/certified shunt such as those offered in the \[Bourns RSB series]\(https://www.digikey.com/en/products/detail/riedon-products-by-bourns/RSB-500-50/4967074).

## 2. Transient Current of the TE EVC 250

### 2.1. Background

< what is a TE EVC 250 contactor >

### 2.2. Method

A 971mΩ shunt resistor and the Fluke 115 were placed in series with the contactor (Fig 2.) The voltage across the shunt was measured with the Keysight DSOX1204G oscilloscope. The Fluke 115 multimeter was set to measure peak DC current as a sanity check for the calculated current across the shunt resistor.

<img src="../../.gitbook/assets/schematic.png" alt="Circuit Schematic" width="600">

\
_&#x46;ig 2. Circuit Diagram of TE EVC 250 Testing Setup_

The circuit was powered by a Jesverty SPS-3010 benchtop power supply set to 12 V. The current control knobs were set to the maximum allowed value. Voltage & current limits persisted between power cycles. The method followed was:

1. Turn off power supply, set F115 to record max DC current
2. Turn on power supply
3. \~200ms later set oscilloscope to single trigger mode (prevents capture of early spikes)
4. Set cursors & record max current
5. Save screenshot
6. Repeat as necessary

### 2.3. Results

<img src="../../.gitbook/assets/scope_33.png" alt="Wire spool used as current shunt" height="350">

\
_&#x46;ig 3. Waveform of Shunt Voltage on Contactor Startup_

Waveform captures of each trial are stored at `refs/` in `scope_32.png` to `scope_36.png`. The data suggests the **peak current is 2.5 A for 235ms**. The waveform observed was consistent in nature; logarithmically increasing, then dropping sharply to a stable idle current (Fig 3). I\_peak is the calculated peak current from the voltage across the shunt. I\_F115 was the recorded peak current from the ammeter. Note that the F115 does not sample at a fast enough rate to capture the transient behavior, hence the variation in recorded current. Noise in the signal was attributed to the power supply as it dropped off once turned off (Fig 4).

| Trial | dX (ms) | dY (V)  | I\_peak (A) | I\_F115 (A) |
| ----- | ------- | ------- | ----------- | ----------- |
| 1     | 235     | 2.48125 | 2.555       | 2.471       |
| 2     | 235     | 2.48125 | 2.555       | 2.534       |
| 3     | 235     | 2.48125 | 2.555       | 2.399       |
| 4     | 235     | 2.48125 | 2.555       | 2.498       |
| 5     | 235     | 2.48125 | 2.555       | 2.515       |

<p align="center">Table 2. Measured Current &#x26; Time to Open.</p>

_Fig 4. Video Capture of Shunt Voltage Waveform on Contactor Startup_
