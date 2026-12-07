# ERNIE Red Pitaya to FHDO-GPA Adapter Board

## Overview

The Red Pitaya to FHDO-GPA adapter board provides the interface between the Red Pitaya console and the Gradient Power Amplifier (FHDO-GPA) used in the ERNIE educational low-field MRI scanner.

The IMAGINE/ERNIE scanner developed at the Canadian site uses the open-source [GPA-RP-Adapter](https://github.com/menkueclab/GPA-RP-Adapter) design.

The adapter board uses Schmitt trigger buffers (SN74LVC1G17DBVR) to condition digital control signals and improve signal integrity, enabling reliable communication between the Red Pitaya console and the gradient power amplifier.

The components, tools, and equipment required for the fabrication, assembly, and testing of the adapter board are listed in the main ERNIE Bill of Materials (BOM).

---

## Design Files and Technical Documentation

The adapter board used in the ERNIE scanner follows the original open-source GPA-RP-Adapter design.

For the original design files, circuit schematics, PCB layout, manufacturing files, and available technical documentation, please refer to the following repository:

- [Original GPA-RP-Adapter GitHub Repository](https://github.com/menkueclab/GPA-RP-Adapter)

The PCB can be fabricated using a PCB manufacturing service such as [JLCPCB](https://jlcpcb.com/).

---

## Assembly Instructions

### PCB Fabrication and Component Assembly

1. Obtain the PCB design and manufacturing files from the [original GPA-RP-Adapter repository](https://github.com/menkueclab/GPA-RP-Adapter).

2. Fabricate the adapter PCB using a PCB manufacturing service such as [JLCPCB](https://jlcpcb.com/).

3. Obtain the electronic components listed in the main ERNIE Bill of Materials (BOM).

4. Position the adapter PCB on a suitable soldering stand.

5. Solder the surface-mount Schmitt trigger ICs (SN74LVC1G17DBVR), ensuring correct orientation and pin alignment.

6. Solder the passive components, including the 10 µF capacitors and any other components specified in the original circuit schematic.

7. Solder the IDC connectors and male and female pin headers.

8. Inspect all solder joints using a microscope or magnifier to identify solder bridges, poor connections, or misaligned components.

9. Clean the PCB using isopropyl alcohol, where compatible with the components and soldering flux.

10. Verify electrical continuity and check for unintended short circuits before connecting the adapter board to the Red Pitaya.

---

## Testing and Verification

### Connectivity and Digital Signal Verification

1. Verify the adapter board pin configuration against the original circuit schematic, the Red Pitaya GPIO pinout, and the FHDO-GPA interface requirements.

2. Mount the adapter board onto the corresponding Red Pitaya GPIO pins with the system powered off.

3. Ensure that the adapter board receives the required 3.3 V power supply according to the original circuit schematic.

4. Connect the Red Pitaya to the host computer via Ethernet.

5. Generate a digital test pulse or pulse sequence using the MaRCoS control system.

6. Measure the input and output signals of the Schmitt trigger buffers using an oscilloscope.

7. Verify the signal amplitude, timing, pulse shape, and logic-level compatibility.

8. Inspect the output signals for unwanted noise, distortion, or unstable transitions.

9. Following successful testing, power off the system, connect the adapter board to the FHDO gradient power amplifier, and verify communication and control signal transmission.

---

## Related Documentation and Resources

| Resource | Description |
|----------|-------------|
| [GPA-RP-Adapter](https://github.com/menkueclab/GPA-RP-Adapter) | Original Red Pitaya to GPA adapter board design |
| [GPA-FHDO](https://github.com/menkueclab/GPA-FHDO) | Open-source gradient power amplifier design |
| [GPA-FHDO Documentation](https://gpa-fhdo.readthedocs.io/en/latest/) | Amplifier design, assembly, operation, and testing documentation |
| [Red Pitaya SDRlab 122-16](https://redpitaya.com/sdrlab-122-16/) | Official Red Pitaya hardware documentation |
| [MaRCoS](https://github.com/marcos-mri) | Open-source Magnetic Resonance Control System |
| [MaRGE](https://github.com/josalggui/MaRGE) | Graphical user interface for MRI control and data acquisition |
| [JLCPCB](https://jlcpcb.com/) | PCB fabrication service |

---

## Acknowledgements

The Red Pitaya to FHDO-GPA adapter board used in the IMAGINE/ERNIE educational low-field MRI scanner follows the original open-source [GPA-RP-Adapter](https://github.com/menkueclab/GPA-RP-Adapter) design developed by the Menkuec Lab.

We acknowledge the contributions of the original developers in supporting the development of affordable, accessible, and reproducible MRI systems.

---
