# ERNIE Gradient Filter

This folder contains the CAD files required for the 3D printing and assembly of the gradient filter circuit casing and its cover for the ERNIE educational low-field MRI scanner.
## Gradient Filter Circuit Shielding

The gradient filter circuit casing and its cover are shielded with copper foil to reduce electromagnetic interference (EMI) during MR signal acquisition.

### Shielding and Assembly Procedure

1. **3D print the casing and its cover:** Download and print the following CAD files using PLA filament:
   - [Gradient Filter Casing](https://github.com/CAMERA-MRI/IMAGINE/blob/main/ERNIE/ERNIE_Gradient_System/ERNIE_Gradient_Filter/gradient_filter_circuit_shield.stl)
   - [Gradient Filter Casing Cover](https://github.com/CAMERA-MRI/IMAGINE/blob/main/ERNIE/ERNIE_Gradient_System/ERNIE_Gradient_Filter/Gradient_coil_filter_shielding_cover_August_17_2026.stl)

2. **Apply copper shielding:** Cover the entire gradient filter casing and its cover with [Copper Shielding Foil (3M 1181, DigiKey)](https://www.digikey.ca/en/products/detail/3m-tc-/1181-1-6/2649455). Ensure adequate coverage and electrical continuity between adjacent sections of the copper foil.

3. **Secure the copper shielding:** If necessary, use [Epoxy Glue](https://www.google.com/search?q=epoxy+glue) to securely attach the copper foil to the 3D-printed casing and its cover. Avoid applying epoxy between overlapping copper surfaces where electrical contact is required.

4. **Inspect and assemble:** Allow the epoxy glue to cure completely before installing the gradient filter circuit and attaching the casing cover. Ensure electrical continuity between the casing and its cover, and prevent direct contact between the conductive shielding and exposed PCB components or terminals.

5. **Ground the shielding:** Connect the copper shielding to the designated system grounding point in accordance with the scanner's grounding configuration.

---
