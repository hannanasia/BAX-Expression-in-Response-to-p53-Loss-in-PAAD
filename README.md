# BAX Expression in Response to p53 Loss in PAAD
Investigating whether BAX gene expression responds to loss of p53 function in pancreatic adenocarcinoma (PAAD), and determining the direction and statistical significance of any observed differences using TCGA and GTEx data.

## Research question: Does BAX expression respond to p53 loss in pancreatic adenocarcinoma (PAAD)?

- Assigned gene: BAX (BCL2-associated X protein)
- Assigned cancer type: Pancreatic adenocarcinoma (PAAD)
  
The TP53 gene encodes p53, a tumour suppressor protein that regulates cellular responses to DNA damage, including cell cycle arrest and apoptosis. BAX is a pro-apoptotic target gene activated by p53. Therefore, reduced BAX expression might be expected in tumours with impaired p53 function. This project investigates whether this expected relationship is detectable in human tumour expression data.

## Project structure

### Notebook 01: Patient data cleaning and cohort characterisation
This notebook processes clinical data and summarises the characteristics of the assigned cancer cohort.
|Function |Purpose |
|---|---|
|load_and_clean() |Cleans and standardises patient and sample data, handles missing values, extracts patient identifiers, and removes duplicate sample records |
|describe_cohort() |Calculates descriptive statistics for the selected cancer cohort, including patient and sample counts, median follow-up and vital status |

### Notebook 02: Gene expression analysis
This notebook investigates BAX expression across cancer types and its relationship with TP53 mutation status in PAAD.
|Function |Purpose |
|---|---|
|expression_landscape() |Ranks cancer types according to median tumour gene expression|
|compare_groups() |Calculates sample sizes, median expression values, median differences and statistical significance using a two-sided Mann-Whitney U test |
|plot_comparison() |Visualises gene expression across normal tissue, TP53 wild-type tumours and TP53-mutant tumours |
|run_analysis() |Integrates the expression analysis functions and returns a structured dictionary containing the statistical results and final verdict |

### Notebook 03: Extension - Option C: Cross-cancer comparison
This notebook extends the analysis from Notebook 02 to investigate whether the relationship between TP53 mutation status and BAX expression is consistent across different cancer types.
|Function |Purpose |
|--|--|
|compare_across_cancers() |Compares gene expression between TP53-mutant and wild-type tumours across eligible cancer types, returning sample sizes, median expression differences, p-values, and statistical significance. |

A minimum group size of 20 tumour samples was required for both TP53 mutation groups. The analysis also considers the direction and magnitude of expression differences, multiple testing, and the biological implications of the findings.

## Data sources and input files
The datasets contain de-identified human patient and gene expression data derived from The Cancer Genome Atlas (TCGA) and the Genotype-Tissue Expression (GTEx) Project.
|Data file |Notebook |Description |
|---|---|---|
|phenotype_raw_PAAD.csv |Notebook 01 |Clinical and sample-level information including sample identifiers, cancer classifications, follow-up duration, and vital status |
|phenotype_raw_example.csv |Notebook 01 |Worked clinical dataset used to validate the data cleaning and cohort characterisation functions |
|expression_BAX_PAAD.csv |Notebooks 02 and 03 |Assigned BAX expression dataset containing gene expression measurements, cancer types, tissue classifications, TP53 mutation status, and copy number information |
|expression_example.csv |Notebook 02 |Worked CDKN1A expression dataset used to validate the analysis functions against known results |
|variant_lookup.json |All three notebooks | Lookup file used to retrieve the assigned gene and cancer type from the student's Sussex username |

The required datasets are retrieved and loaded through the provided setup cells at the beginning of each notebook. Users do not need to manually download or import the CSV files before executing the notebooks.

The clinical dataset contains deliberately introduced formatting inconsistencies, duplicate records, and missing-value representations, which are addressed during data cleaning.

Gene expression measurements are already transformed to log2(TPM + 0.001); therefore, no additional logarithmic transformation is performed.

Notebook 01 uses a clinical dataset that is independent of the gene expression dataset used in Notebooks 02 and 03. As a result, differences in sample counts between the clinical and expression analyses are expected. All three notebooks can be executed independently, as each contains its own setup cell and retrieves the required datasets.

## Requirements
The project uses Python 3 and the following libraries.
|Library |Purpose |
|---|---|
|pandas |Data manipulation, filtering, and descriptive statistics |
|NumPy |Missing-value representation and reproducible horizontal scatter |
|SciPy |Statistical hypothesis testing using the Mann-Whitney U test |
|Matplotlib |Scientific data visualisation |

## How to run the project
The notebooks can be executed using Google Colab or locally using Visual Studio Code with Jupyter support.
Although all three notebooks can be executed independently, running them in numerical order is recommended to follow the progression from clinical cohort characterisation, to gene expression analysis, and the cross-cancer extension.
Notebook 03 contains the completed Option C extension, which builds upon the biological findings from Notebook 02 without needing to run it beforehand.
### Google Colab
1. Download the notebooks from this GitHub repository.
2. Open the desired notebook in Google Colab.
3. Execute the provided setup cell to import the required libraries and retrieve the appropriate datasets.
4. Run all subsequent cells sequentially from top to bottom.
5. Review the self-check results, statistical outputs, figures, and biological interpretations.
### Visual Studio Code
1. Download this GitHub repository.
2. Ensure Python 3 and Jupyter support are installed.
3. Install the required Python libraries if they are not already available.
4. Open the desired notebook and select the appropriate Python kernel.
5. Execute the setup cell and all subsequent cells sequentially.
6. Review the generated outputs and self-check results
   
An internet connection is required when retrieving the datasets through the setup cells.

## Code design and reproducibility
The seven implemented analytical functions use descriptive variable names, docstrings, and comments explaining the main processing and analytical steps.

The load_and_clean() function standardises clinical records, handles missing values, and removes duplicate sample identifiers before cohort statistics are calculated by describe_cohort().

The compare_groups() function is reused for both tumour versus normal and TP53-mutant versus wild-type comparisons, ensuring a consistent two-sided Mann-Whitney U test is applied. Missing expression values are excluded, and tumours with unknown TP53 mutation status are excluded from the mutation-status comparison.

The plot_comparison() function combines boxplots with individual sample measurements, a colour-blind-friendly colour scheme, and dynamically calculated sample sizes. A fixed random seed of 42 ensures reproducible horizontal scatter, while a figure resolution of 150 dpi and labelled axes improve readability.

The run_analysis() function reuses expression_landscape() and compare_groups() rather than duplicating their analytical logic. Both plot_comparison() and run_analysis() accept gene and cancer type arguments, allowing their application to other suitable datasets.

The compare_across_cancers() function reuses the supplied compare_groups() function to ensure a consistent statistical approach across cancer types. The function accepts a minimum group size as an argument, allowing the eligibility threshold to be adjusted without modifying the underlying analytical logic.

Only tumour samples with known TP53 mutation status and valid expression measurements are included in the cross-cancer comparisons. Results are sorted by ascending p-value to facilitate interpretation.

The cross-cancer visualisation uses a colour-blind-friendly colour scheme to distinguish statistically significant and non-significant comparisons, and to highlight the assigned cancer type. The figure title and legend update according to the assigned gene and cancer type, improving reusability across datasets.

## Testing and Validation
The analytical functions in Notebooks 01 and 02 are validated using the supplied self-check cells, which assess function correctness against known outputs from the worked examples.

Notebook 03 includes six supplied structural checks and four additional independent validation checks designed to assess cancer type eligibility, sample counts, and consistency with the results from Notebook 02.

The original setup and supplied self-check cells are kept without modification. All 50 checks across the three notebooks passed successfully.

## Self-check results
|Function |Checks passed |Total checks |
|---|---|---|
|load_and_clean() |9 |9 |
|describe_cohort() |5 |5 |
|expression_landscape() |7 |7 |
|compare_groups() |7 |7 |
|plot_comparison() |6 |6 |
|run_analysis() |6 |6 |
|compare_across_cancers() |6 |6 |
|Additional Option C checks |4 |4 |
|Total |50 |50 |

## Specific testing examples

### Patient data cleaning
The load_and_clean() self-checks assess the expected output structure, patient and sample identifiers, sample classifications, missing-value handling, and removal of duplicate sample records.

### Cohort characterisation
The describe_cohort() self-checks assess whether descriptive statistics are calculated correctly, including patient counts, sample counts, and clinical characteristics. 

### Expression landscape
The expression_landscape() self-checks assess whether normal tissue is excluded, tumour samples are grouped correctly, and cancer types are ranked by decreasing median expression.

### Statistical comparisons
The compare_groups() self-checks assess sample counts, group medians, median differences, Mann-Whitney U test p-values and statistical significance classifications.

### Scientific visualisation
The plot_comparison() function is tested using CDKN1A expression in BRCA.

The six self-checks assess whether the function:
- Returns a Matplotlib Figure.
- Contains exactly one set of axes.
- Displays three groups on the x-axis.
- Includes a y-axis label.
- Identifies the log2 expression scale.
- Includes the gene symbol in the figure title.

### Integrated analysis
The run_analysis() function is tested against the worked CDKN1A and BRCA example.
Specific outputs include:
|Tested output |Expected result |
|---|---|
|Gene |CDKN1A |
|Cancer type |BRCA |
|Highest-ranked cancer type |PAAD |
|Number of dictionary keys |7 |
|TP53 expression verdict |"down" |

The self-checks also assess whether both statistical comparisons are returned as dictionaries and whether the verdict belongs to the three permitted classifications.

### Cross-cancer comparison
The compare_across_cancers() function is validated using six supplied structural checks, which assess whether the function:
- Returns a DataFrame containing the required columns.
- Includes each cancer type only once.
- Retains only cancer types that meet the minimum group size.
- Sorts results by ascending p-value.
- Resets the DataFrame index.
- Correctly classifies statistical significance.

Four additional independent checks were added to assess whether:
- All eligible cancer types are included in the results.
- TP53-mutant and TP53-wild-type sample counts are correct for each eligible cancer type.
- The PAAD median expression difference agrees with Notebook 02.
- The PAAD p-value agrees with Notebook 02.

These additional checks assess the accuracy of the cross-cancer analysis beyond the required output structure and confirm consistency between the core analysis and extension.

## Key findings
### Clinical cohort characteristics
|Characteristic |Result |
|---|---|
|Unique patients |178 |
|Total clinical samples |183 |
|Tumour samples |179 |
|Normal tissue samples |4 |
|Median recorded follow-up |1.3 years |
|Sample records with deceased vital status |95 |

### Expression landscape
|Measure |Result |
|---|---|
|Number of cancer types examined |12 |
|Highest-ranked cancer type |COAD |
|PAAD expression ranking |3rd |
|PAAD tumour samples |178 |
|Median BAX expression in PAAD tumours |7.044 |

### Statistical comparisons
|Measure |Tumour versus normal |TP53-mutant versus wild-type |
|---|---|---|
|Group A sample size |178 |103 |
|Group B sample size |167 |67 |
|Group A median expression |7.044 |7.026 |
|Group B median expression |4.379 |7.110 |
|Median difference |+2.665 |-0.084 |
|Mann-Whitney U test p-value |2.29 x 10<sup>-56</sup> |0.146 |
|Statistically significant |Yes |No |

Expression measurements and median differences are reported on the log2(TPM + 0.001) scale. Statistical significance is defined using a threshold of p < 0.05.

### Cross-cancer comparison
|Measure |Result |
|--|--|
|Cancer types examined |12 |
|Minimum sample size per TP53 mutation group |20 |
|Eligible cancer types |12 |
|Excluded cancer types |0 |
|Cancer types with lower BAX expression in TP53-mutant tumours |10 |
|Cancer types with higher BAX expression in TP53-mutant tumours |2 |
|Statistically significant comparisons (unadjusted p < 0.05) |4 |
|Non-significant comparisons |8 |
|Expected false positives under the global null hypothesis |0.6 |

### Statistically significant cross-cancer comparisons
|Cancer type |TP53-mutant samples |TP53 wild-type samples |Median differences |p-value |
|--|--|--|--|--|
|COAD |163 |106 |-0.408 |6.82 x 10<sup>-7</sup> |
|GBM |51 |98 |-0.363 |7.50 x 10<sup>-4</sup> |
|STAD |200 |210 |-0.096 |0.011 |
|LUAD |257 |250 |-0.102 |0.042 |

Median expression differences were calculated as TP53-mutant minus TP53-wild-type expression on the log2(TPM + 0.001) scale.

COAD and GBM showed the largest reductions in median BAX expression, whereas PAAD showed a smaller, non-significant reduction (-0.084, p = 0.146). 

## Biological interpretation and limitations
The slightly lower expression of BAX in TP53-mutant tumours is directionally consistent with its biological role as a p53-activated target gene. However, the statistical analysis provides insufficient evidence to support a detectable association between TP53 mutation status and BAX expression in PAAD.

The absence of statistical significance does not demonstrate the absence of a biological effect. Furthermore, TP53 mutation is used as an indicator of potential p53 dysfunction rather than a direct measurement of functional p53 loss.

The final classification is therefore "no change", representing no statistically detectable difference rather than proof of identical expression.

The cross-cancer analysis provides a wider biological context for the PAAD findings. BAX expression was lower in TP53-mutant tumours in 10 of the 12 cancer types examined, which is consistent with its role as a p53-activated pro-apoptotic target gene.

However, differences in sample sizes and expression variability may influence the statistical power of individual comparisons. Differences in statistical significance alone cannot establish that the underlying biological effects differ between cancer types.

Performing 12 statistical comparisons also increases the likelihood of obtaining significant results by chance. At a significance threshold of 0.05, an average of 0.6 false positives would be expected if there were no genuine associations across all 12 cancer types. As no correction for multiple testing was applied, the findings for STAD and LUAD should be interpreted with greater caution, as their p-values were closer to the significance threshold of 0.05 than those for COAD and GBM, which showed stronger statistical evidence of an association.

Other factors that may influence BAX expression, such as gene copy number and alternative regulatory pathways, were not investigated.

## Final conclusion
Although BAX expression was slightly lower in TP53-mutant than in TP53-wild-type PAAD tumours (median difference = -0.084 log2 (TPM + 0.001), p = 0.146), there remains insufficient evidence that BAX expression responds to p53 loss in PAAD, whilst the predominantly lower expression observed across other cancer types is consistent with its role as a p53-activated target gene and suggests that this relationship may depend upon the biological context of each cancer type.

## References 
The results are based upon data generated by the TCGA Research Network: https://www.cancer.gov/tcga.

Normal tissue expression data were obtained from the GTEx Project, supported by the Common Fund of the Office of the Director of the National Institutes of Health, NCI, NHGRI, NHLBI, NIDA, NIMH and NINDS.

Expression - Vivian J et al. Toil enables reproducible, open source, big biomedical data analyses. Nat Biotechnol 35, 314-316 (2017).
Access - Goldman MJ et al. Visualizing and interpreting cancer genomics data via the Xena platform. Nat Biotechnol 38, 675-678 (2020).
TP53 mutation calls - Ellrott K et al. Scalable open science approach for mutation calling of tumor exomes using multiple genomic pipelines. Cell Syst 6, 271-281 (2018).
Copy number - Hoadley KA et al. Cell-of-origin patterns dominate the molecular classification of 10,000 tumors from 33 types of cancer. Cell 173, 291-304 (2018).
Clinical follow-up - Liu J et al. An integrated TCGA pan-cancer clinical data resource to drive high-quality survival outcome analytics. Cell 173, 400-416 (2018).
