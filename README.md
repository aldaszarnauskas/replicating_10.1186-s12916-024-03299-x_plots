# Kefir Gut Microbiome Study — Metagenomic Analysis Replication

### Author
**Aldas Žarnauskas**

---

## Table of Contents
* [Overview](#overview)
* [Background](#background)
* [Data Source](#data-source)
* [Preprocessing](#preprocessing)
* [Analyses and Figures](#analyses-and-figures)
* [How to Run](#how-to-run)
* [Dependencies](#dependencies)
* [License](#license)
* [References](#references)

---

## Overview

This repository contains an R Markdown workflow ([`phylogenetic_analysis.Rmd`](./phylogenetic_analysis.Rmd) and its [PDF version](./phylogenetic_analysis.pdf)) that reproduces the main figures and analyses from the study:

> **"Safety, feasibility, and impact on the gut microbiome of kefir administration in critically ill adults"**[^1]

---

## Background

Dysbiosis of the gut microbiome is a common phenomenon in critically ill patients admitted to the ICU and may increase susceptibility to nosocomial infections. Strategies to restore microbial balance have included probiotic supplementation, though results have been inconsistent. Fermented foods such as kefir may offer a promising alternative due to their complex microbial composition and potential to enhance gut microbial diversity.

The goal of this project was to **learn and practice bioinformatics techniques** by **replicating the plots and analyses** from this study using publicly available metagenomic data.

---

## Data Source

Metagenomic sequencing data for **42 patient samples** were obtained from a publicly available database (BioProject [PRJNA1016439](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1016439)). The sequences include `.fastq` files for 42 stool metagenomes collected from 29 critically ill patients admitted to the ICU.

---

## Preprocessing

The preprocessing of the 42 stool metagenomes includes:

1. **Quality control** with FASTQC and MULTIQC.
2. **Trimming** sequences with TRIMMOMATIC.
3. **Taxonomic classification** with Kraken2, generating a [count table](./combined_mpa.report) for downstream analysis. The original authors used MetaPhlAn3 v3.0.13 for taxonomic profiling; however, due to limited computational resources, Kraken2 with an 8 GB database was used instead.

---

## Analyses and Figures

The R Markdown file ([`phylogenetic_analysis.Rmd`](./phylogenetic_analysis.Rmd)) performs:

- Data import and preprocessing
- Alpha and beta diversity analyses
- Taxonomic composition visualisation
- Differential abundance and clustering
- Reproduction of key figures from the kefir study

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/aldaszarnauskas/replicating_10.1186-s12916-024-03299-x_plots
.git
   cd replicating_10.1186-s12916-024-03299-x_plots
   ```

2. Install the required R packages (see [Dependencies](#dependencies)).

3. Open `phylogenetic_analysis.Rmd` in RStudio and click **Knit**, or render from the command line:
   ```r
   rmarkdown::render("phylogenetic_analysis.Rmd")
   ```

---

## Dependencies

Make sure you have the following R packages installed:

```r
install.packages(c(
  "tidyverse",
  "phyloseq",
  "vegan",
  "ggplot2",
  "RColorBrewer",
  "gridExtra",
  "cowplot"
))
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## References

[^1]: Gupta, V.K., Rajendraprasad, S., Ozkan, M. et al. Safety, feasibility, and impact on the gut microbiome of kefir administration in critically ill adults. BMC Med 22, 80 (2024). https://doi.org/10.1186/s12916-024-03299-x
