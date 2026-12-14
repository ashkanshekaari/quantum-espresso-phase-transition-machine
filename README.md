# Quantum ESPRESSO Phase Transition Machine

**A graphical application for calculating phase transition from only cp.pos of Quantum ESPRESSO**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24732838.svg)](https://doi.org/10.5281/zenodo.24732838)

**Version:** 1.0.1  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** NC-REUL v1.0

---

## Overview

Quantum ESPRESSO Phase Transition Machine is a graphical software application developed for analyzing molecular dynamics (MD) trajectories and investigating temperature-dependent structural properties and phase transitions in atomic systems.

The application provides automated computational tools for studying atomic arrangements, structural evolution, and dynamical behavior.

It is designed to simplify the post-processing of molecular dynamics simulations through an accessible graphical interface.

## Features

- Graphical User Interface (GUI)
- Radial Distribution Function (RDF) analysis
- Mean Square Displacement (MSD) calculation for individual atoms
- Lindemann index calculation
- Automated trajectory analysis
- Numerical output generation
- Visualization-ready analysis results

## Input Data

The application accepts atomic trajectory data in the Quantum ESPRESSO `cp.pos` format.

Trajectory files generated using other molecular dynamics packages can also be analyzed after conversion to a compatible `cp.pos` format.

## How to Use

1. Load the Quantum ESPRESSO `cp.pos` file or a compatible atomic trajectory file.
2. Replace the default parameters with the settings corresponding to your molecular dynamics simulation.
3. Click on **Run Analysis**.
4. Access the generated results in the `results` directory.

## Analysis Methods

### 1. Radial Distribution Function (RDF)

The RDF describes the spatial distribution of atoms relative to one another and provides information about local atomic ordering and structural organization.

### 2. Mean Square Displacement (MSD)

The MSD measures atomic displacement over time and provides information about atomic mobility and dynamical behavior.

The software calculates MSD separately for individual atoms.

### 3. Lindemann Index

The Lindemann index is used to investigate structural fluctuations and identify changes in atomic ordering.

It provides a useful indicator for studying temperature-dependent structural stability and melting-related behavior.

## Output

The application automatically generates numerical results for the implemented analysis methods.

The output files are saved in the `results` directory.

These files can be used for further scientific analysis, plotting, and interpretation.

## Installation and Execution

Download the precompiled Linux executable from the [GitHub Releases](../../releases) page.

Open a terminal in the download directory and execute:

```bash
chmod +x Quantum-ESPRESSO-Phase-Transition-Machine
./Quantum-ESPRESSO-Phase-Transition-Machine
```

No separate Python environment or package installation is required when using the precompiled executable.

## Scientific Reference

The computational methods and scientific background are related to the following publication:

Shekaari, A., and Jafari, M. (2019).

**Finite temperature properties and phase transition behavior of quasi-planar B36 nanocluster from first principles.**

*Materials Research Express*, 6(2), 025014.

https://doi.org/10.1088/2053-1591/aaeaa6

## How to Cite This Software

If you use this software in your research, please cite:

Shekaari, A. (2026). *Quantum ESPRESSO Phase Transition Machine* (Version 1.0.0). Zenodo.

https://doi.org/10.5281/zenodo.24732838

## License

This software is distributed under the **Ashkan Shekaari Non-Commercial Research and Educational Use License (NC-REUL), Version 1.0**.

The license permits free use for non-commercial academic research, scientific investigation, teaching, education, and personal learning.

Commercial use requires prior written permission from the copyright holder.

Please refer to the accompanying `LICENSE` file for the complete terms and conditions.

## Author

**Ashkan Shekaari, Ph.D.**

Solid-State Physics  
ORCID: [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)

---

How-to-run Example
[https://github.com/user-attachments/assets/ea0dc64a-fbfb-4f4e-a87e-3a3a4bf13885](https://github.com/user-attachments/assets/ea0dc64a-fbfb-4f4e-a87e-3a3a4bf13885)

**Quantum ESPRESSO Phase Transition Machine — Version 1.0.1**

Copyright © 2026 Ashkan Shekaari. All rights reserved.
