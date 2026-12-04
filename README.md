# DataTidyACSClinical

R package providing tidy Adolescent Cohort Study (ACS) clinical metadata

`DataTidyACSClinical` packages the tidy, de-identified clinical metadata from the Adolescent Cohort Study (ACS) extracted from the private [`FredHutch/TuberculomicsCompendium`](https://github.com/FredHutch/TuberculomicsCompendium) repository (`_data_raw/data_tidy_clinical.rda`) into an installable R data package (`data_tidy_clinical`) and derives a summary table of progressors and matched controls (`data_tidy_acs_participants`).

This repository is part of the [`CompACSCyTOFTCells`](https://github.com/SATVILab/CompACSCyTOFTCells) research compendium, though it can be installed and used standalone.

## Contents

- [Installation & usage](#installation--usage)
- [Available datasets](#available-datasets)
- [Reproducing / rebuilding](#reproducing--rebuilding)
- [Data origin & citation](#data-origin--citation)
- [License](#license)

---

## Installation & usage

Install directly from GitHub:

```r
# install.packages("remotes")
remotes::install_github("SATVILab/DataTidyACSClinical")
```

Load the packaged datasets:

```r
library(DataTidyACSClinical)

data("data_tidy_clinical")
data("data_tidy_acs_participants")

head(data_tidy_clinical)
head(data_tidy_acs_participants)
```

---

## Available datasets

| Dataset | Dimensions | Description |
|---|---:|---|
| `data_tidy_clinical` | 35,508 × 125 | Full longitudinal ACS clinical metadata (fixed and visit-level variables). See `?data_tidy_clinical` for field definitions and missing-value codes (`999` = structurally missing, `998` = accidentally missing). |
| `data_tidy_acs_participants` | 150 × 2 | Unique progressors and matched controls (`ProgressorOrControl == "yes"`), with columns `SubjectID` and `Progressor`. |

---

## Reproducing / rebuilding

The upstream cleaning from the original clinical database exports was performed in [`FredHutch/TuberculomicsCompendium`](https://github.com/FredHutch/TuberculomicsCompendium); this repository starts from the resulting `_data_raw/data_tidy_clinical.rda` snapshot.

To rebuild the packaged `.rda` files and CSV exports from `_data_raw/data_tidy_clinical.rda`:

```bash
git clone https://github.com/SATVILab/DataTidyACSClinical.git
cd DataTidyACSClinical
```

In R (with working directory `DataTidyACSClinical/`):

```r
renv::restore(prompt = FALSE)
projr::projr_build_dev()
```

This renders `data_tidy_clinical.Rmd`, regenerates `data/data_tidy_clinical.rda` and `data/data_tidy_acs_participants.rda`, and writes `.rda` and `.csv` copies to `_output/`.

*(Container option: you can also run this inside the shared compendium container — `ghcr.io/satvilab/compacscytoftcells:latest`, or `compacscytoftcells.sif` archived on Zenodo [`10.5281/zenodo.18402521`](https://doi.org/10.5281/zenodo.18402521); see [`CompACSCyTOFTCells`](https://github.com/SATVILab/CompACSCyTOFTCells).)*

---

## Data origin & citation

The clinical data originates from the Adolescent Cohort Study (ACS) conducted in Worcester, South Africa, investigating TB incidence and risk factors in adolescents.

### 1. Original Cohort Study (Data Source)

> Mahomed H, Ehrlich R, Hawkridge T, Hatherill M, et al. "TB Incidence in an Adolescent Cohort in South Africa."
> *PLoS ONE* 8(3): e59652 (2013).
> DOI: 10.1371/journal.pone.0059652

```bibtex
@article{mahomed_etal13,
  title = {TB Incidence in an Adolescent Cohort in South Africa},
  author = {Mahomed, Hassan and Ehrlich, Rodney and Hawkridge, Tony and Hatherill, Mark and others},
  journal = {PLoS ONE},
  volume = {8},
  number = {3},
  pages = {e59652},
  year = {2013},
  doi = {10.1371/journal.pone.0059652}
}
```

### 2. This Software (R Package)

> Rodo MJ, Finak G, Van P, Rozot V, Kimbung S, Gottardo R, Hanekom WA, Bilek N, Fisher M, Little F, Hatherill M & Scriba TJ.
> (2026).
> *DataTidyACSClinical* [Computer software].
> Version 1.1.0.
> South African Tuberculosis Vaccine Initiative (SATVI), University of Cape Town.

```bibtex
@software{rodo_etal_clinical_2026,
  author = {Rodo, Miguel J and Finak, Greg and Van, Phu and Rozot, Virginie and Kimbung, Stanley and Gottardo, Raphael and Hanekom, Willem A and Bilek, Nicole and Fisher, Michelle and Little, Francesca and Hatherill, Mark and Scriba, Thomas J},
  title = {DataTidyACSClinical},
  year = {2026},
  publisher = {South African Tuberculosis Vaccine Initiative (SATVI), University of Cape Town},
  version = {1.1.0},
  url = {https://github.com/SATVILab/DataTidyACSClinical}
}
```

---

## License

This repository is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.
See [LICENSE.md](LICENSE.md) for details.
