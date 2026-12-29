# Investigating T-cell Differentiation and Transcriptional Heterogeneity in Human PBMCs


## Overview

This project investigates whether transcriptional differences between two T-cell clusters in the **PBMC3K dataset** reflect different differentiation states.

Building on the [**Seurat PBMC3K tutorial**](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html), the analysis explores alternative biological, technical, and computational explanations for their separation.

---

## Objectives

- Assess technical variability and clustering stability.
- Compare differentiation-associated markers and gene signatures.
- Identify differentially expressed genes.
- Evaluate the consistency of findings using **Zhengmix8eq**.

---

## Repository Structure

```text
├── scripts/
│   ├── 01_PBMC3K_Preprocessing_and_Annotation.R
│   └── 02_PBMC3K_Tcell_Heterogeneity.R
├── figures/          # Selected visualizations
├── results/          # Analysis results and summary tables
├── sessionInfo.txt   # R and package versions
└── README.md
```

---

## Workflow

- **Preprocessing & Annotation:** Quality control, normalization, PCA, clustering, UMAP, and marker-based annotation.
- **Phase 1 (Technical Assessment):** Comparison of QC metrics between clusters 0 and 2.
- **Phase 2 (Clustering Robustness):** Evaluation of PC selection and clustering resolution using Jaccard similarity.
- **Phase 3 (Marker Analysis):** Comparison of 22 T-cell-associated markers.
- **Phase 4 (Differential Expression):** Identification of differentially expressed genes using the Wilcoxon rank-sum test.
- **Phase 5 (Gene Signature Analysis):** Evaluation of naive and memory signatures at the single-cell level.
- **Phase 6 (External Validation):** Comparison with reference T-cell populations in Zhengmix8eq.

---

## Key Results

- **2,638 cells** retained after quality control, including 1,160 cells in the target clusters.
- **202 candidate differentially expressed genes** identified between clusters 0 and 2.
- Cluster 0 showed stronger **naive-like** characteristics, while cluster 2 showed stronger **memory-like** characteristics.
- External comparison showed directional agreement for **8/9 markers** in detection percentages and **9/9 markers** in average expression.

The findings support the proposed annotations. However, overlapping gene signatures and sensitivity to clustering parameters limit definitive conclusions about differentiation states.

---

## Tools & Dependencies

- **R (4.5.3)**
- **Seurat**: Single-cell RNA-seq analysis
- **dplyr & tidyr**: Data manipulation
- **ggplot2 & ggrepel**: Data visualization
- **SingleCellExperiment & SummarizedExperiment**: Data handling
- **DuoClustering2018**: External dataset retrieval

---

## References

- [Seurat – PBMC3K Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html)
- [Zheng et al. (2017) – Massively parallel digital transcriptional profiling of single cells](https://doi.org/10.1038/ncomms14049)
- [DuoClustering2018 – Bioconductor](https://bioconductor.org/packages/DuoClustering2018/)
