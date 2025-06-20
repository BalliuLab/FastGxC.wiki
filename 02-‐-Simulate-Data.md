This step generates synthetic data to test the FastGxC package before applying it to real datasets. It’s useful for understanding expected file formats and verifying that the package works correctly.

### **Run Simulation**
To simulate data using the default parameters, run the following code in R:
```
data_dir_sim = "~/simulations/"
sim_scenario = "single_context_het"
simulate_data(data_dir = data_dir_sim, sim_scenario = sim_scenario)
```
**Note:** The default simulation includes:
- 300 individuals
- 1,000 SNPs
- 100 genes
- 10 contexts

You can customize these values by adjusting the function arguments. Run ?simulate_data in R for the full list of options.

### **Output Files**
The simulation will generate the following files in data_dir:

- {sim_scenario}_SNPs.txt
SNP genotype data (1,000 SNPs × 300 individuals).
Rows = SNPs, Columns = Individuals.

- {sim_scenario}_snpsloc.txt
SNP location metadata.
(Formatted for MatrixEQTL input.)

- {sim_scenario}_geneloc.txt
Gene location metadata.
(Formatted for MatrixEQTL input.)

- {sim_scenario}_simulated_expression.txt
Gene expression matrix (300 individuals × 100 genes × 10 contexts).
Used as input for the decomposition step.