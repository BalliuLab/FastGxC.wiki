# Welcome to the FastGxC Wiki!

**FastGxC** is a computationally efficient R package for mapping **context-specific eQTLs** from repeated expression measurements across multiple contexts (e.g., tissues or cell types). It was originally developed for single-cell RNA-seq data but can also be applied to bulk RNA-seq when individuals are profiled across multiple tissues or conditions.

FastGxC consists of five main steps:

---

## [1. Installation & Dependencies](01%20-%20Installation%20and%20Dependencies)

Install the FastGxC R package using `devtools::install_github("BalliuLab/FastGxC")`.  
This page lists all required R packages, such as `MatrixEQTL`, `data.table`, `TreeQTL`, and more. Make sure everything is installed and loaded before running any FastGxC functions.

---

## [2. Simulate Data]((02%20-%20Simulate%20Data))

Use `simulate_data()` to generate synthetic data for testing the pipeline.  
The function outputs SNPs, gene locations, expression data across multiple contexts, and everything needed for decomposition and eQTL mapping. Great for testing or demos.

---

## [3. Decomposition Step](03%20-%20Decomposition%20Step)

Decompose gene expression into a **context-shared** component and **context-specific** components using `decomposition_step()`.  
This step prepares the data for eQTL mapping by separating global from tissue/cell-type-specific expression variation.

---

## [4. eQTL Mapping](04%20-%20eQTL%20Mapping)

Use `eQTL_mapping_step()` to identify SNP–gene associations.  
FastGxC supports both **MatrixEQTL** and **TensorQTL** for mapping on either the shared or specific expression components. Run once for shared and loop over contexts for specific mappings.

---

## [5. Multiple Testing Correction](05%20-%20Multiple%20Testing%20Correction)

Use `treeQTL_step()` to adjust for multiple testing across all contexts, genes, and SNPs.  
FastGxC supports both 3-level and 4-level FDR correction using the **TreeQTL** package. You can also use other post-processing tools like `mashR`.

---

If you still have questions, check the individual step pages above or the [README](https://github.com/BalliuLab/FastGxC/blob/main/README.md) for more detail.