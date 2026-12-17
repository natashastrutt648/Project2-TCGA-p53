# Project2-TCGA-p53

This project looks at whether TP53 dysfunction is linked to changes in the expression of a selected gene (TP53I3) in human cancer tumours, using The Cancer Genome Atlas (TCGA).

This analysis investigates the relationship between the function of p53 and gene expression, comparing tumour samples with normal tissue and TP53 mutant tumours with TP53 wild type tumours.


# Assigned Research
Gene: TP53I3

Cancer type: Breast invasive carcinoma (BRCA)

Dataset: The Cancer Genome Atlas (TCGA)

# Research Question

Does TP53 dysfunction affect TP53I3 gene expression in breast cancer, and if so, in which direction?

# Project Structure

The project contains three COLAB notebooks:
1- FINAL - 01_cohort_table.ipynb: This cleans and summarises the patient cohort and creates a descriptive Table 1.
2- FINAL - 02_p53_analysis.ipynb: This investigates gene expression across cancer types. It also compares samples of normal, TP53 wild type and TP53 mutant tumours.
3- FINAL - 03_extension.ipynb: This investigates whether TP53 copy number deletion changes the expression of TP53I3 in TP53 wild type breast tumours.

# How to Run the Project:
1- The notebooks are designed to run in Google Colab
2- Clone and/or download this GitHub repository.
3- Open the notebooks in Google Colab or another preferred place.
4- Find the Enter STUDENT_ID variable in each notebook and enter your Sussex username.
5- Run the notebook cells in order (from start to finish). 
6- Make sure the required Python libraries are installed if running locally.

# Main Findings
- The TP53-mutant breast tumours showed significantly higher TP53I3 expression when compared to the TP53 wild-type tumours with a median difference of +0.0726 (p = 0.0174).
- The extension I chose analysed the TP53 copy-number deletion by using a threshold of -0.3. The difference was not statistically significant even though the expression of TP53I3 was a bit lower in the deletion group (median difference = -0.1132, p = 0.1844).

These findings highlight a potential link between TP53 mutation status and increased expression of TP53I3 in breast cancer, however just copy-number deletion did not produce a significant difference in expression 
