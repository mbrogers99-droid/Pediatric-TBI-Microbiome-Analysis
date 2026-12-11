# Perioperative skin microbiome analysis

Analysis source contributed by Matthew Rogers for [Comparative genomics of the skin microbiome and associated isolates of patients undergoing mastectomy with immediate breast reconstruction](https://doi.org/10.1128/msphere.00531-26), mSphere (2026).

## Scope

- Skin, wound and other sampled body-site taxonomic profiles.
- Alpha diversity, weighted UniFrac, PCoA, PERMANOVA and dispersion tests.
- Within- and between-subject community distances and postoperative trajectories.
- ANCOM and LEfSe differential abundance workflows, and qPCR integration.
- Associations with surgical complications.

## Privacy and execution

This is a separate source-only study archive, not part of the ADAPT pediatric TBI cohort. No original clinical metadata, counts, sequences, case identifier lists or rendered patient-level outputs are provided. Analysis chunks are disabled by default; the notebook can be read as source. The original clinical selection lists and patient-specific manual edits were removed from the public copy. Reproduction requires authorized inputs, approved metadata corrections, compatible R packages and the two historical helper scripts in scripts/. The code has not been validated end-to-end with the protected data.

Local configuration under data/private/: case_ids.rds (named list with case_a, case_b, case_c), exclusions.rds (list with abdomen_subjects, chest_subjects, case_samples), complication_subjects.txt (one authorized ID per line). All other required inputs are referenced in the notebook. Run from this study directory in an authorized environment only. Keep results/private/ and all clinical inputs out of version control. No additional license is asserted.
