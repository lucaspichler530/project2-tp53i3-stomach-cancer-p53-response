# project2-tp53i3-stomach-cancer-p53-response
Does TP53I3 expression respond to loss of p53 in stomach adenocarcinoma?  
A python project using public TCGA and GTEx data.

**Research question**

Does the expression of TP53I3 change when p53 function is lost in human tumours, and if so, in which direction?

**Gene and Cancer type**

**Gene:** _TP53I3_  
**Cancer type:** _stomach adenocarcinoma_

**One-sentence answer**

TP53I3 expression showed no significant difference between TP53-mutant and TP53-wild-type stomach adenocarcinoma (median diff of mutant - wild-type = -0.01 on log2 scale, p = 0.95, n = 200 vs 210); Therefore I found no evidence that loss of the p53 function changes its expression here.

**Extension**

The extension tested whether TP53-wild-type tumours that have deleted TP53 had a hidden effect. The tumours were classified as 'normal' or 'deleted' copy number using three thresholds (-0.2, -0.3 and -0.5). However, no threshold showed a significant difference in TP53I3 expression.

**How to run the program**

- To run this program, use the Jupyper notebook using Google Colab, which grants you access to an interactive python environment, including independent coding cells and a python variable inspector.
- Run all the setup cells in order prior to the start of coding, so that all the correct libraries and data are imported, ensuring you input your Sussex username in order to print your unique gene and cancer type.
- Finally, execute and produce the function definition and coding, testing, write up and final analysis cells in order.

**Coding design**

Each step of the analysis is split into 3 separate notebooks, each with separate functions contributing to the final results and write up.

**Notebook 01:**  
`load_and_clean()` reads the raw phenotype CSV and returns a clean patient DataFrame. `describe_cohort()` summarises a clean cohort DataFrame as the six numbers from **Table 1.**, and returns a dictionary with keys and their appropriate values.

**Notebook 02:**  
`expression_landscape()` summarises a gene's expression across cancer types, and returns a DataFrame with one row per cancer type, all sorted by highest to lowest median. `compare_groups()` compares the log2 expression across two groups with a Mann-Whitney U test, and returns a dictionary with keys and their appropriate values. `plot_comparison()` plots a graph using the log2 expression for 'normal', 'TP53-wild-type' and 'TP53-mutant' tumour samples, with every sample overlaid over their group. `run_analysis()` runs the whole p53 analysis for one gene in one cancer type, and returns a dictionary with keys and their appropriate values.

**Notebook 03:**  
`compare_tp53_deletion()` compares only the mutation-free tumours between TP53-deleted and TP53-intact tumours, and returns a 'compare_groups'-style dictionary with a threshold which determines its labels.

**Data and credits**

Open-access data was used from the Cancer Genome Atlas (TCGA) and the Genotype-Tissue Expression (GTEx) Project.

Expression: Vivian _et al_. (2017)  
Access: Goldman MJ _et al_. (2020)  
TP53 mutation calls: Ellrott _et al_. (2018)  
Copy number: Hoadley KA _et al_. (2018)  
Clinical follow-up: Liu J _et al_. (2018)
