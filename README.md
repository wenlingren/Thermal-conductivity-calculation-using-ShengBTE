# Thermal Conductivity Calculation Using ShengBTE

This repository contains a ShengBTE workflow for calculating lattice thermal
conductivity from second-, third-, and optional fourth-order interatomic force
constants (IFCs). The workflow combines VASP force calculations, Phonopy,
thirdorder/fourthorder IFC generation, and ShengBTE post-processing.

The main step-by-step documentation is in
[`shengbte-ifc-workflow.ipynb`](shengbte-ifc-workflow.ipynb). The workflow
diagram is shown below.

![ShengBTE workflow](ShengBTE_workflow.png)

## Repository layout

```text
.
├── 2nd/                         # Second-order IFC workflow files
├── 3rd/                         # Third-order IFC workflow files
├── 4th/                         # Fourth-order IFC workflow files
├── 4tc/                         # ShengBTE inputs and thermal-conductivity outputs
├── ShengBTE_workflow.png        # Workflow diagram
└── shengbte-ifc-workflow.ipynb  # Executable workflow notebook
```

Important files:

- `2nd/POSCAR`, `3rd/POSCAR`, `4th/POSCAR`: primitive/input structures used for
  displaced-supercell generation.
- `2nd/FORCE_CONSTANTS_2ND`: second-order force constants generated with
  Phonopy.
- `3rd/FORCE_CONSTANTS_3RD`: third-order force constants generated with
  `thirdorder_vasp.py`.
- `4th/FORCE_CONSTANTS_4TH`: optional fourth-order force constants generated
  with the fourth-order ShengBTE extension workflow.
- `4tc/CONTROL`: ShengBTE control file.
- `4tc/FORCE_CONSTANTS_2ND`, `4tc/FORCE_CONSTANTS_3RD`,
  `4tc/FORCE_CONSTANTS_4TH`: force constants copied into the ShengBTE run
  directory.
- `4tc/K*/`: ShengBTE output directories for temperature-dependent calculations.

Raw VASP displacement calculation folders such as `job-*` are intentionally
ignored by Git because they are large generated data. Keep them in local or
archival storage if full reproducibility from raw forces is required.

## Requirements

Install and configure the following tools in your local workstation or HPC
environment before running the notebook workflow:

- VASP
- Phonopy
- ShengBTE
- `thirdorder_vasp.py` from the ShengBTE third-order tools
- Fourth-order ShengBTE extension tools, if using fourth-phonon scattering
- Python with Jupyter Notebook or JupyterLab

The notebook contains local command-path checks because Jupyter kernels may not
inherit the same `PATH`, module environment, or conda environment as an
interactive terminal.

## Workflow summary

1. Prepare relaxed structures and VASP input files.
2. Generate second-order displaced structures in `2nd/` with Phonopy.
3. Run the required VASP force calculations for each second-order displacement.
4. Collect second-order forces and write `FORCE_CONSTANTS_2ND`.
5. Generate third-order displaced structures in `3rd/` with `thirdorder_vasp.py`.
6. Run VASP force calculations for the third-order displacements.
7. Collect third-order forces and write `FORCE_CONSTANTS_3RD`.
8. Optionally repeat the displacement, VASP, and collection workflow for
   fourth-order IFCs in `4th/`.
9. Copy the IFC files into `4tc/`, edit `CONTROL` as needed, and run ShengBTE.
10. Analyze the thermal-conductivity output files in the `4tc/K*/` directories.

See `shengbte-ifc-workflow.ipynb` for executable commands and additional notes.

## Notes

- The sample ShengBTE calculation uses a `3 3 3` supercell in `CONTROL`.
- The sample `CONTROL` file enables four-phonon scattering with
  `four_phonon=.TRUE.` and convergence checks with `convergence=.TRUE.`.
- Verify element names, pseudopotentials, supercell size, q-grid, and cutoff
  parameters before reusing the workflow for a new material.

## Citation

If this workflow is used in published work, cite the underlying software
packages and methods, including VASP, Phonopy, ShengBTE, and any third- or
fourth-order IFC tools used in the calculation.
