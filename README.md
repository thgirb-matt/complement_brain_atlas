# complement_brain_atlas
This repo contains example code based on the code written to complete snRNA-seq and proteomic data analysis for my PhD. In some places, code will be generalised in some places so file paths etc. are not explicitly stated, and code for each GSE dataset has been generalised. Where GSE_code is seen would be a dataset like GSE202220. 

The work completed involved the analysis of snRNA-seq data of non-demented control and Alzheimer's disease patients, and analysis of proteomic data from total brain homogenate (TBH) and synaptoneurosome (SNZ) enriched protein fractions from the frontal cortex (FC) and hippocampus (HC) of 36 donors spanning Braak stages 1-6. 

Bash command line scripts include:
basic_download_script,
basic_fastqc_script,
basic_trimming_script,
basic_alignment_script,

R scripts for snRNA-seq analysis include:
sample_preprocessing,
sample_integration_annotation,
NDC_data_analysis,
basic_DEA_visuals,
AD_data_analysis,

Scripts for RNAscope analysis include:
image_analysis_script (QuPath script),
image_data_merging (R script),
image_data_analysis (R script),

R script for proteomics analysis include:
proteomics_analysis
