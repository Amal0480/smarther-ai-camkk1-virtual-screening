# Data

This directory documents the datasets and molecular data
used in the SmartHer AI CAMKK1 virtual screening workflow.

## Data sources

The project uses publicly available resources:

- ChEMBL: bioactivity data.
- BindingDB: protein–ligand binding data.
- ZINC20: chemical library used for large-scale screening.
- RCSB Protein Data Bank: CAMKK1 structural data, including PDB 6CCF.

## Directory structure

- `metadata/`: dataset sources, descriptions and data dictionaries.
- `external/`: original downloaded datasets (not necessarily tracked by Git).
- `processed/`: curated and processed datasets generated during analysis.

## Data handling

Large original datasets are not stored in this repository.
The source, version or retrieval date, processing steps and
file descriptions should be documented whenever available.

## Important note

Only data that may legally and ethically be redistributed
will be included in the public repository.
