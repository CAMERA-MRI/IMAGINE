# ERNIE Passive Transmit/Receive (T/R) Switch

## Overview

The passive Transmit/Receive (T/R) switch is an essential component of the radiofrequency (RF) system of the ERNIE educational low-field MRI scanner. It enables the use of a single RF coil for both transmission and reception while protecting the sensitive Low-Noise Amplifier (LNA) from high-power RF transmit pulses.

During transmission, the T/R switch directs the RF pulses from the RF Power Amplifier (RFPA) to the RF coil while isolating the LNA. During reception, it provides a low-loss signal path between the RF coil and the LNA, enabling the acquisition of weak MR signals.

The IMAGINE/ERNIE scanner developed at the Canadian site uses the open-source passive T/R switch developed by the **Open Source Imaging Initiative (OSI²)**.

---

## Design Files and Technical Documentation

The passive T/R switch used in the ERNIE scanner follows the original OSI² design.

For detailed information on the circuit design, schematics, PCB layout, manufacturing files, and technical documentation, please refer to the original repository:

- [OSI² Passive T/R Switch Repository](https://gitlab.com/osii/rf-system/tr-switches/passive-tr-switch)

The components, tools, and equipment required for the fabrication, assembly, and testing of the passive T/R switch are listed in the main ERNIE Bill of Materials (BOM).

---

## Assembly Instructions

### Phase 1: PCB Fabrication and Component Assembly

1. Download the PCB design and manufacturing files from the [OSI² Passive T/R Switch Repository](https://gitlab.com/osii/rf-system/tr-switches/passive-tr-switch).
2. Fabricate the printed circuit board (PCB) using the provided manufacturing files.
3. Obtain the required electronic components listed in the main ERNIE BOM.
4. Solder the diodes, capacitors, inductors, and SMA connectors according to the original OSI² circuit schematic and PCB layout.
5. Verify the orientation and polarity of the diodes before soldering.
6. Inspect all solder joints and ensure that there are no unintended short circuits or open connections.
7. Clean the PCB to remove residual soldering flux.

### Phase 2: Enclosure Assembly and RF Shielding

1. Prepare the [Bud Industries CU-234 Aluminum Enclosure](https://www.digikey.ca/en/products/detail/bud-industries/CU-234/387028).
2. Mark the positions of the three RF ports:
   - **Tx:** Connection to the RF power amplifier.
   - **Coil:** Connection to the RF coil.
   - **Rx:** Connection to the low-noise amplifier.
3. Drill the required holes for the SMA connectors.
4. Remove metal debris and sharp edges before installing the PCB.
5. Mount the assembled T/R switch PCB inside the aluminum enclosure.
6. Ensure proper electrical contact between the SMA connector grounds and the aluminum enclosure.
7. Label the Tx, Coil, and Rx ports for easy identification during system integration.
8. Close the enclosure to provide RF shielding and mechanical protection.

---

## Testing and Verification

The passive T/R switch should be tested and characterized before integration with the ERNIE RF system.

### Phase 1: Preliminary Electrical Testing

1. Visually inspect the assembled PCB and solder joints.
2. Use a multimeter to check for unintended short circuits and verify electrical continuity where required.
3. Verify the correct orientation of the diodes and the connections of the SMA ports.
4. Ensure proper grounding of the aluminum enclosure.

### Phase 2: VNA Calibration

1. Connect the Vector Network Analyzer (VNA) using appropriate RF coaxial cables.
2. Configure the frequency sweep around the operating Larmor frequency of the ERNIE scanner.
3. Perform an appropriate VNA calibration using the open, short, load, and through standards.
4. Terminate the unused T/R switch port with a 50 Ω RF termination during each measurement.

### Phase 3: Reflection and Transmission Measurements

Measure the reflection and transmission characteristics of the passive T/R switch to evaluate impedance matching, insertion loss, and isolation.

The following parameters should be evaluated:

- **Reflection (S11 or S22):** Evaluates impedance matching at the RF ports.
- **Transmission (S21 or S12):** Evaluates signal transmission between the RF ports.
- **Insertion Loss:** Evaluates RF signal attenuation along the desired transmission and reception paths.
- **Isolation:** Evaluates the ability of the switch to protect the receiver from RF transmit pulses.

The passive T/R switch should be characterized under both transmit and receive operating conditions.

Unlike an active T/R switch, the passive T/R switch changes its operating state in response to the applied RF signal level rather than an external switching control signal.

A conventional low-power VNA measurement may not activate the transmit state of the passive switch. Appropriate RF excitation and measurement arrangements are therefore required to characterize its transmit-state performance. Ensure that the VNA input power limits are not exceeded.

### Reference Performance and Experimental Results

The following table can be used to record and compare the measured performance of the assembled passive T/R switch.

| Measurement | Operating Mode | RF Port / Signal Path | Reference (dB) | Measured (dB) |
|-------------|----------------|-----------------------|---------------:|--------------:|
| Reflection (S11) | Transmit | Tx | -23.0 | — |
| Reflection (S11) | Transmit | Coil | -21.2 | — |
| Reflection (S11) | Receive | Coil | -22.9 | — |
| Reflection (S11) | Receive | Rx | -22.4 | — |
| Transmission (S21) | Transmit | Tx → Coil | -0.24 | — |
| Transmission (S21) | Transmit | Tx → Rx | -39.5 | — |
| Transmission (S21) | Transmit | Coil → Rx | -40.4 | — |
| Transmission (S21) | Receive | Tx → Coil | -53.4 | — |
| Transmission (S21) | Receive | Tx → Rx | -50.0 | — |
| Transmission (S21) | Receive | Coil → Rx | -0.21 | — |

> **Note:** The reference values are provided for comparison. Actual performance may vary depending on the operating frequency, component tolerances, PCB fabrication, RF excitation power, impedance matching, and measurement conditions.

---

## Integration with the ERNIE RF System

Following successful testing and verification, integrate the passive T/R switch with the ERNIE RF system:

1. Connect the output of the RF Power Amplifier (RFPA) to the **Tx** port.
2. Connect the tuned and matched RF coil to the **Coil** port.
3. Connect the **Rx** port to the input of the Low-Noise Amplifier (LNA).
4. Connect the LNA output to the RF input of the Red Pitaya console.
5. Verify all RF connections and grounding before powering the system.
6. Confirm adequate transmit-to-receive isolation at the intended RF transmit power before connecting the LNA.
7. Perform RF pulse calibration and MR signal acquisition using the MaRCoS control system and MaRGE graphical user interface.

---

## Acknowledgements

The passive T/R switch used in the IMAGINE/ERNIE educational low-field MRI scanner is based on the open-source design developed by the **Open Source Imaging Initiative (OSI²)**.

We acknowledge the contributions of the OSI² development team in providing open-source hardware designs that support affordable, accessible, and reproducible MRI systems.

For further information, design files, and technical documentation, please refer to the [original OSI² Passive T/R Switch Repository](https://gitlab.com/osii/rf-system/tr-switches/passive-tr-switch).

---
