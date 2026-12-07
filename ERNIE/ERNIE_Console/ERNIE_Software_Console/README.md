
# ERNIE Software Console – MaRCoS and MaRGE

## Overview

The control system of the ERNIE educational low-field MRI scanner is responsible for executing MRI pulse sequences, coordinating radiofrequency (RF) transmission and reception, controlling gradient coil currents, and managing MR signal acquisition.

The ERNIE scanner uses two complementary open-source software platforms:

- **MaRCoS (Magnetic Resonance Control System):** An open-source MRI control system running on the Red Pitaya hardware platform. It manages the precise timing and synchronization of RF pulses, gradient waveforms, digital signals, and MR signal acquisition, providing an affordable alternative to conventional commercial MRI consoles.

- **MaRGE (MaRCoS Graphical Environment):** A Python-based graphical user interface (GUI) that allows users to configure and execute MRI pulse sequences, perform scanner calibration, acquire MR signals, and reconstruct and visualize MRI images.

Together, MaRCoS and MaRGE provide a flexible and accessible platform for MRI education, research, and pulse sequence development.

---

## Software Repositories and Documentation

The original software, installation instructions, and technical documentation are available through the following open-source repositories:

| Software / Documentation | Description | Link |
|--------------------------|-------------|------|
| MaRCoS | Open-source MRI control system | [MaRCoS GitHub Repository](https://github.com/marcos-mri) |
| MaRGE | Graphical user interface for MaRCoS | [MaRGE GitHub Repository](https://github.com/josalggui/MaRGE) |
| MaRGE Wiki | Installation, configuration, and operation instructions | [MaRGE Wiki](https://github.com/josalggui/MaRGE/wiki) |
| MaRGE Documentation | Software documentation and user guide | [MaRGE Documentation](https://josalggui.github.io/MaRGE/) |
| Red Pitaya SDRlab 122-16 | Hardware platform used to run MaRCoS | [Red Pitaya Hardware Documentation](https://redpitaya.com/sdrlab-122-16/) |

---

## Scientific Publication

For a detailed description of the MaRGE graphical environment, its architecture, functionality, and applications, please refer to the following publication:

Algarín, J. M., Guallart-Naval, T., Borreguero, J., Galve, F., and Alonso, J. (2024). **MaRGE: A graphical environment for MaRCoS.** Journal of Magnetic Resonance.

[Read the original scientific publication](https://www.sciencedirect.com/science/article/pii/S1090780724000466)

Users are encouraged to cite the original publication when using MaRGE in their research and acknowledge the contributions of the MaRCoS and MaRGE development communities.

---

## Software Installation and Configuration

### Phase 1: MaRCoS Setup

1. Download the appropriate MaRCoS SD card image by following the instructions provided in the [MaRCoS GitHub repository](https://github.com/marcos-mri).

2. Flash the downloaded image onto a compatible high-speed MicroSD card.

3. Insert the MicroSD card into the Red Pitaya SDRlab 122-16 board.

4. Connect the Red Pitaya to the host computer using an Ethernet cable.

5. Power on the Red Pitaya and verify network communication between the Red Pitaya and the host computer.

6. Configure the MaRCoS server, firmware, and client software according to the original MaRCoS installation instructions.

---

### Phase 2: MaRGE Installation

Ubuntu is recommended as the operating system for the ERNIE software console.

The installation requirements and procedures may vary depending on the software version. Users should follow the latest instructions provided in the [MaRGE GitHub repository](https://github.com/josalggui/MaRGE).

#### Installation from Source on Ubuntu

1. Open a terminal and clone the MaRGE repository:

```bash
git clone https://github.com/josalggui/MaRGE.git
```

2. Navigate to the MaRGE directory:

```bash
cd MaRGE
```

3. Create and activate a Python virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

4. Add the MaRGE directory to the Python module search path:

```bash
export PYTHONPATH=$(pwd)
```

5. Install the required Python packages and dependencies:

```bash
pip install -r requirements.txt
```

6. For the repository structure containing the `marge` directory, launch the graphical user interface:

```bash
cd marge
python3 main.py
```

7. Configure the software to communicate with the Red Pitaya and MaRCoS server.

For complete installation instructions, including the MaRCoS client, server, firmware, and hardware configuration, please refer to the [MaRGE Installation Guide and Wiki](https://github.com/josalggui/MaRGE/wiki).

---

### Phase 3: ERNIE Scanner Configuration

Before performing MR signal acquisition or MRI experiments, configure the software according to the hardware specifications of the ERNIE scanner.

The configuration includes:

- Red Pitaya IP address and network settings.
- Gradient power amplifier type (FHDO-GPA).
- Gradient coil efficiencies for the X, Y, and Z axes.
- Gradient channel assignments and polarity.
- Maximum allowable gradient currents.
- Gradient rise times.
- Scanner Larmor frequency.
- RF excitation and refocusing pulse parameters.
- RF transmit and receive channel assignments.
- Signal acquisition and receiver parameters.

The configuration parameters should be determined experimentally and adjusted to match the characteristics of the assembled scanner.

---

## Testing and Verification

### Phase 1: Software Communication Test

1. Connect the Red Pitaya to the host computer via Ethernet.
2. Power on the Red Pitaya.
3. Launch the MaRGE graphical user interface.
4. Establish communication with the MaRCoS server.
5. Verify that the hardware connection is successful.

### Phase 2: RF Pulse Verification

1. Connect the RF output of the Red Pitaya to an external oscilloscope using an appropriate coaxial cable and termination.
2. Select a simple RF test sequence in MaRGE, such as the pulse generator, if available.
3. Configure the RF frequency, pulse amplitude, and pulse duration.
4. Execute the test sequence.
5. Observe the generated RF pulses on the oscilloscope.
6. Verify that the measured frequency, amplitude, pulse duration, and timing agree with the configured sequence parameters.

### Phase 3: Gradient Waveform Verification

1. Connect the Red Pitaya to the FHDO gradient power amplifier.
2. Configure the gradient amplifier and gradient channel assignments in MaRGE.
3. Connect an appropriate test load and current measurement equipment to the gradient amplifier output.
4. Execute a simple gradient test sequence within the allowable current and voltage limits of the amplifier.
5. Measure the output current using a current sensor and oscilloscope.
6. Verify the gradient amplitude, polarity, duration, rise time, and fall time before connecting the gradient coils.

### Phase 4: MR Signal Acquisition

Following successful hardware and software verification, integrate the RF system with the ERNIE scanner.

1. Tune and match the RF coil to the scanner's Larmor frequency.
2. Place an appropriate imaging phantom inside the RF coil.
3. Perform a Larmor frequency calibration.
4. Perform an RF pulse calibration using the Rabi Flops sequence.
5. Execute a spin-echo sequence.
6. Inspect and verify the acquired MR signal.

### Phase 5: MRI Image Generation

Following successful MR signal acquisition and gradient system verification:

1. Configure the gradient coil efficiencies and channel assignments.
2. Select an appropriate imaging sequence, such as RARE (Rapid Acquisition with Relaxation Enhancement).
3. Configure the field of view (FOV), acquisition matrix, repetition time (TR), echo time (TE), and number of averages.
4. Execute the imaging sequence.
5. Reconstruct and visualize the acquired MRI image using MaRGE.

---

## Acknowledgements

The IMAGINE/ERNIE educational low-field MRI scanner uses the open-source MaRCoS control system and MaRGE graphical environment.

We acknowledge and appreciate the contributions of the MaRCoS and MaRGE developers and the wider open-source MRI research community in making affordable, flexible, and accessible MRI technology available for education and research.

For software updates, technical support, and further development, please refer to the original repositories:

- [MaRCoS GitHub Repository](https://github.com/marcos-mri)
- [MaRGE GitHub Repository](https://github.com/josalggui/MaRGE)

---
