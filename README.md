
Gene Expression Analysis of Endometriosis Using RNA-seq Data (NCBI GEO: GSE135485)

Detail| Information
Prepared by| Meghana S.
Organization| SWYNEX Technologies
Internship duration| 18 November 2026 – 18 December 2026
Field| Bioinformatics
Project type| RNA-seq Gene Expression Analysis
Dataset| NCBI GEO: GSE135485

1. Overview

This repository contains the final report (Task 4) of my Bioinformatics Internship at SWYNEX Technologies. It consolidates the work completed across Tasks 1–3 using the publicly available NCBI Gene Expression Omnibus (GEO) dataset GSE135485, titled Gene expression signature of endometrial samples from women with and without endometriosis.

Aim: To explore gene-expression differences associated with endometriosis using a public RNA-seq dataset and a basic bioinformatics workflow.

Research question: What gene-expression differences are observed between endometriosis-associated samples and normal endometrium controls in the processed GSE135485 gene-level results?

2. Dataset Description

Parameter| Description
Repository| NCBI Gene Expression Omnibus (GEO)
Accession number| GSE135485
Organism| Homo sapiens
Experiment type| Expression profiling by high-throughput sequencing (RNA-seq)
Platform| Illumina HiSeq 3000 (GPL21290)
Total GEO samples| 58
Endometriosis samples| 54
Normal endometrium controls| 4
Analysis table| 22,340 gene-level rows × 9 columns

Note: The GEO series contains 58 biological samples, whereas the processed analysis table contains 22,340 gene-level rows. These represent different quantities.

The dataset has an imbalanced sample distribution, with 54 endometriosis samples and 4 normal endometrium controls. This should be considered when interpreting the results.

3. Tools and Technologies Used

- Python: Data handling, quality checks, differential-expression summaries and visualisation.
- Pandas: Data loading, cleaning and tabular analysis.
- Matplotlib and Seaborn: Data visualisation.
- Jupyter Notebook: Python-based analysis.
- Microsoft Excel: Gene-list inspection, filtering and organisation.
- GitHub: Code, documentation and project publication.
- NCBI GEO: Public biological dataset source.

4. Internship Tasks

Task 1 – Biological Dataset Selection

Objective: To identify and select a suitable public RNA-seq dataset for a bioinformatics project.

Tools: NCBI GEO and GitHub.

Method:

1. Explored the NCBI GEO database.
2. Identified dataset GSE135485.
3. Reviewed the dataset title, organism, experiment type, platform and sample information.
4. Documented the dataset selection and project details.

Result: GSE135485 was selected for exploratory gene-expression analysis of endometriosis-associated samples and normal endometrium controls.

GitHub repository:
https://github.com/Meghana04-S/SWYNEX-Biological-Dataset-Selection

Figure 1: Task 1 completion summary.

"Task 1 completion summary" (images/fig01_task1.jpg)

Task 2 – Data Cleaning and Basic Analysis

Objective: To inspect the gene-level dataset, perform basic quality checks, classify differentially expressed genes and generate a volcano plot.

Tools: Python (Pandas), Microsoft Excel, Jupyter Notebook, GitHub and NCBI GEO.

Method:

1. Loaded the Excel dataset using "pd.read_excel()".
2. Checked the dataset dimensions using "shape", obtaining 22,340 rows and 9 columns.
3. Inspected the column names and initial records using "head()".
4. Examined missing values, duplicate rows and missing Gene IDs.
5. Used descriptive statistics to understand the numerical data.
6. Classified genes using the working criteria:
   - Adjusted p-value (padj) < 0.05.
   - Absolute log2 fold change > 1.
   - Upregulated: log2 fold change > +1.
   - Downregulated: log2 fold change < −1.
7. Generated a volcano plot to visualise the differential-expression categories.
8. Used Microsoft Excel to inspect and organise the gene list.

Data columns inspected:

GeneID, padj, pvalue, lfcSE, stat, log2FoldChange, baseMean, Symbol and Description.

Data Quality Assessment

Quality check| Result
Total gene-level rows| 22,340
Total columns| 9
Missing adjusted p-values| 3,488
Missing raw p-values| 46
Missing gene descriptions| 639
Duplicate rows| 0
Missing Gene IDs| 0

Differential-Expression Summary

Category| Number of genes
Upregulated| 98
Downregulated| 30
Not significant| 18,724
Missing adjusted p-value| 3,488
Total| 22,340

Note: The not-significant category represents rows with available adjusted p-values that did not satisfy the specified differential-expression criteria. Rows without adjusted p-values were tracked separately.


GitHub repository:
https://github.com/Meghana04-S/SWYNEX-Biological-Dataset-Selection

Task 3 – Visualization and Interpretation

Objective: To visualise and interpret the differential-expression results obtained during Task 2.

Tools: Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook, Microsoft Excel, GitHub and NCBI GEO.

Method:

1. Created a bar chart comparing the number of upregulated and downregulated genes.
2. Reviewed the volcano plot to understand the distribution of differentially expressed genes.
3. Generated a heatmap using the log2 fold-change values of the 20 most upregulated and 20 most downregulated genes.
4. Examined the visual patterns and summarised the observations.

Results and Observations:

- Upregulated genes: 98.

- Downregulated genes: 30.

- The ratio of upregulated to downregulated genes was approximately 3.3:1.

- The strongest upregulated genes in the analysed table included:
 
  - Sodium voltage-gated channel alpha subunit 7 (log2FC: 8.04).
  - Solute carrier family 7 member 14 (log2FC: 7.67).
  - Fin bud initiation factor homolog (log2FC: 7.63).
  - Claudin 11 (log2FC: 7.04).
  - Complement C7 (log2FC: 6.60).

- The strongest downregulated genes included:
 
  - Activity regulated cytoskeleton associated protein (log2FC: −5.05).
  - Uncharacterized LOC105374480 (log2FC: −4.96).
  - Dual specificity phosphatase 2 (log2FC: −4.19).

Figures:

Figure 6: Bar chart comparing upregulated and downregulated genes.

"Differential-expression bar chart" (images/fig06_bar_chart.jpg)

Figure 7: Heatmap of selected differentially expressed genes.

"Gene fold-change heatmap" (images/fig07_heatmap.jpg)

Figure 8: Task 3 completion summary.

"Task 3 completion summary" (images/fig08_task3.jpg)

Heatmap interpretation note: The heatmap represents log2 fold-change values of selected genes. It is not a sample-level gene-expression heatmap.

GitHub repository:
https://github.com/Meghana04-S/SWYNEX-Visualization-and-Interpretation

Task 4 – Final Bioinformatics Report

Objective: To consolidate the work performed in Tasks 1–3 into a structured final internship report.

Method:

1. Organised the work completed in the previous tasks.
2. Compiled dataset information, methodology and analysis results.
3. Included the volcano plot, bar chart, heatmap and supporting screenshots.
4. Reviewed the reported data-quality results and gene counts.
5. Prepared the final report in PDF and DOCX formats.
6. Prepared the GitHub README and project documentation.
7. Prepared a LinkedIn post describing the internship project and learning outcomes.

Deliverables:

- Final Bioinformatics Internship Report (PDF).
- Editable report (DOCX).
- GitHub project documentation.
- Supporting figures and screenshots.

GitHub repository:
https://github.com/Meghana04-S/SWYNEX-Final-Bioinformatics-Report

5. Limitations

1. A total of 3,488 rows lacked adjusted p-values; therefore, their statistical significance could not be assessed using the selected criteria.
2. A total of 46 rows lacked raw p-values.
3. A total of 639 rows lacked gene descriptions.
4. The dataset contains an imbalanced sample distribution (54 endometriosis samples and 4 normal endometrium controls).
5. The analysis was based on one GEO dataset, and the findings may depend on the original study design and data-processing methods.
6. Group labels and the biological comparison direction should be verified against the original GEO sample metadata and analysis contrast.
7. Functional enrichment analysis and independent validation were not performed.
8. The results should be considered exploratory and should not be interpreted as clinically validated biomarkers.

6. Repository Structure

SWYNEX-Final-Bioinformatics-Report/
│
├── README.md
├── Meghana_S_SWYNEX_Final_Bioinformatics_Internship_Report.pdf
├── Meghana_S_SWYNEX_Final_Bioinformatics_Internship_Report.docx
│
└── images/
    ├── fig01_task1.jpg
    ├── fig02_python_code.jpg
    ├── fig03_excel_gene_list.jpg
    ├── fig04_volcano_plot.jpg
    ├── fig05_task2.jpg
    ├── fig06_bar_chart.jpg
    ├── fig07_heatmap.jpg
    └── fig08_task3.jpg

7. References

1. NCBI Gene Expression Omnibus. GSE135485: Gene expression signature of endometrial samples from women with and without endometriosis. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE135485

2. Edgar R, Domrachev M, Lash AE. Gene Expression Omnibus: NCBI gene expression and hybridization array data repository. Nucleic Acids Research. 2002;30(1):207–210.

3. Barrett T, et al. NCBI GEO: archive for functional genomics data sets – update. Nucleic Acids Research. 2013;41(D1):D991–D995.

4. McKinney W. Data structures for statistical computing in Python. Proceedings of the 9th Python in Science Conference. 2010:56–61.

5. Hunter JD. Matplotlib: A 2D graphics environment. Computing in Science & Engineering. 2007;9(3):90–95.

6. Waskom ML. seaborn: statistical data visualization. Journal of Open Source Software. 2021;6(60):3021.

---

Author: Meghana S.
Organization: SWYNEX Technologies
GitHub: https://github.com/Meghana04-S

#SWYNEX #Internship #Bioinformatics #RNAseq #GeneExpressionAnalysis 
