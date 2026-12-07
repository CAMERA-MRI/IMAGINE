# ERNIE MRI Phantoms: Design and Fabrication

## Overview

This folder contains the CAD designs and fabrication specifications for two cylindrical phantoms developed for the IMAGINE ERNIE low-field MRI scanner. The designs include a single-compartment cylindrical phantom and a two-compartment cylindrical phantom. Both phantoms are designed for 3D printing and filled with olive oil to demonstrate MRI signal acquisition and image formation.

## 1. Single-Compartment Cylindrical Phantom

The single-compartment phantom consists of a cylindrical container with an upper cover and a bottom layer, each 3 mm thick. The phantom is designed to hold olive oil for MRI imaging experiments.

### Design Specifications

| Parameter | Specification |
|---|---|
| Phantom type | Single-compartment cylinder |
| Outer radius | 19.76 mm |
| Inner radius | 17.26 mm |
| Total height | 50 mm |
| Fillable height | 44 mm |
| Cylindrical wall thickness | 2.50 mm |
| Upper cover thickness | 3 mm |
| Bottom layer thickness | 3 mm |
| Filling-hole radius | 1.5 mm |
| Calculated filling volume | 41.18 mL |
| Filling material | Olive oil |

### CAD Design and Fabrication

1. Create two concentric circles with outer and inner radii of 19.76 mm and 17.26 mm, respectively.
2. Extrude the outer cylindrical geometry to a total height of 50 mm.
3. Create the internal cavity with a radius of 17.26 mm and a fillable height of 44 mm.
4. Maintain a 3 mm bottom layer and a 3 mm upper cover.
5. Create a filling hole with a radius of 1.5 mm in the upper cover.
6. Export the completed CAD design as an STL file for 3D printing.
7. Fabricate the components using a suitable 3D printing material and assemble the phantom.

### Filling Volume

The theoretical filling volume is calculated using:

**V = πr²h**

where:
- r = 17.26 mm (inner radius)
- h = 44 mm (fillable height)

The calculated volume is approximately **41.18 mL**.

## 2. Two-Compartment Cylindrical Phantom

The two-compartment phantom consists of two identical cylindrical cavities positioned symmetrically inside a larger cylindrical housing. The compartments are designed to be filled with olive oil and used to evaluate MRI image formation and spatial separation of two distinct regions.

### Design Specifications

| Parameter | Specification |
|---|---|
| Phantom type | Two-compartment cylinder |
| Outer cylinder radius | 19.76 mm |
| Outer cylinder centre | (0, 0, 0) mm |
| Total phantom height | 50 mm |
| Fillable height | 44 mm |
| Upper cover thickness | 3 mm |
| Bottom layer thickness | 3 mm |
| First compartment centre | (9.63, 0, 0) mm |
| Second compartment centre | (-9.63, 0, 0) mm |
| Radius of each compartment | 8.63 mm |
| Separation between compartments | 2 mm |
| Number of filling holes | 2 |
| Radius of each filling hole | 1.5 mm |
| Total calculated filling volume | 20.59 mL |
| Filling material | Olive oil |

### CAD Design and Fabrication

1. Create the outer cylindrical geometry with a radius of 19.76 mm, centred at the origin (0, 0, 0).
2. Create two internal circular cavities with radii of 8.63 mm.
3. Position the first cavity at (9.63, 0, 0) mm and the second at (-9.63, 0, 0) mm.
4. Extrude the phantom body to a total height of 50 mm.
5. Maintain a fillable cavity height of 44 mm, with 3 mm thick upper and bottom layers.
6. Create two filling holes, each with a radius of 1.5 mm, in the upper cover.
7. Export the completed CAD components as STL files for 3D printing.
8. Fabricate and assemble the phantom components.

### Filling Volume

The theoretical filling volume is calculated as:

**V = 2πr²h**

where:
- r = 8.63 mm (radius of each compartment)
- h = 44 mm (fillable height)
- Number of compartments = 2

The calculated total filling volume is approximately **20.59 mL**, equivalent to approximately 10.30 mL per compartment.

---

## 3D Printing Settings for Phantom Fabrication

The single-compartment and two-compartment phantoms can be fabricated using the **Bambu Lab P1S 3D printer** and **Bambu Lab PLA Basic filament**.

To minimize the risk of olive oil leakage through the printed walls, bottom layer, and upper cover, the printing parameters should be adjusted in Bambu Studio to improve material density, layer adhesion, and liquid tightness.

### Recommended Printer and Filament Settings

| Parameter | Recommended Setting |
|---|---|
| 3D printer | Bambu Lab P1S |
| Slicing software | Bambu Studio |
| Filament | Bambu Lab PLA Basic |
| Filament diameter | 1.75 mm |
| Nozzle diameter | 0.4 mm |
| Build plate | Textured PEI Plate |
| Nozzle temperature | 220 °C |
| Build plate temperature | 55 °C |
| Layer height | 0.16 mm |
| Initial layer height | 0.20 mm |
| Outer wall line width | 0.42 mm |
| Inner wall line width | 0.45 mm |
| Wall loops | 6 |
| Sparse infill density | 99% |
| Sparse infill pattern | Rectilinear |
| Internal solid infill pattern | Rectilinear |
| Top shell layers | 12 |
| Bottom shell layers | 12 |
| Top shell thickness | Approximately 1.92 mm |
| Bottom shell thickness | Approximately 1.92 mm |
| Wall printing order | Inner/Outer |
| Infill/wall overlap | 20% |
| Outer wall printing speed | 30 mm/s |
| Inner wall printing speed | 50 mm/s |
| Sparse infill printing speed | 60 mm/s |
| Internal solid infill speed | 50 mm/s |
| Top surface printing speed | 30 mm/s |
| Initial layer printing speed | 20 mm/s |
| Initial layer infill speed | 30 mm/s |
| Flow ratio | Calibrated for the PLA Basic filament |
| Auxiliary part cooling fan | 0% |
| Part cooling fan | Use the calibrated PLA Basic profile |
| Seam position | Aligned, with seam quality verified |
| Supports | Enable only where required by the geometry |
| Brim | Optional, 5 mm if required |

> **Note:** These settings are recommended starting parameters intended to improve liquid tightness. Actual printing performance may vary depending on filament condition, extrusion calibration, printer condition, and environmental temperature. Verify the liquid tightness of each phantom before use.

### Configuring the Printing Settings in Bambu Studio

1. Download and launch [Bambu Studio](https://bambulab.com/en/download/studio).

2. Select the following printer and filament profiles:

   - **Printer:** Bambu Lab P1S
   - **Nozzle:** 0.4 mm
   - **Filament:** Bambu PLA Basic
   - **Build Plate:** Textured PEI Plate
   - **Process Profile:** 0.16 mm Optimal or the equivalent available profile.

3. Import the STL files of the single-compartment or two-compartment phantom into Bambu Studio.

4. Position the cylindrical phantom vertically, with its bottom surface in contact with the build plate.

5. Enable the advanced printing settings.

6. Under the **Quality** tab, configure the following parameters:

   - Layer height: 0.16 mm
   - Initial layer height: 0.20 mm
   - Outer wall line width: 0.42 mm
   - Inner wall line width: 0.45 mm
   - Seam position: Aligned

7. Under the **Strength** tab, configure the following parameters:

   - Wall loops: 6
   - Sparse infill density: 99%
   - Sparse infill pattern: Rectilinear
   - Top shell layers: 12
   - Bottom shell layers: 12
   - Infill/wall overlap: 20%

8. Under the **Speed** tab, reduce the printing speeds to improve layer adhesion:

   - Outer wall: 30 mm/s
   - Inner wall: 50 mm/s
   - Sparse infill: 60 mm/s
   - Internal solid infill: 50 mm/s
   - Top surface: 30 mm/s
   - Initial layer: 20 mm/s

9. Under the **Filament Settings**, configure the nozzle temperature and build plate temperature according to the recommended settings.

10. Perform flow rate and flow dynamics calibration for the selected PLA Basic filament before printing the phantom.

11. Slice the model and inspect the layer-by-layer preview carefully.

12. Verify that:

    - The cylindrical walls are fully formed without unintended gaps.
    - The bottom and upper layers contain continuous extrusion paths.
    - The internal phantom cavities remain empty.
    - The filling holes remain open.
    - The separating wall between the two compartments is continuous.
    - No unwanted support structures are generated inside inaccessible cavities.

13. Send the sliced model to the Bambu Lab P1S printer and begin printing.

14. Allow the printed phantom to cool before removing it from the build plate.

### Recommendations for Watertight and Oil-Tight 3D Printing

The following measures are recommended to minimize leakage through the printed phantom.

#### 1. Increase the Number of Wall Loops

Use six wall loops to increase the density of the cylindrical walls and minimize gaps between adjacent extrusion paths.

The actual number of wall extrusion paths is limited by the wall thickness specified in the CAD design. Inspect the sliced model to ensure that the available wall thickness is filled without unintended gaps.

#### 2. Increase the Sparse Infill Density

Set the sparse infill density to **99%** to minimize internal voids within the solid regions of the phantom.

This setting applies only to the solid regions of the CAD model and should not fill the intentionally designed internal cavities.

#### 3. Increase the Top and Bottom Shell Layers

Use at least 12 top and bottom shell layers to improve sealing of the upper cover and bottom layer.

Inspect the sliced model to ensure that the 3 mm thick upper and bottom layers are sufficiently dense and do not contain unintended gaps.

#### 4. Reduce the Outer and Inner Wall Printing Speeds

Reduce the outer and inner wall printing speeds to improve extrusion consistency and bonding between adjacent layers.

Slower printing speeds can reduce the likelihood of under-extrusion and improve the sealing of the cylindrical walls.

#### 5. Optimize the Nozzle Temperature

Use a nozzle temperature of approximately 220 °C as a starting point for Bambu Lab PLA Basic filament.

If insufficient layer adhesion is observed, adjust the nozzle temperature gradually within the manufacturer's recommended temperature range.

Avoid excessive nozzle temperatures that may cause material degradation, dimensional inaccuracies, or poor surface quality.

#### 6. Calibrate the Filament Flow Ratio

Perform filament flow rate calibration before printing.

Insufficient material extrusion can create small gaps between adjacent layers and result in liquid leakage. Ensure consistent extrusion without significant under-extrusion or excessive over-extrusion.

#### 7. Increase the Infill/Wall Overlap

Set the infill/wall overlap to approximately 20% to improve bonding between the infill and surrounding walls.

Inspect the sliced model to ensure continuous extrusion paths between the walls and the solid internal regions.

#### 8. Use Dry PLA Basic Filament

Ensure that the PLA Basic filament is dry before printing.

Moisture in the filament can cause inconsistent extrusion, small air bubbles, surface defects, and gaps between layers.

Follow the filament manufacturer's recommended drying and storage procedures.

#### 9. Inspect the Layer Seams

Inspect the vertical seam of the cylindrical phantom for gaps, pinholes, and inconsistent extrusion.

Adjust the seam position, flow dynamics, and printing parameters if leakage is observed along the seam.

#### 10. Ensure Proper Cover Fabrication

If the upper cover is fabricated separately, verify its dimensional accuracy and fit before assembly.

If the upper cover is integrated into the phantom design, inspect the sliced model to ensure that the unsupported internal surfaces can be printed successfully without trapping support material inside the phantom.

---

### Phantom Sealing and Waterproofing

Following 3D printing, inspect and seal the phantom as necessary before filling it with olive oil.

1. Visually inspect the printed phantom for cracks, pinholes, incomplete layers, and other printing defects.

2. Inspect the cylindrical walls, bottom layer, upper cover, and filling holes.

3. If the phantom has a separately printed upper cover, verify that the cover fits securely onto the phantom body.

4. Apply a thin layer of suitable, non-metallic, oil-resistant epoxy adhesive along the contact surfaces between the upper cover and the phantom body, where applicable.

5. Assemble the upper cover and ensure that the adhesive forms a continuous seal around the entire contact surface.

6. Allow the epoxy adhesive to cure completely according to the manufacturer's instructions.

7. If necessary, apply a thin layer of compatible epoxy resin to the internal surfaces of the phantom before final assembly to seal microscopic gaps between the printed layers.

8. Ensure that the filling holes remain accessible.

9. Avoid excessive adhesive or resin accumulation inside the cavities, as this may alter the phantom geometry and filling volume.

10. Perform a liquid tightness test before filling the phantom for MRI experiments.

> **Note:** Use non-metallic sealing materials without conductive or magnetic fillers. Ensure that the selected adhesive or epoxy resin is compatible with PLA and olive oil. Apply the sealing material only where necessary.

### Watertightness and Oil Leakage Testing

Before conducting MRI experiments, verify that the fabricated phantom is liquid-tight.

1. Fill the phantom with water through the designated filling hole or holes.

2. Temporarily seal the filling holes.

3. Dry the external surface of the phantom thoroughly.

4. Place the filled phantom on a clean, dry paper towel.

5. Leave the phantom undisturbed for approximately 24 hours.

6. Inspect the paper towel and the external surface of the phantom for signs of leakage.

7. Check the cylindrical walls, bottom layer, upper cover, and filling holes carefully.

8. For the two-compartment phantom, test each compartment separately to ensure that there is no leakage between the two compartments.

9. If leakage is observed, identify the affected region and apply a suitable sealant or adjust the printing parameters and reprint the phantom.

10. Repeat the watertightness test until no leakage is observed.

11. Empty the water and allow the internal cavities to dry completely before filling the phantom with olive oil.

12. Fill the phantom with olive oil, temporarily seal the filling holes, and repeat the leakage test for at least 24 hours.

13. Inspect the phantom again after filling and before placing it inside the MRI scanner.

> **Important:** Passing a water leakage test does not necessarily guarantee that the phantom will remain oil-tight. A separate olive oil leakage test should be performed before MRI experiments.

### 3D Printing Resources

- [Bambu Lab P1S 3D Printer](https://bambulab.com/en/p1)
- [Bambu Lab PLA Basic Filament](https://ca.store.bambulab.com/products/pla-basic-filament)
- [Bambu Studio Slicing Software](https://bambulab.com/en/download/studio)

---

## 3. Phantom Filling and MRI Imaging

Olive oil is used as the filling material for both phantom designs. Following 3D printing and liquid tightness testing, the phantoms are filled with olive oil, and the filling holes are permanently sealed using 3D-printed covers and a suitable adhesive.

### Phantom Filling and Sealing Procedure

1. 3D print the phantom and the corresponding filling-hole covers using Bambu Lab PLA Basic filament.

2. Inspect the printed phantom for cracks, pinholes, incomplete layers, and other printing defects.

3. Perform a watertightness test to ensure that there is no leakage through the cylindrical walls, bottom layer, or upper cover.

4. Empty the water and allow the internal cavities to dry completely.

5. Fill the internal cavities with olive oil through the designated filling holes using a syringe or a suitable filling tool.

6. Minimize trapped air bubbles to reduce image artifacts.

7. Clean and dry the surfaces surrounding the filling holes to ensure proper adhesive bonding.

8. Place the 3D-printed covers over the corresponding filling holes:

   - **Single-compartment phantom:** One 3D-printed filling-hole cover.
   - **Two-compartment phantom:** Two 3D-printed filling-hole covers.

9. Apply a suitable non-metallic, oil-resistant epoxy glue around the contact surfaces of the filling-hole covers.

10. Secure the covers in position, ensuring a continuous seal around each filling hole.

11. Remove any excess glue from the external surface of the phantom.

12. Allow the glue to cure completely according to the manufacturer's instructions.

13. Inspect the sealed phantom and perform a final olive oil leakage test for at least 24 hours.

14. Once the phantom has been confirmed to be liquid-tight, it is ready for MRI experiments.

### MRI Signal Acquisition and Imaging

1. Place the filled and sealed phantom inside the RF coil of the ERNIE low-field MRI scanner.
2. Position the phantom within the scanner's imaging region.
3. Perform RF coil tuning and impedance matching with the phantom in place.
4. Perform Larmor frequency and RF pulse calibration.
5. Acquire MRI signals and images using the appropriate pulse sequence.

### Important Notes

- Ensure that the 3D-printed filling-hole covers fit securely before applying glue.
- Use an adhesive compatible with both PLA Basic filament and olive oil.
- Avoid adhesives containing metallic, magnetic, or conductive fillers.
- Remove any olive oil residue from the bonding surfaces before applying glue.
- Allow the adhesive to cure completely before conducting MRI experiments.
- Verify that there is no leakage from the filling holes, cylindrical walls, or bottom layer.
- For the two-compartment phantom, verify that there is no leakage between the two compartments.
## 4. CAD Files

The CAD designs and STL files for the single-compartment and two-compartment phantoms are provided in this folder. These files can be used to reproduce, fabricate, or modify the phantoms for similar low-field MRI experiments.

### Notes

- All geometric dimensions are specified in millimetres (mm).
- The calculated volumes represent ideal cylindrical cavities and may differ slightly from actual filling volumes due to manufacturing tolerances and additional CAD features.
- The outer diameter of both phantom designs is 39.52 mm.
- Verify dimensional accuracy, cover fit, and liquid tightness before conducting MRI experiments.
- The exact positions of filling holes and the cover assembly should follow the provided CAD files.
