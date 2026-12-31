
# AChE-phytochemical-docking

**In Silico Virtual Screening of Medicinal Plant-Derived Phytochemicals Against Human Acetylcholinesterase (AChE) for Alzheimer's Disease Research**

## About the Project

Acetylcholinesterase (AChE) is an enzyme responsible for the breakdown of acetylcholine, a neurotransmitter involved in communication between nerve cells. Alterations in cholinergic signalling are associated with cognitive impairment in Alzheimer's disease.

This project focuses on the molecular docking-based investigation of selected medicinal plant-derived phytochemicals against human acetylcholinesterase (AChE). Donepezil was used as the reference ligand for docking protocol validation, while galantamine was included as a reference inhibitor for comparison with the selected phytochemicals.

The study aims to compare predicted binding affinities and protein–ligand interactions to explore the potential of these compounds as AChE inhibitors.

## Objectives

1. To study human acetylcholinesterase (AChE) as a molecular target relevant to Alzheimer's disease.
2. To retrieve and prepare the AChE protein structure and selected ligand molecules for molecular docking.
3. To validate the docking protocol through redocking of the co-crystallised Donepezil ligand.
4. To investigate the predicted binding affinities of galantamine and selected medicinal plant-derived phytochemicals against AChE.
5. To analyse and compare protein–ligand interactions using molecular visualisation tools.

## Methodology

The study involves the following steps:

1. Retrieval of the human acetylcholinesterase protein structure (PDB ID: 4EY7) from the RCSB Protein Data Bank.
2. Preparation of the protein structure, including selection of chain A and removal of unwanted molecules.
3. Preparation of Donepezil, Galantamine and selected phytochemical ligands for docking.
4. Redocking of the co-crystallised Donepezil ligand to validate the docking protocol.
5. Molecular docking using AutoDock Vina.
6. Analysis of two-dimensional protein–ligand interactions using BIOVIA Discovery Studio.
7. Three-dimensional visualisation of protein–ligand complexes using PyMOL.
8. Comparison and interpretation of docking scores and interaction profiles.

## Software and Tools

- **AutoDock Vina 1.1.2:** Molecular docking and prediction of binding affinity.
- **AutoDockTools 1.5.7:** Preparation of receptor and ligand files in PDBQT format.
- **PyMOL:** Three-dimensional visualisation of protein–ligand complexes and redocking validation.
- **BIOVIA Discovery Studio Visualizer:** Two-dimensional protein–ligand interaction analysis and surface property visualisation.
- **RCSB Protein Data Bank:** Retrieval of the human AChE protein structure (PDB ID: 4EY7).

## Project Status

- [x] Protein structure retrieval and preparation
- [x] Ligand preparation
- [x] Docking protocol validation through Donepezil redocking
- [x] Molecular docking of selected compounds
- [x] Protein–ligand interaction analysis
- [x] Three-dimensional complex visualisation
- [x] Completion of comparative docking analysis
- [x] Preparation of the main project report
- [x] Preparation of the separate molecular docking results document
- [x] Final review and documentation check

## Target Protein

- **Protein:** Human Acetylcholinesterase (AChE)
- **PDB ID:** 4EY7
- **Chain:** A

## Docking Software and Parameters

- **Docking software:** AutoDock Vina 1.1.2
- **Exhaustiveness:** 8
- **Grid box dimensions:** 22 × 22 × 22 Å
- **Reference ligand:** Donepezil (E20)
## Comparative Docking Results

Molecular docking was performed for five compounds against human acetylcholinesterase (AChE). Donepezil was used as the reference ligand, Galantamine as a reference inhibitor, and Withanolide A, Curcumin and Quercetin as selected medicinal plant-derived phytochemicals.

| Compound | Role | Binding Affinity (kcal/mol) |
|---|---|---:|
| Donepezil | Reference ligand | −12.2 |
| Galantamine | Reference inhibitor | −10.5 |
| Withanolide A | Phytochemical | −10.6 |
| Curcumin | Phytochemical | −10.9 |
| Quercetin | Phytochemical | −10.2 |

Among the selected phytochemicals, Curcumin showed the most favourable predicted binding affinity, with a docking score of −10.9 kcal/mol.

The redocking validation of Donepezil produced an RMSD value of 0.383 Å based on 28 matched atoms.

## Repository Structure

- `01_Protein` – Protein structure and prepared receptor files
- `02_Ligands` – Selected ligand structures
- `03_Prepared_Files` – Prepared protein and ligand files
- `04_Docking_Results` – Molecular docking output files
- `05_Interaction_Analysis` – Protein–ligand interaction analysis
- `06_ADMET` – Reserved for possible future ADMET analysis
- `07_Figures` – Molecular visualisation images and figures
- `08_Report` – Main project report
- `09_Results` – Separate detailed molecular docking results document

## Future Scope

The project can be extended through ADMET prediction, drug-likeness evaluation and molecular dynamics simulations. Further experimental studies, including in vitro acetylcholinesterase inhibition assays, may also be performed to validate the computational findings.

---

**Project Focus:** Molecular Docking | Acetylcholinesterase | Phytochemicals | Alzheimer's Disease
