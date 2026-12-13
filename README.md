# SmartHer AI

### AI-assisted virtual screening for CAMKK1

> **Turning massive chemical spaces into a focused, informed shortlist of therapeutic candidate compounds.**

SmartHer AI is a research proof of concept for prioritizing molecules for further investigation against **calcium/calmodulin-dependent protein kinase kinase 1 (CAMKK1)**. It combines curated bioactivity data, a target-specific machine-learning baseline, large-scale chemical-library screening, chemical-quality and diversity filters, and optional structure-based validation.

**Project status:** computational proof of concept. This is not a clinically validated drug-discovery platform, and its predictions require further computational and experimental validation.

---

## The problem

Early-stage drug discovery can involve millions of possible molecules, while experimental testing is constrained by time, cost, and laboratory capacity. The challenge is therefore not only finding molecules, but deciding which candidates deserve attention first.

SmartHer AI explores a workflow for narrowing a very large chemical search space into a smaller, more interpretable and chemically diverse shortlist for follow-up investigation.

## Intended users

- Academic drug-discovery researchers
- Computational biologists and cheminformaticians
- Medicinal-chemistry teams
- Early-stage biotechnology groups working with large chemical libraries or data-scarce targets

## Origin and opportunity

The initial idea was inspired by the challenge's focus on girls and young women and by the need for better approaches to women's health, including polycystic ovary syndrome (PCOS). The concept subsequently broadened into a reusable candidate-prioritization workflow for therapeutic targets with limited target-specific data.

CAMKK1 was selected as the proof-of-concept target because public bioactivity information and a relevant experimental protein–ligand structure were available. **The choice of CAMKK1 as a computational test case should not be interpreted as evidence that CAMKK1 is a validated PCOS therapeutic target.**

## What the proof of concept currently includes

### 1. CAMKK1 bioactivity data and a target-specific baseline

Public CAMKK1 bioactivity data were curated from resources including [ChEMBL](https://www.ebi.ac.uk/chembl/) and [BindingDB](https://www.bindingdb.org/). A target-specific machine-learning baseline was developed using a Random Forest approach.

A preliminary external check against **four literature compounds** gave:

- **MAE = 0.346 pIC50 units**
- **External comparison size: n = 4 compounds**

This is a small preliminary evaluation set. It should not be interpreted as definitive evidence of generalization or prospective predictive performance. The exact compound identities, literature references, measurement-selection rules, and calculation script should be documented with the corresponding analysis before the result is treated as a robust benchmark.

### 2. Large-scale chemical-library screening

The workflow screened **10,071,919 molecules from ZINC20** and produced:

| Screening stage | Number of molecules |
|---|---:|
| ZINC20 input library | 10,071,919 |
| Initial shortlist | 29,996 |
| Retained after chemical-quality and diversity filters | 17 |

The shortlist is intended for prioritization and further investigation, not as a set of experimentally confirmed CAMKK1 inhibitors. The exact filtering thresholds, applicability-domain rules, diversity method, and software parameters should be provided in the methods/scripts accompanying a reproducible release.

### 3. Structural validation: CAMKK1–Hesperadin redocking

The docking workflow was evaluated using the experimental CAMKK1A–Hesperadin complex **PDB: [6CCF](https://www.rcsb.org/structure/6CCF)**.

Reported redocking results:

- 200 redocking runs were performed.
- 26 of 200 sampled poses had receptor-frame RMSD below 2 Å.
- After ranking poses by Rosetta interface score, all 20 poses in the top 20 had RMSD below 2 Å.
- The best reported pose had RMSD = 0.079 Å.

These are **redocking pose-recovery results for the reference ligand**. They assess the pose-generation/ranking workflow under the stated protocol; they do not establish the binding affinity, inhibition, selectivity, or biological activity of the 17 screened candidates.

For reproducibility, the repository should document the ligand atom-mapping procedure, RMSD calculation, receptor preparation, docking box, Rosetta protocol and score term, run settings/seeds, and the reference pose used for comparison.

## How it works

```text
Public CAMKK1 bioactivity data
(ChEMBL / BindingDB)
          |
          v
Data curation and endpoint processing
          |
          v
Molecular representation and feature preparation
          |
          v
Target-specific machine-learning baseline
(Random Forest / scikit-learn)
          |
          v
Activity estimate + uncertainty / applicability assessment
          |
          v
Large-scale ZINC20 screening
(10,071,919 molecules)
          |
          v
Chemical-quality filtering and diversity selection
          |
          v
Focused shortlist
(17 retained candidates in the reported run)
          |
          v
Optional structure-based assessment
(RosettaLigand / RosettaScripts; reference redocking on PDB 6CCF)
```

### Candidate-prioritization concepts

- **Activity estimate:** the model's estimated potential activity against CAMKK1, based on its training data and endpoint definition.
- **Uncertainty:** an indication of how uncertain the model's estimate is. The exact uncertainty method should be specified in the implementation and methods.
- **Applicability domain:** an indication of whether a candidate is chemically similar to the compounds represented in the model's training data. The exact similarity metric and threshold should be documented.
- **Diversity:** selection intended to reduce near-duplicate compounds and retain a chemically varied shortlist. The fingerprint, similarity measure, and selection threshold should be documented.

## Value proposition and intended impact

SmartHer AI is designed to help drug-discovery researchers decide which compounds to investigate first when a chemical library is much larger than available experimental capacity. By combining activity estimates with uncertainty/applicability considerations and chemical diversity, the workflow aims to produce a smaller, more interpretable set for downstream computational and experimental assessment.

## Technology and resources

**Technology mentioned in the current proof of concept**

- Python
- scikit-learn (Random Forest)
- RDKit
- RosettaLigand / RosettaScripts
- Streamlit

**Data and structural resources**

- [ChEMBL](https://www.ebi.ac.uk/chembl/)
- [BindingDB](https://www.bindingdb.org/)
- [ZINC20](https://zinc20.docking.org/)
- [RCSB Protein Data Bank: 6CCF](https://www.rcsb.org/structure/6CCF)

Please consult the relevant source terms and cite the original databases/publications when reusing data. This repository should include data provenance, release/version or access date, filtering rules, and literature references for the measurements used.

## Current limitations

- This is a computational proof of concept, not a clinically validated drug-discovery platform.
- The external CAMKK1 evaluation currently described here contains only four literature compounds; the resulting MAE is preliminary and highly sensitive to the small sample size.
- Broad out-of-distribution retrieval remains a limitation.
- Predicted activity and docking scores are computational evidence, not experimental confirmation.
- The current description does not establish experimental inhibition, selectivity, ADMET, blood–brain barrier penetration, safety, or therapeutic efficacy for the shortlisted molecules.
- Further evaluation should include stronger external datasets, transparent split design, applicability-domain analysis, selectivity assessment, ADMET profiling, and ultimately experimental testing.

## Development and next steps

The initial project sprint ran from **2 September to 3 October 2026**, following a data → AI → screening → validation → MVP workflow.

Potential next steps include:

1. Improve external validation using a larger, carefully curated CAMKK1 dataset.
2. Document and test the uncertainty and applicability-domain methods.
3. Assess kinase selectivity and relevant off-target activity.
4. Add ADMET and other developability filters.
5. Strengthen reproducibility and prepare for collaboration-based in-vitro validation.
6. Continue developing the Streamlit interface and the underlying computational workflow.

Prize funding, if obtained, would support HPC/cloud resources for larger screens, ADMET and selectivity profiling, experimental collaborations for in-vitro validation, and further model/platform development.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── notebooks/       # Exploratory analysis and documented experiments
├── src/             # Reusable Python source code
├── data/            # Dataset documentation; do not commit restricted/raw datasets
├── results/         # Approved summary tables and figures
└── docs/            # Methods, workflow diagrams, and supplementary documentation
```

## Reproducibility

This README describes the current project summary. A reproducible release should additionally provide, where sharing is permitted:

- exact data sources, versions/access dates, inclusion/exclusion criteria, and endpoint transformations;
- train/validation/test split strategy and leakage checks;
- feature-generation settings and model hyperparameters;
- evaluation scripts and the four-compound external-validation table with citations;
- ZINC20 screening filters and ranking procedure;
- docking/redocking configuration, RosettaScripts XML, RMSD script, and run settings;
- software versions and environment specification.

Large datasets, licensed materials, private challenge information, credentials, and sensitive files are intentionally not included in this starter repository.

## Acknowledgements

## Acknowledgements

The author acknowledges the organizers of the IGNIT AI Innovation Challenge for providing the opportunity to develop this project.

This work makes use of publicly available bioactivity and structural resources, including:

- ChEMBL
- BindingDB
- ZINC20
- RCSB Protein Data Bank (PDB)

The author also acknowledges the developers and maintainers of the open-source tools and libraries used in this project, including RDKit, scikit-learn, Python, and Rosetta.

## Contact

## Contact

**Amal OUARZAZI**  
PhD Student in Molecular Modeling and Artificial Intelligence  
Faculté de Médecine et de Pharmacie de Marrakech  
Université Cadi Ayyad, Morocco

- LinkedIn: [Amal Ouarzazi](https://www.linkedin.com/in/amal-ouarzazi-1173b823a/)
- GitHub: [Amal0480]((https://github.com/Amal0480))

For questions, suggestions, or potential collaborations, feel free to contact me through LinkedIn or GitHub.
