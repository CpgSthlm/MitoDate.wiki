# MitoDate

<img src="images/logo.png" alt="logo" width="25%"/>


MitoDate is a Nextflow pipeline for molecular clock dating of ancient mitochondrial genomes with BEAST, following the methodology published in Chacón-Duque et al., MBE (2025).
It can be used in three modes. `tip_dating` runs the main workflow from aligned FASTA, metadata, and priors. `rerun_samples` reruns selected samples from an earlier `tip_dating` run without starting over. `joint_tree` builds the final dated tree after you have reviewed the tip-dating results.

<img src="images/mitodate.png"/>

## Quick Navigation

1. [Pipeline Requirements and Configuration](1-Requirements-and-Configuration)
2. [Pipeline Steps](2-Pipeline-Steps)
3. [How to Run MitoDate](3-How-to-Run-MitoDate)
4. [Data Cleanup](4-Data-Cleanup)
5. [Changelogs](5-Changelogs)

## Test Data

### Test dataset 1

Example input files for 10 representative samples from Chacón-Duque et al., MBE (2025) are in [`assets/test_data/Chacon-Duque-2025`](https://github.com/CpgSthlm/MitoDate/tree/main/assets/test_data/Chacon-Duque-2025).

A tutorial for running this dataset is in [How to Run MitoDate](3-How-to-Run-MitoDate).

### Test dataset 2

Example input files from Lei et al. (2026; [doi:10.1126/science.aed0430](https://doi.org/10.1126/science.aed0430)) are in [`assets/test_data/Lei-2026`](https://github.com/CpgSthlm/MitoDate/tree/main/assets/test_data/Lei-2026).

## Support

Wenxi Li (wenxi.li@sund.ku.dk)
Bilal Sharif (bilal.bioinfo@gmail.com)

## Citation

If you use MitoDate in your research, please cite:

Li, W., Sharif, B., Heintzman, P. D., Dalén, L. and Chacón-Duque, J. C. 2026. MitoDate: a Nextflow pipeline for molecular clock dating and phylogenetic inference using ancient mitogenomes. – bioRxiv. : 2026.07.28.741234.
