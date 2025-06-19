# Installation and Dependencies
This page outlines how to install the FastGxC package and its required dependencies.

FastGxC is implemented in R and supports optional integration with Python (for TensorQTL). Make sure all required libraries are installed before using any FastGxC functionality.

### R Package Installation
FastGxC can be installed directly from GitHub using the devtools package.

```
# Install devtools if not already installed
install.packages("devtools")

# Install FastGxC
devtools::install_github("BalliuLab/FastGxC")

# Load the package
library(FastGxC)
```

### Required R Packages
Before running FastGxC functions, make sure the following R packages are installed:

```
library(devtools)
library(dplyr)
library(data.table)
library(MatrixEQTL)
library(mvtnorm)
library(reshape2)
library(magrittr)
library(TreeQTL) 
```
**Note:** To install TreeQTL, qvalue must be installed first.

### Python Integration (TensorQTL)
FastGxC optionally supports TensorQTL for faster eQTL mapping. To enable this functionality, ensure Python and the required packages are installed.

**Requirements:**
Python version 3.7 or higher

Python packages: 
- tensorqtl 
- pandas 
- numpy 
- pyarrow 
- torch

```
library(reticulate)
       
reticulate::py_install(c(
  "tensorqtl",
  "pandas",
  "numpy",
  "pyarrow",
  "torch"
))
```
To check your Python setup, run: 
```
py_config()
```
