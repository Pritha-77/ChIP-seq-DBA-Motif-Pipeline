# ChIP-seq-DBA-Motif-Pipeline

This repository contains a comprehensive R script designed for the end-to-end analysis of ChIP-seq data, specifically focusing on differential binding analysis (DBA) and downstream motif enrichment.

The pipeline combines best practices from the **limma-voom** (via `edgeR`) and **DESeq2** methodologies for comparing peak occupancy between two biological conditions (e.g., Day0 vs Day2).

---

## 🔑 Key Features

* **Consensus Peak Calling:** Merges peaks from multiple replicates/conditions into a unified set using `GenomicRanges`.
* **Differential Binding Analysis (DBA):** Implements DBA using both the **limma-voom** method and the **DESeq2** Negative Binomial model for robust comparison of conditions.
* **Visualization:** Generates **PCA plots** for quality control and **Volcano plots** to summarize differential peak calls.
* **Peak Annotation:** Annotates consensus peaks and differentially bound regions to the nearest genes using `ChIPseeker` (Mouse: *M. musculus* mm10).
* **Motif Discovery:** Prepares and exports significant peak regions to **BED format**, providing ready-to-run commands for external motif tools like **HOMER**.
* **Functional Enrichment:** Performs **GO** and **Hallmark** gene set enrichment analysis on genes associated with differentially bound peaks using `clusterProfiler`.

---

## ⚙️ Prerequisites

This script requires several R packages, primarily from **Bioconductor**.

### R/Bioconductor Packages

You can install the necessary Bioconductor packages using `BiocManager::install()`.

```R
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c(
  "GenomicRanges", "rtracklayer", "Rsamtools", "GenomicAlignments",
  "edgeR", "limma", "DESeq2", "ChIPseeker", "TxDb.Mmusculus.UCSC.mm10.knownGene",
  "org.Mm.eg.db", "BSgenome.Mmusculus.UCSC.mm10",
  "clusterProfiler", "msigdbr", "TFBSTools", "JASPAR2020", "motifmatchr"
))

install.packages(c("data.table", "ggplot2", "ggrepel", "ggfortify"))
