# college-applicants-model

This repository contains the analysis and paper for my regression study of U.S. college admissions data from the Integrated Postsecondary Education Data System (IPEDS), 2022–2023. The project explores how public-facing institutional characteristics—such as acceptance rate, tuition, financial aid, retention, and test-optional policies—relate to the number of student applications an institution receives.

## Contents

- **Paper:** [`report/collegePaper.pdf`](report/collegePaper.pdf)  
- **Code:** [`code/`](code/) (R scripts for cleaning, modeling, and plotting)  
- **Data:** [`data/`](data/) (subset/processed data; raw IPEDS data not included)  
- **Figures:** [`figures/`](figures/) (diagnostic and results plots)  
- **Results:** [`results/`](results/) (model summary)


## How to reproduce
1. Install R (≥4.3) and packages: `MASS`, `broom`, `ggplot2`, `patchwork`, `car`.
2. Run: `Rscript code/analysis.R`

## Licensing
- Code: MIT (see `LICENSE`)
- Paper and figures in `/report`: CC BY 4.0 (see `report/LICENSE`)

## Citation
See `CITATION.cff`.
