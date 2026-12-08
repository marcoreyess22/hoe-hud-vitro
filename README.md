# Holographic Optical Element (HOE) for an Automotive HUD on a Vitro Windshield

Simulation files and analysis code for the final challenge of **F2005B – Análisis de Fenómenos Ópticos** (Tecnológico de Monterrey, group 601, December 2026), developed with **Vitro** as industry partner (*socio formador*).

The project designs and evaluates, entirely in simulation, a **reflective holographic optical element (HOE)** placed on laminated windshield glass so that a driver sees a **virtual image 2 m away**, as in a head-up display (HUD). The model is built in six stages, starting from a flat HOE that reconstructs a single point and ending with an HOE whose curvature comes from Vitro's windshield CAD and that forms a recognizable extended image.

**Team 2:** Carlos Emiliano Ramírez Martínez, Elsa Laura Lazcano González, Andrés Riojas Garza, Marco Antonio Reyes Minjárez, Emil Winkler Partida, David Alfonso Bueno Nachón

**Instructors:** Raúl Ignacio Hernández Aranda, Adad Yepiz Escalante

---

## Repository contents

The numeric prefix of each OpticStudio file follows the order in which the models were built. The table maps each file to the stage of the report where it is used.

| File | Report stage | What it is |
|---|---|---|
| `01_modeloPlanoPuntual.zmx` | 1 – Point holographic design | Flat reflective HOE (`Hologram 1` surface) with one illumination field (Y = −50°). Used for the Single Ray Trace check of the reconstructed direction. |
| `caddd65.txt` | 2 – Windshield curvature | Height (sag) map of a 50 × 50 mm patch of face 37 of Vitro's windshield CAD, exported with OpticStudio's *NSC Surface Sag* tool: 65 × 65 points (4,225), spacing 0.78125 mm. UTF-16 text with a 15-line header; heights in mm. |
| `Ajuste_cuadratico_CAD.ipynb` | 2 – Windshield curvature | Python notebook that fits a second-order polynomial to `caddd65.txt`, computes the fit residuals and the two principal radii of curvature used for the toroidal HOE. |
| `02_hoeCurvoToroidal.zmx` | 2 – Windshield curvature | Curved HOE: `Toroidal Hologram` surface with the two radii from the notebook and the same construction beams, wavelength, diffraction order and aperture as stage 1. |
| `02_hoePlanoControlToroidal.zmx` | 2 – Windshield curvature | Flat control: same `Toroidal Hologram` surface and beams but with zero curvature, so the effect of the curvature can be isolated. |
| `03_cuadriculaMulticampo.zmx` | 3 – Multiple-point reconstruction | Curved HOE with 25 fields forming a 5 × 5 grid over an 80 × 30 mm target region. The 25 fields are split across 3 configurations (12 + 12 + 1) in the Multi-Configuration Editor. Footprint and spot diagrams. |
| `03_flecha.zmx` | 4 – Recognizable pattern | Same curved HOE with the 25 target positions redistributed into the outline of an arrow (illumination angle computed for each position), also split across 3 configurations. |
| `03_curvoMulticampoFlechaPuntos.zmx` | 3–4 – Comparison | Two configurations on the curved HOE: configuration 1 holds 12 of the grid fields and configuration 2 holds 12 of the arrow fields. |
| `04_curvoFlechaContinua.zmx` | 5 – Extended image; 6 – Focus | Curved HOE with a single nominal field (Y = −50°) followed by a coordinate break (decenter Y = 700 mm, tilt −30°) and an evaluation surface at the virtual image 2 m from the eye (`PROYECCION_INVERSA_VIRTUAL_2M`). Base model for the *Image Simulation* of the arrow bitmap and for the RMS-spot and *RMS vs Focus* checks. |
| `05_curvoPupila_4MM.zmx` | 6 – Optical validation | Curved HOE with 12 arrow fields evaluated at the driver's eye: thickness −519.6 mm and coordinate break (decenter Y = −300 mm, tilt −30°) to the eye position, plus a circular 4 mm pupil (`PUPILA_OJO_4MM`). Used for the footprint diagram on the pupil. |
| `requirements.txt` | – | Python dependencies for the notebook. |

Not included in this repository: Vitro's original CAD file and the arrow bitmap used as the source in *Image Simulation*.

---

## Optical model and design parameters

Local coordinate system: origin at the center of the HOE, *z* normal to its surface, *y* along the vertical direction of the windshield. The projector sits on the dashboard and the HOE redirects its light toward the driver.

| Parameter | Value |
|---|---|
| Wavelength | 532 nm (all stages) |
| Windshield tilt β | 30° from vertical |
| Illumination angle θ<sub>in</sub> | 50° from the HOE normal, modeled as a plane wave (field Y = −50°) |
| Eye–HOE distance *s* | 600 mm → eye at (0, 300, 519.6) mm |
| Virtual image distance *D* | 2 m from the eye → 1,400 mm from the HOE, at (0, −700, −1212.4) mm |
| HOE aperture | 50 × 50 mm square |
| Diffraction order | −1 |
| Construction point 1 | Far point along −k<sub>in</sub> (≈10<sup>8</sup> mm in stage 1, ≈10<sup>10</sup> mm in later files) to approximate a plane wave |
| Construction point 2 | (0, 700, 1212.4) mm (sign convention of OpticStudio's construction beams) |
| Toroidal HOE, radius in the YZ plane | −3,824.9 mm |
| Toroidal HOE, radius of rotation | −4,158.9 mm |

**Curvature extraction (notebook).** The sag map is fitted by least squares (`numpy.linalg.lstsq`, design matrix of 4,225 × 6) to

$$z(x,y)=a_0+a_1x+a_2y+a_3x^2+a_4xy+a_5y^2 .$$

The first and second derivatives at the patch center build the first and second fundamental forms of the surface; the generalized eigenvalue problem is solved with `scipy.linalg.eigh`, the eigenvalues are the principal curvatures κ<sub>i</sub>, and the radii are R<sub>i</sub> = 1/κ<sub>i</sub>. Because the two radii differ, a toroidal hologram was used instead of a spherical one.

---

## Requirements

**Optical simulation**
- Ansys Zemax OpticStudio (commercial software; a license is required). The files were saved with a 2026 release under a student license, so older releases may not open them or may drop settings.
- `.zmx` files are UTF-16 text, as written by OpticStudio. Open them in OpticStudio rather than editing them by hand.

**Curvature fit**
- Python 3.10 or newer (developed with Python 3.13)
- `numpy`, `scipy`, `matplotlib`, `jupyter` (see `requirements.txt`)

---

## How to reproduce

### 1. Curvature fit (Python)

```bash
pip install -r requirements.txt
jupyter notebook Ajuste_cuadratico_CAD.ipynb     # then Run All
# or, without opening the browser:
jupyter nbconvert --to notebook --execute Ajuste_cuadratico_CAD.ipynb --output ejecutado.ipynb
```

`caddd65.txt` must be in the same folder as the notebook.

**Input:** `caddd65.txt` (65 × 65 sag map, mm).
**Outputs:** the six fit coefficients, the residual statistics, the two principal radii, and the residual map saved as `residuales_CAD_rosa_amarillo_naranja.png` and `.pdf`.

**Expected result** (reproduced from a clean run with numpy 2.5, scipy 1.18, matplotlib 3.11):

```
Puntos utilizados: 4225
a0 = 944.936505   a1 = 0.503028   a2 = 0.089493
a3 = -1.691689e-04   a4 = -1.201269e-05   a5 = -1.479479e-04
error RMS: 0.290 micrometros
error maximo absoluto: 1.100 micrometros
Radio 1: -3824.9 mm
Radio 2: -4158.9 mm
```

### 2. Optical model (OpticStudio)

Open the files in order and run the analyses listed below. Files with several configurations must be evaluated in each configuration to cover all 25 fields.

| File | Analysis | Expected result |
|---|---|---|
| `01_modeloPlanoPuntual.zmx` | 3D Layout; Single Ray Trace (field 1, Px = Py = 0, 532 nm, *Direction Cosines*) | Output direction (0, 0.500029, 0.866008) → θ<sub>out</sub> = 30.002°, vs 30° expected; Y = −300.2456 mm on the image surface |
| `02_hoeCurvoToroidal.zmx` vs `02_hoePlanoControlToroidal.zmx` | Lens Data Editor; ray trace | Same beams and aperture; only the curvature changes |
| `03_cuadriculaMulticampo.zmx` | Footprint Diagram (HOE surface); Standard Spot Diagram | All 25 fields fall inside the 50 × 50 mm aperture, the outer columns at the edge; near-point spot at the central field, growing and tilting toward the corners |
| `03_flecha.zmx`, `03_curvoMulticampoFlechaPuntos.zmx` | Footprint Diagram; Spot Diagram | Arrow outline built from discrete points; same off-axis spot trend |
| `04_curvoFlechaContinua.zmx` | Image Simulation (arrow bitmap as source, field position −50°, field height 2.80°, 5 × 5 PSF grid, 532 nm) | Continuous, recognizable arrow with visible aberrations toward the edges; PSFs differ across the grid |
| `04_curvoFlechaContinua.zmx` | RMS spot radius with the evaluation plane at 1.80, 2.00 and 2.20 m from the eye; RMS vs Focus (±100 mm) | ≈2,671.94 µm at 1.80 m and 2.20 m vs 0.002 µm at 2.00 m; minimum at the nominal plane |
| `05_curvoPupila_4MM.zmx` | Footprint Diagram on the 4 mm pupil | Rays from several fields reach the pupil, but the whole image is not guaranteed to be visible from one fixed eye position |

The RMS spot values are geometric ray-trace quantities of an idealized model: 0.002 µm is not a physical image size and not a measurement of eye accommodation.

---

## Scope and limitations

- Single wavelength (532 nm). Illumination is angularly idealized: Bragg selectivity, diffraction efficiency, recording-material properties and fabrication tolerances are not modeled.
- The toroidal surface is a local approximation of the CAD patch, not an exact copy: the patch tilt and the orientation of its principal axes were not carried into OpticStudio. The 0.290 µm RMS error validates the polynomial fit to the CAD, not the toroid against the real windshield.
- The aberrations seen in the spot diagrams, the PSF grid and the simulated image were characterized but not corrected.
- All results are numerical; nothing was validated experimentally.

Suggested next steps from the report: optimize the holographic geometry for multiple fields, improve PSF uniformity, study the eyebox and pupil coverage, and model the physical hologram (efficiency, angular dependence, tolerances).

---

## Data provenance

`caddd65.txt` was extracted from the windshield CAD model that Vitro provided to the course for this challenge. It is shared here only so the results in the report can be reproduced; check with Vitro before reusing it for anything else.

## References

1. Ansys Zemax. *Toroidal Hologram*. OpticStudio User Guide. https://ansyshelp.ansys.com/public/Views/Secured/Zemax/v251/en/OpticStudio_User_Guide/OpticStudio_Help/topics/Toroidal_Hologram_sequential_surfaces_lens_data_editor.html
2. Ansys Zemax. *Toroidal*. OpticStudio User Guide. https://ansyshelp.ansys.com/public/Views/Secured/Zemax/v251/en/OpticStudio_User_Guide/OpticStudio_Help/topics/Toroidal.html
