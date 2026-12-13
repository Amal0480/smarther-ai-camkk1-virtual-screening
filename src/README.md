# Source Code

This directory contains the Python source code developed for the SmartHer AI CAMKK1 virtual screening project.

The objective is to organize the computational workflow into reusable and documented modules.

## Planned structure

- `data_processing.py`: bioactivity data cleaning, standardization and preprocessing.
- `molecular_features.py`: molecular representation and feature generation using RDKit.
- `model_training.py`: machine-learning model training and evaluation using scikit-learn.
- `external_validation.py`: evaluation on external literature compounds.
- `virtual_screening.py`: large-scale molecular screening and prediction.
- `candidate_selection.py`: chemical-quality filtering, diversity analysis and candidate prioritization.
- `docking_validation.py`: scripts supporting structural validation and docking-result analysis.

These filenames describe the intended organization. They should only be added when the corresponding code has actually been implemented and reviewed.

## Main technologies

- Python
- RDKit
- scikit-learn
- Rosetta

## Reproducibility

Each script should include:

- A description of its purpose.
- Required input files and expected formats.
- Dependencies and library versions.
- Clear output descriptions.
- Comments explaining important computational steps.

Large datasets, temporary files, credentials and environment-specific configuration files should not be committed to the repository.
