# Pediatric TBI microbiome analysis (ADAPT)

Source-only archival workflow accompanying [Temporal and Spatial Changes in the Microbiome Following Pediatric Severe Traumatic Brain Injury](https://pubmed.ncbi.nlm.nih.gov/35283451/) (Pediatric Critical Care Medicine, 2022; PMID 35283451).

## Analysis

- Oral, skin and rectal/fecal community composition and alpha diversity.
- Rarefaction, Jaccard and weighted UniFrac ordination, and PERMANOVA.
- Sampling intervals, legacy ANCOM differential abundance, microbial dominance and shared taxa across body sites.
- Within-subject community distances, clinical factors and infection/outcome analyses.

## Privacy and use

No participant-level metadata, sequencing reads, abundance tables, original subject lists, sample exclusions or rendered results are included. This source-only archive is intended for code review. All clinical data and selection lists belong in data/private/ and outputs in results/private/.

Open ADAPT_analysis.Rmd on GitHub or render with R Markdown. Analysis chunks are disabled by default. To execute in an authorized research environment, enable evaluation in the setup chunk, supply original compatible scripts/miseqR.R and scripts/ancom_updated_code.r, and provide the private study inputs specified in the notebook.

Private identifier lists (one ID per line): shared_taxa_subjects.txt, longitudinal_subjects.txt, subject_plot_order.txt, excluded_oral_samples.txt, excluded_urine_samples.txt, first_samples.txt. Preserve the original subject order and exclusions when reproducing results. Never distribute these files.

Legacy dependencies include phyloseq, vegan, tidyverse, openxlsx, genefilter, coin, PMA, ade4, ggformula, hues, gridExtra, gplots, RAM, graph4lg, exactRankTests and nlme. See library calls for the full list. Original vegan::adonis and ANCOM calls are retained to avoid unvalidated statistical changes; compatible historical versions or a validated migration are required. No execution or statistical validation with protected data has been performed. Helper scripts and a license are withheld pending redistribution rights review.

## Additional study: perioperative skin microbiome

See [skin-microbiome/](skin-microbiome/) for a separate source-only analysis associated with the 2026 mSphere paper (DOI: 10.1128/msphere.00531-26). It is not part of the ADAPT cohort.
