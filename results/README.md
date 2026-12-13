# Results

This directory contains the computational results generated during the SmartHer AI CAMKK1 virtual screening workflow.

## Main results

The project currently reports the following preliminary computational results:

### 1. Large-scale virtual screening
- Initial chemical library: 10,071,919 ZINC20 molecules.
- Initial shortlist: 29,996 molecules.
- Final shortlist after chemical-quality and diversity filtering: 17 candidates.

### 2. Machine learning evaluation
- Target: CAMKK1.
- Model: Random Forest baseline.
- External evaluation: 4 literature compounds.
- Reported external MAE: 0.346 pIC50.

This external evaluation is preliminary because of the small number of compounds.

### 3. Docking validation
The docking workflow was assessed using the CAMKK1–Hesperadin experimental complex (PDB: 6CCF).

- 26 out of 200 sampled poses had an RMSD below 2 Å.
- All 20 top-ranked poses, selected using Rosetta interface score, had an RMSD below 2 Å.
- Best reported pose RMSD: 0.079 Å.

## Directory structure

- `figures/`: plots and visualizations.
- `tables/`: evaluation metrics and candidate-ranking tables.
- `summaries/`: concise reports of screening and validation results.

## Interpretation and limitations

The shortlisted molecules are computationally prioritized candidates, not experimentally confirmed CAMKK1 inhibitors.

Docking validation assesses the performance of the structural workflow and does not establish the biological activity of the shortlisted compounds.

Only results generated and checked during the project should be added to this directory.
