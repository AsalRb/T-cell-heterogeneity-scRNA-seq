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

## Selected Visualizations

### T-cell Marker Expression

<img width="4500" height="1800" alt="Tcell_specialized_markers" src="https://github.com/user-attachments/assets/9d0e4253-c93b-4d4c-bcaa-83dc453bcdae" />

### Differential Gene Expression

<img width="3000" height="2100" alt="DE_VolcanoPlot" src="https://github.com/user-attachments/assets/1436ac72-4b2d-4672-aa6a-c95c710b49b3" />

### Cross-dataset Consistency

<img width="3000" height="1800" alt="Cross_dataset_marker_comparison" src="https://github.com/user-attachments/assets/28231ba7-6fab-4edc-a43f-87ed0921e7bd" />


---

## Tools & Dependencies

- **R (4.5.3)**
- **Seurat**: Single-cell RNA-seq analysis
- **dplyr & tidyr**: Data manipulation
- **ggplot2 & ggrepel**: Data visualization
- **SingleCellExperiment & SummarizedExperiment**: Data handling
- **DuoClustering2018**: External dataset retrieval

---

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/AsalRb/T-cell-heterogeneity-scRNA-seq.git
```

2. Install the required R packages listed above.
3. Download the [PBMC3K dataset](https://cf.10xgenomics.com/samples/cell/pbmc3k/pbmc3k_filtered_gene_bc_matrices.tar.gz) and extract it into the project root directory.
4. Set the working directory to the project root and run the scripts in order:

```r
source("scripts/01_PBMC3K_Preprocessing_and_Annotation.R")
source("scripts/02_PBMC3K_Tcell_Heterogeneity.R")
```

The external validation dataset (Zhengmix8eq) is retrieved automatically through the **DuoClustering2018** package.

---

## References

- [Seurat – PBMC3K Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html)
- [DuoClustering2018 – Bioconductor](https://bioconductor.org/packages/DuoClustering2018/)
