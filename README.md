# DataTidyACSClinical

**R package providing standardized ACS clinical metadata**

The goal of `DataTidyACSClinical` is to clean, standardize, and package the clinical metadata from the Adolescent Cohort Study (ACS) for use in R.

This repository takes the original clinical database exports and processes them into a tidy, de-identified dataset (`data_tidy_clinical`) that can be easily loaded into analysis workflows.

> **Note:** This repository provides the *clinical data only*. The scripts that generate the final, integrated dataset (linking this clinical data with assay data) are located in the [FredHutch/TuberculomicsCompendium](https://github.com/FredHutch/TuberculomicsCompendium) repository.

## 📦 Usage

This repository is structured as an R package. You can install it and load the cleaned dataset directly.

### 1. Installation

```r
# Install directly from GitHub
remotes::install_github("SATVILab/DataTidyACSClinical")
```

### 2. Loading the Data

Once installed, the processed clinical data is available via the standard `data()` command:

```r
library(DataTidyACSClinical)

# Load the tidy clinical dataset
data("data_tidy_clinical")

# Inspect the data
head(data_tidy_clinical)
```

## 📄 Data Origin & Context

The clinical data processed by this repository originates from the **Adolescent Cohort Study** conducted in Worcester, South Africa. This longitudinal study investigated TB incidence and risk factors in adolescents.

**This repository does not generate the data; it provides the code to clean and format the dataset for public use.**

## 📄 Citation

Please cite the **Original Cohort Study** if you use this dataset in your research. If you use this R package to access the cleaned data, please also cite the **Software**.

### 1. Cite the Original Cohort Study (Data Source)

**Crucial:** This paper describes the study design, recruitment, and original data collection.

> **Mahomed H, Ehrlich R, Hawkridge T, Hatherill M, et al.** "TB Incidence in an Adolescent Cohort in South Africa." *PLoS ONE* 8(3): e59652 (2013). DOI: 10.1371/journal.pone.0059652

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

### 2. Cite this Software (R Package)
Citing this package acknowledges the work involved in cleaning, standardizing, and publishing the data.

> **Rodo MJ & Scriba TJ.** (2026). *DataTidyACSClinical* [Computer software]. Version 1.0.0. SATVI, University of Cape Town.

```bibtex
@software{rodo_scriba_clinical_2026,
  author = {Rodo, Miguel J and Scriba, Thomas J},
  title = {DataTidyACSClinical},
  year = {2026},
  publisher = {SATVI, University of Cape Town},
  version = {1.0.0},
  url = {https://github.com/SATVILab/DataTidyACSClinical}
}
```

## License

This code is licensed under the Apache version 2.0 license to the University of Cape Town. See the [LICENSE](LICENSE) file for details.