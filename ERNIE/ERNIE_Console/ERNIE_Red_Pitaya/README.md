
# ERNIE Hardware Console – Red Pitaya SDRlab 122-16

## Overview

The ERNIE educational low-field MRI scanner uses the Red Pitaya SDRlab 122-16 as the main hardware platform for MRI control, RF signal generation, and MR signal acquisition.

The Red Pitaya integrates a field-programmable gate array (FPGA), a processor, and high-speed analog-to-digital and digital-to-analog converters. In combination with the open-source MaRCoS control system, it provides an affordable and flexible alternative to conventional commercial MRI consoles.

The Red Pitaya interfaces with the RF system, gradient power amplifier (FHDO-GPA), and host computer to coordinate the execution of MRI pulse sequences.

## Hardware Documentation

For detailed information on the hardware specifications, interfaces, and operating characteristics, please refer to the official Red Pitaya documentation:

- [Red Pitaya SDRlab 122-16 – Official Hardware Documentation](https://redpitaya.com/sdrlab-122-16/)
- [MaRCoS GitHub Repository](https://github.com/marcos-mri)

## Technical Specifications

| Parameter | Specification |
|-----------|---------------|
| Hardware Platform | Red Pitaya SDRlab 122-16 |
| Processor | Dual-core ARM Cortex-A9 |
| FPGA | Xilinx Zynq 7020 |
| Sampling Frequency | 122.88 MS/s |
| RF Input Channels | 2 |
| ADC Resolution | 16-bit |
| RF Output Channels | 2 |
| DAC Resolution | 14-bit |
| RF Input Impedance | 50 Ω |
| RF Output Load Impedance | 50 Ω |
| Communication Interface | Gigabit Ethernet |
| Operating System Storage | MicroSD card |
| Gradient Amplifier Interface | SPI |
| MRI Control System | MaRCoS |
| Graphical User Interface | MaRGE |

---

## Hardware Assembly Instructions

### Phase 1: Red Pitaya Preparation

1. Download the appropriate MaRCoS SD card image by following the installation instructions in the [MaRCoS GitHub repository](https://github.com/marcos-mri).
2. Flash the image onto a compatible high-speed MicroSD card.
3. Insert the MicroSD card into the Red Pitaya board.
4. Connect the Red Pitaya to the host computer using an Ethernet cable.
5. Connect the appropriate DC power supply to the Red Pitaya.
6. Verify that the Red Pitaya boots successfully and communicates with the host computer.

### Phase 2: Enclosure Fabrication

The Red Pitaya and associated electronics are housed in an aluminum enclosure to provide mechanical protection and electromagnetic shielding.

The enclosure used for the ERNIE console is the [Hammond Manufacturing 1590Z166 Aluminum Enclosure](https://www.digikey.ca/en/products/detail/hammond-manufacturing/1590Z166/1090767).

1. Position the Red Pitaya and associated electronics inside the enclosure to determine the required mounting locations.
2. Mark the positions of the following connectors:
   - Four RF ports (two RF inputs and two RF outputs).
   - One Ethernet extension connector.
   - One DC power input connector.
   - TTL pulse output connector(s), as required.
   - Gradient amplifier communication connector, as required.
3. Carefully drill the required holes using an appropriate drill bit or step drill bit.
4. Remove metal debris and sharp edges before installing the electronics.
5. Install the panel-mounted connectors.
6. Secure the Red Pitaya board inside the enclosure using suitable mounting supports and standoffs.
7. Connect the internal RF coaxial cables to the corresponding Red Pitaya RF input and output ports.
8. Ensure adequate ventilation, electrical insulation, and proper enclosure grounding.
9. Connect the Red Pitaya to the FHDO gradient power amplifier using the appropriate communication interface.

---

## Testing and Verification

### Red Pitaya Communication Test

1. Connect the Red Pitaya to the host computer via Ethernet.
2. Power on the Red Pitaya.
3. Verify network connectivity between the host computer and the Red Pitaya.
4. Launch the MaRGE graphical user interface.
5. Verify successful communication with the MaRCoS server.

### RF Signal Verification

1. Connect the RF output of the Red Pitaya to an external oscilloscope using an appropriate coaxial cable and termination.
2. Launch the MaRGE graphical user interface.
3. Select a simple RF test sequence, such as the pulse generator, if available in the installed software version.
4. Configure the desired RF frequency, pulse duration, and amplitude.
5. Execute the sequence and observe the RF waveform on the oscilloscope.
6. Verify that the measured frequency, amplitude, pulse duration, and timing agree with the configured parameters.

### RF Receive Signal Verification

1. Connect a suitable low-amplitude test signal to the RF input of the Red Pitaya.
2. Configure the corresponding acquisition parameters in MaRGE.
3. Acquire and inspect the received signal.
4. Verify that the acquired signal agrees with the expected frequency and amplitude.

> **Note:** Perform the initial RF tests before connecting the RF power amplifier, low-noise amplifier, and RF coil. Ensure that the applied input voltage remains within the specified limits of the Red Pitaya.

---

## Acknowledgements

The ERNIE hardware console uses the Red Pitaya SDRlab 122-16 in combination with the open-source MaRCoS control system. We acknowledge the contributions of the Red Pitaya and MaRCoS development communities.

---
