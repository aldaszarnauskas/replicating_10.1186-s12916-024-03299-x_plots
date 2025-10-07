# Replication of Kefir Gut Microbiome Study Plots

### Author
**Aldas Zarnauskas**

---

## Table of contents
* [Overview](#Project Overview)
* [Background](#Background)
* [Data](#data-source)
* [Preprocessing](#preprocessing)
* [Analysis-and-Figures](#analyses-and-figures)
* [Dependencies](#Dependencies)
* [License](#License)
* [Reference](#Reference)

---

## Project Overview

This repository contains an R Markdown workflow [phylogenetic_analysis.Rmd](phylogenetic_analysis.Rmd) and [PDF-version](phylogenetic_analysis.pdf) that reproduces the main figures and analyses from the study:

> **"Safety, feasibility, and impact on the gut microbiome of kefir administration in critically ill adults[^1]"**  

### Background

Dysbiosis of the gut microbiome is a common phenomenon in critically ill patients admitted to the ICU and may increase susceptibility to nosocomial infections. Strategies to restore microbial balance have included probiotic supplementation, though results have been inconsistent. Fermented foods such as kefir may offer a promising alternative due to their complex microbial composition and potential to enhance gut microbial diversity.

The goal of this project was to **learn and practice bioinformatics techniques** by **replicating the plots and analyses** from this study using publicly available metagenomic data.

---

## Data Source

Metagenomic sequencing data for **42 patient samples** were obtained from a **publicly available database** (BioProject number PRJNA1016439). The sequences include .fastq files for 42 stool metagenomes collected from 29 critically ill patients admitted to the ICU.

---

## Preprocessing

The preprocessing of the 42 stool metagenomes include:  
1. Quality control with FASTQC and MULTIQC.  
2. Trimming sequences with TRIMMOMATIC.  
3. Taxonomic classification with Kraken2 and generating a [count-table](combined_mpa.report) for advanced analysis. In contrast, the authors used MetaPhlAn3 v3.0.13 for taxonomic profiling. However, due to limited resources, I used Kraken2 with a 8 gb database for a taxonomic profiling.   

---

## Analyses and Figures

The R Markdown file performs:  
- Data import and preprocessing  
- Alpha and beta diversity analyses  
- Taxonomic composition visualization  
- Differential abundance and clustering  
- Reproduction of key figures from the kefir study  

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

---

## License  
No license

---

## Reference 
[^1]: Gupta, V.K., Rajendraprasad, S., Ozkan, M. et al. Safety, feasibility, and impact on the gut microbiome of kefir administration in critically ill adults. BMC Med 22, 80 (2024). https://doi.org/10.1186/s12916-024-03299-x