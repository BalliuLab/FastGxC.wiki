FastGxC accounts for the challenge of multiple hypothesis testing across genes, SNPs, and biological contexts using a hierarchical false discovery rate (FDR) control procedure. This step ensures that downstream discoveries (e.g., eGenes) are statistically robust and not inflated by the multiple testing burden. 

### **FDR Correction with TreeQTL** 
By default, FastGxC leverages the TreeQTL R package to perform hierarchical multiple testing correction. The treeQTL_step() function identifies both context-specific and shared eGenes and eAssociations by controlling FDR across a structured hypothesis space. 

**Note:** TreeQTL requires input files formatted according to MatrixEQTL output conventions. If you used alternative software like TensorQTL or FastQTL, ensure the outputs are formatted correctly. 

You can optionally use other multiple testing frameworks, such as mashR, which may yield higher power under some assumptions. 

Inputs 
- MatrixEQTL output files for all contexts 
- SNP and gene location files 
- List of context names 
- FDR threshold (default is 0.05)
### **Running TreeQTL**
```
## directory with all matrixeQTL files for all contexts 
## (note that this function expects files to be named in the same was as the 
output files from FastGxC's eQTL mapping function)
data_dir = "~/example_output_single_context_het/" 
snps_location_file_name = "~/simulations/single_context_het_snpsloc.txt"
gene_location_file_name = "~/simulations/single_context_het_geneloc.txt"
out_dir = "~/example_output_single_context_het/"
fdr_thresh = 0.05
```
Option 1: Run Without Four-Level Hierarchy
This will return specific eGenes and eAssociations only.
```
treeQTL_step(
       data_dir,
       snps_location_file_name,
       gene_location_file_name,
       context_names,
       out_dir,
       fdr_thresh = fdr_thresh
     )
```
Option 2: Run With Four-Level Hierarchy 
This enables full hierarchical correction and returns: 
- Shared eGenes 
- Specific eGenes 
- Global eGenes 
- eAssociation statistics for all contexts
```
treeQTL_step(
       data_dir,
       snps_location_file_name,
       gene_location_file_name,
       context_names,
       out_dir,
       fdr_thresh = fdr_thresh,
       four_level = T
     )
```
### **Outputs** 
*_specific_eGenes.txt: List of context-specific genes with significant eQTLs      
*_shared_eGenes.txt: List of genes with shared eQTLs (if four_level = TRUE)      
*_eAssociations_contextX.txt: Context-specific SNP-gene associations      
*_global_eGenes.txt: Globally significant eGenes (optional, if four_level = TRUE)     