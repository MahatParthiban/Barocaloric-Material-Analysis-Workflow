# Barocaloric Material Analysis Workflow

Undergraduate thesis codebase for analysing high-pressure differential scanning
calorimetry (HPDSC) data from barocaloric materials. Developed at Queen Mary
University of London under the supervision of Professor Anthony Phillips.

---

## Author

**Mahat Parthiban**  
Undergraduate Final Year Project  
School of Physics and Astronomy, Queen Mary University of London 
Centre for Condensed Matter Physics
Supervisor: Professor Anthony Phillips  
Academic Year: 2025-26

---

## Overview

This repository contains the Python-based analysis workflow developed for the
undergraduate final year project with the Phillips research group at Queen Mary University of London. 
The code was independently developed to process and analyse heatflow data obtained via HPDSC, following
the thermodynamic conventions established in the literature.

The workflow covers:
- Synthetic data generation replicating the format of real HPDSC output
- Baseline correction of heatflow signals
- Calculation of enthalpy and entropy changes via trapezoidal integration
- Heatflow visualisation
- Isothermal, isobaric, and total reversible entropy change

---

## Important Note on Data

The real experimental data obtained during this project cannot be included in
this repository as the results have not yet been formally published. All CSV
files included here are synthetic datasets generated to replicate the structure
and format of the real data, for the sole purpose of demonstrating the
workflow. Results produced from the synthetic data are not representative of
the actual material properties. Graphs using the real data are included at the end 
to demonstrate the quality of the code but titles were omitted to censor the exact
compound investigated.

---

## Requirements

Dependencies:
- `pandas`
- `numpy`
- `matplotlib`
- `scipy`
---


## Cited Works

The code within this project is based on the mathematical frameworks described in the following papers:

[1] Bermúdez-García JM, et al. Giant barocaloric effect in the ferroic
organic–inorganic hybrid [TPrA][Mn(dca)₃] perovskite under easily accessible
pressures. Nat Commun. 2017;8:15715.

[2] Pérez-Sánchez MA, et al. Barocaloric Effects in the Solid State.
Bristol: IOP Publishing; 2018.

[3] Cirillo L, Greco A, Masselli C. Cooling through barocaloric effect:
a review of the state of the art up to 2022. Therm Sci Eng Prog. 2022;33:101380.

---

## Acknowledgements

This project was supervised by Professor Anthony Phillips at Queen Mary
University of London. The analysis conventions follow those established by
Bermúdez-García et al. (2017) and Pérez-Sánchez et al. (2018).


## Decleration on the use of AI
Generative artificial intelligence tools were used to remove and replace any mention of the researched materials within the code, 
including the renaming of variables and comments. 




