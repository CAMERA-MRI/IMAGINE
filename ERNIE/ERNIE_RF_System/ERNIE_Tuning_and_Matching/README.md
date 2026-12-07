
# ERNIE RF System: Tuning and Matching Circuit

## Overview

The tuning and matching circuit is an essential component of the RF system of the ERNIE educational low-field MRI scanner. It ensures that the radiofrequency (RF) coil resonates at the Larmor frequency of **2.143 MHz** and is impedance-matched to **50 Ω**.

The ERNIE scanner uses an 18-turn solenoid RF coil for both the transmission of RF excitation pulses and the reception of weak MR signals.

Proper tuning and impedance matching minimize RF signal reflection, improve power transfer during transmission, and support efficient MR signal reception.

The tuning and matching circuit consists of fixed and variable capacitors that allow precise adjustment of the resonant frequency and input impedance of the RF coil.

Similar to the Low-Noise Amplifier (LNA), the tuning and matching circuit is housed inside a shielded aluminum enclosure to minimize electromagnetic interference (EMI). The enclosure is drilled to accommodate two SMA connectors: one for connection to the RF coil and the other for connection to the passive Transmit/Receive (T/R) switch.

The components, tools, and equipment required for fabrication, assembly, and testing are listed in the main ERNIE Bill of Materials (BOM).

---

## ERNIE RF Coil Specifications

| Parameter | Specification |
|-----------|---------------|
| RF Coil Type | Solenoid |
| Number of Turns | 18 |
| Larmor Frequency | 2.143 MHz |
| Coil Length | 90 mm |
| Inner Diameter | 40 mm |
| Outer Diameter | 44 mm |
| Copper Wire Gauge | 18 AWG |
| Coil Inductance | Approximately 13.76 µH |
| Coil Former Material | PLA |
| Target Input Impedance | 50 Ω |
| RF Coil Function | Transmission and Reception |

---

## Assembly Instructions

### Phase 1: RF Coil Fabrication and Integration

1. Fabricate the ERNIE RF coil former using a 3D printer.
2. Wind 18 turns of enamelled copper wire (18 AWG) along the grooves of the printed coil former.
3. Ensure consistent spacing between consecutive turns and secure the winding.
4. Remove the enamel insulation from the coil terminals before soldering.
5. Measure the inductance of the fabricated RF coil.
6. Connect the RF coil terminals to the tuning and matching circuit.

### Phase 2: Tuning and Matching Circuit Assembly

1. Prepare the fixed and variable capacitors required for the tuning and matching circuit.
2. Select suitable capacitor values based on the measured RF coil inductance and the Larmor frequency of 2.143 MHz.
3. Assemble the capacitors according to the tuning and matching circuit schematic.
4. Use high-Q capacitors with suitable RF voltage and current ratings to minimize RF losses.
5. Keep the electrical connections as short as possible to minimize parasitic inductance and capacitance.
6. Inspect all solder joints and verify electrical continuity before installing the circuit inside the enclosure.

### Phase 3: Aluminum Enclosure Fabrication and RF Shielding

The tuning and matching circuit is housed inside a [Bud Industries CU-234 Aluminum Enclosure](https://www.digikey.ca/en/products/detail/bud-industries/CU-234/387028), similar to the enclosure used for the LNA.

1. Position the assembled tuning and matching circuit inside the aluminum enclosure to determine the required mounting locations.

2. Mark the positions of the two SMA connectors:

   - **Coil-side SMA connector:** Connects the tuning and matching circuit to the RF coil.
   - **T/R switch-side SMA connector:** Connects the tuning and matching circuit to the Coil port of the passive T/R switch.

3. Carefully drill the required holes in the aluminum enclosure using an appropriate drill bit, following the same procedure used for the LNA enclosure.

4. Remove all metal debris and sharp edges before installing the circuit.

5. Mount and securely fasten the two SMA panel-mount connectors to the enclosure.

6. Install the assembled tuning and matching circuit inside the aluminum enclosure.

7. Connect the coil-side SMA connector and the T/R switch-side SMA connector to their corresponding terminals on the tuning and matching circuit.

8. Ensure that the SMA connector grounds are in proper electrical contact with the aluminum enclosure.

9. Ensure that exposed circuit components and terminals do not come into unintended contact with the conductive enclosure.

10. Provide access to the variable capacitors to allow tuning and matching adjustments.

11. Connect the aluminum enclosure to the designated RF grounding point of the scanner, following the system grounding configuration.

12. Label the two SMA connectors as **RF Coil** and **T/R Switch** for easy identification during system integration.

13. Secure the enclosure cover to provide RF shielding and mechanical protection.

> **Note:** The two SMA connectors support bidirectional RF signal transmission during excitation and reception. They are identified according to their connection to the RF coil and the passive T/R switch rather than as fixed input and output ports.

---

## Estimation of the Tuning Capacitance

The initial tuning capacitance can be estimated using the LC resonance equation:

$$
f_0 = \frac{1}{2\pi\sqrt{LC}}
$$

Rearranging the equation:

$$
C = \frac{1}{4\pi^2 f_0^2 L}
$$

Where:

- $f_0$ = Larmor frequency (2.143 MHz)
- $L$ = RF coil inductance (approximately 13.76 µH)
- $C$ = Equivalent resonating capacitance

For the ERNIE RF coil, the estimated equivalent resonating capacitance is approximately **401 pF**.

> **Note:** This calculated capacitance provides an initial reference for the tuning circuit. The actual tuning and matching capacitor values should be determined experimentally, taking into account the circuit topology, parasitic capacitance, RF shielding, gradient coils, and sample loading conditions.

---

## Testing and Verification

### Phase 1: Preliminary Electrical Testing

1. Inspect the assembled tuning and matching circuit and all solder joints.
2. Verify electrical continuity between the SMA connector grounds and the aluminum enclosure.
3. Check for unintended short circuits between the signal terminals and the enclosure.
4. Verify the connections between the SMA connectors and the tuning and matching circuit.
5. Ensure that the variable capacitors can be adjusted safely.

### Phase 2: RF Coil Integration

1. Place the RF coil inside the ERNIE MRI scanner.
2. Ensure that the gradient coils and RF shielding are installed in their intended positions.
3. Place the imaging phantom inside the RF coil to reproduce the actual operating conditions.
4. Connect the RF coil to the coil-side SMA connector of the tuning and matching enclosure.
5. Disconnect the T/R switch from the tuning and matching circuit before connecting the VNA.

### Phase 3: Vector Network Analyzer (VNA) Calibration

1. Connect the RF measurement cable to a Vector Network Analyzer (VNA), such as the [NanoVNA](https://www.amazon.ca/Seesii-Analyzer-10KHz-1-5GHz-Measuring-Parameters/dp/B08132DJLS).
2. Configure the frequency sweep around the ERNIE Larmor frequency of 2.143 MHz.
3. Perform an open, short, and load (OSL) calibration at the end of the measurement cable.
4. Connect the calibrated VNA to the T/R switch-side SMA connector of the tuning and matching enclosure.
5. Display the S11 reflection coefficient and Smith chart.

### Phase 4: RF Coil Tuning

1. Observe the resonance dip in the S11 reflection plot.
2. Adjust the tuning capacitor until the resonance frequency coincides with the Larmor frequency of **2.143 MHz**.
3. If the required frequency cannot be reached using the variable capacitor alone, adjust the fixed capacitance.
4. Repeat the adjustment until the desired resonance frequency is achieved.

### Phase 5: Impedance Matching

1. Adjust the matching capacitor while monitoring the S11 reflection coefficient and Smith chart.
2. Adjust the input impedance as close as possible to **50 Ω**, with minimal reactive impedance.
3. Alternate between tuning and matching adjustments until the desired resonance frequency and impedance matching are achieved.
4. Aim for an S11 value below -20 dB, preferably -30 dB or lower.
5. Install the enclosure cover and verify that the resonance frequency and impedance matching remain satisfactory.
6. Record the final resonance frequency, input impedance, and S11 value.

> **Note:** Tuning and matching adjustments are interdependent. Several iterations may be required to achieve the desired performance.

### Phase 6: Quality Factor (Q) Measurement

The quality factor (Q) provides information about the resonant characteristics and losses of the RF coil.

The quality factor can be calculated using:

$$
Q = \frac{f_0}{\Delta f}
$$

Where:

- $f_0$ is the resonant frequency.
- $\Delta f$ is the half-power (-3 dB) resonance bandwidth, determined using an appropriate measurement configuration.

1. Measure the unloaded quality factor without the imaging phantom.
2. Measure the loaded quality factor with the imaging phantom inside the RF coil.
3. Record and compare the loaded and unloaded quality factors.

---

## Recording Experimental Results

The following table can be used to document the performance of the ERNIE RF coil and tuning and matching circuit.

| Parameter | Target / Reference Value | Measured Value |
|-----------|--------------------------|----------------|
| Larmor Frequency | 2.143 MHz | — |
| RF Coil Resonance Frequency | 2.143 MHz | — |
| RF Coil Inductance | Approximately 13.76 µH | — |
| Estimated Equivalent Resonating Capacitance | Approximately 401 pF | — |
| Input Impedance | 50 Ω | — |
| S11 Reflection Coefficient | Below -20 dB | — |
| Preferred S11 | -30 dB or lower | — |
| Loaded Quality Factor | Experimentally determined | — |
| Unloaded Quality Factor | Experimentally determined | — |
| Loaded Resonance Bandwidth | Experimentally determined | — |
| Unloaded Resonance Bandwidth | Experimentally determined | — |
| Final Tuning Capacitance | Experimentally determined | — |
| Final Matching Capacitance | Experimentally determined | — |

---

## Integration with the ERNIE RF System

Following successful tuning and impedance matching, integrate the RF coil and the shielded tuning and matching circuit with the remaining components of the ERNIE RF system.

1. Disconnect the VNA from the tuning and matching circuit.
2. Connect the **RF Coil SMA port** of the tuning and matching enclosure to the RF coil using a suitable 50 Ω coaxial cable.
3. Connect the **T/R Switch SMA port** of the tuning and matching enclosure to the Coil port of the passive T/R switch.
4. Verify all SMA connections and ensure proper grounding of the aluminum enclosure.

### RF Transmit Chain

**Red Pitaya → RF Power Amplifier → Passive T/R Switch → Tuning and Matching Circuit → RF Coil**

### RF Receive Chain

**RF Coil → Tuning and Matching Circuit → Passive T/R Switch → Low-Noise Amplifier → Red Pitaya Receiver**

After integration:

1. Verify all RF connections and grounding.
2. Confirm sufficient transmit-to-receive isolation to protect the low-noise amplifier.
3. Launch the MaRGE graphical user interface.
4. Perform Larmor frequency calibration.
5. Perform RF pulse calibration using the Rabi Flops sequence.
6. Execute a spin-echo sequence to verify successful MR signal acquisition.

---

## Important Notes

- Tune and match the RF coil in its final installed position inside the ERNIE scanner.
- Perform the final tuning and matching adjustments with the imaging phantom in place.
- Verify the scanner's actual Larmor frequency before performing RF coil tuning and matching.
- Retune and rematch the RF coil whenever significant changes are made to the RF coil geometry, RF shielding, gradient system, or sample loading.
- Ensure proper electrical continuity between the aluminum enclosure and the SMA connector grounds.
- Use short, shielded 50 Ω coaxial cables to connect the RF coil, tuning and matching circuit, and passive T/R switch.
- Ensure that the tuning and matching capacitors are rated for the expected RF transmit voltage and current.
- Minimize the length of electrical connections to reduce parasitic effects.
- Verify the tuning and matching performance after installing the aluminum enclosure cover.
- Never connect the VNA to the RF system while RF transmission is enabled.

---

## Related Documentation and Resources

- [Aluminum Enclosure – Bud Industries CU-234](https://www.digikey.ca/en/products/detail/bud-industries/CU-234/387028)
- [Passive Plus Tuning and Matching Capacitor](https://www.digikey.ca/en/products/detail/passive-plus/PPZN30100/19235833)
- [Variable Capacitor – GKG60015](https://www.digikey.ca/en/products/detail/ew-electronics/GKG60015/11689267)
- [NanoVNA Vector Network Analyzer](https://www.amazon.ca/Seesii-Analyzer-10KHz-1-5GHz-Measuring-Parameters/dp/B08132DJLS)
- [OSI² Passive T/R Switch](https://gitlab.com/osii/rf-system/tr-switches/passive-tr-switch)
- [MaRCoS – Magnetic Resonance Control System](https://github.com/marcos-mri)
- [MaRGE – Graphical User Interface](https://github.com/josalggui/MaRGE)

---
