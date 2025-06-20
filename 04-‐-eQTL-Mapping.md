FastGxC estimates genetic effects on both the context-shared and context-specific components using simple linear models. This step is crucial for identifying cis-eQTLs that regulate gene expression across or within specific biological contexts. 

### **eQTL Mapping with MatrixEQTL**
By default, FastGxC uses the MatrixEQTL R package to perform cis-eQTL mapping. However, other linear regression tools like FastQTL or TensorQTL are also compatible. The core function used in this step is:
```
eQTL_mapping_step()
```
This function takes as input genotype, expression, and location files, and produces summary statistics in MatrixEQTL-compatible format.

```         
out_dir = "~/example_output_single_context_het/"
input_dir = "~/simulations/"
context_names = paste0("context", seq(1,10))

SNP_file_name = paste0(input_dir, "single_context_het_SNPs.txt")
snps_location_file_name = paste0(input_dir, "single_context_het_snpsloc.txt")
gene_location_file_name = paste0(input_dir, "single_context_het_geneloc.txt")
## map context specific eQTLs:
for(context in context_names){
    expression_file_name = paste0(out_dir, context, "_specific_expression.txt")
    context = context
    shared_specific = "specific"
    out_dir = out_dir

    eQTL_mapping_step(SNP_file_name = SNP_file_name,
                      snps_location_file_name = snps_location_file_name,
                      expression_file_name = expression_file_name,
                      gene_location_file_name = gene_location_file_name,
                      context = context,
                      shared_specific = shared_specific,
                      out_dir = out_dir) 
}

## map shared eQTLs:
  expression_file_name = paste0(input_dir, "context_shared_expression.txt")
  shared_specific = "shared"

  eQTL_mapping_step(SNP_file_name = SNP_file_name,
                    snps_location_file_name = snps_location_file_name,
                    expression_file_name = expression_file_name,
                    gene_location_file_name = gene_location_file_name,
                    context = "shared",
                    shared_specific = shared_specific,
                    out_dir = out_dir) 
```
### **Accelerated eQTL Mapping with TensorQTL (Optional)**
FastGxC also supports GPU-accelerated cis-eQTL mapping using TensorQTL, integrated via the reticulate R package. 
To enable this, simply pass method = "tensor" to the eQTL_mapping_step() function. The inputs remain unchanged. This method is particularly useful for large datasets and provides substantial speedups. 
**Note:** TensorQTL requires Python 3.7+ and appropriate libraries (tensorqtl, numpy, pandas, pyarrow, torch). Ensure your environment is properly configured.

Example: TensorQTL for Context-Specific and Shared eQTLs
```         
out_dir = "~/example_output_single_context_het/"
input_dir = "~/simulations/"
context_names = paste0("context", seq(1, 10))

SNP_file_name = paste0(input_dir, "single_context_het_SNPs.txt")
snps_location_file_name = paste0(input_dir, "single_context_het_snpsloc.txt")
gene_location_file_name = paste0(input_dir, "single_context_het_geneloc.txt")
## map context specific eQTLs:
for (context in context_names) {
    expression_file_name = paste0(out_dir, context, "_specific_expression.txt")
    context = context
    shared_specific = "specific"
    out_dir = out_dir

    eQTL_mapping_step(SNP_file_name = SNP_file_name,
                      snps_location_file_name = snps_location_file_name,
                      expression_file_name = expression_file_name,
                      gene_location_file_name = gene_location_file_name,
                      context = context,
                      shared_specific = shared_specific,
                      out_dir = out_dir,
                      method = "tensor")
}

## map shared eQTLs:
  expression_file_name = paste0(out_dir, "context_shared_expression.txt")
  shared_specific = "shared"

  eQTL_mapping_step(SNP_file_name = SNP_file_name,
                    snps_location_file_name = snps_location_file_name,
                    expression_file_name = expression_file_name,
                    gene_location_file_name = gene_location_file_name,
                    context = "shared",
                    shared_specific = shared_specific,
                    out_dir = out_dir,
                    method = "tensor")
```
Output: Regardless of the method used, the final summary statistics are saved in .txt format for compatibility with downstream FastGxC steps (multiple testing adjustment).