# Project_2

## Background
*TP53* is the most frequently mutated gene in human cancer. Its protein, p53, is a transcription factor that switches on target genes when a cell is damaged. When p53 is lost, a gene can respond in 3 different ways:
- **Direct p53 target:** expression goes down, because the switch is gone.
- **Proliferation gene held back by the p53 checkpoint:** expression goes up, because the brake is gone
- **Neither:** there is no change
  
My gene is **FOXM1**, a transcription factor that drives cell division. My cancer type is **PAAD (pancreatic adenocarcinoma)**. The project measures which of the three behaviours FOXM1 shows in real patient tumours.

## Research question 
> Does FOXM1 expression respond to loss of p53 function in pancreatic adenocarcinoma, and in which direction?

## Answer
> **FOXM1 is higher in TP53-mutant pancreatic cancer, by a median of +0.42 on the log2 scale (~ 1.3-fold, p = 0.0017), consistent with FOXM1 being a proliferative gene normally held back by p53 rather than a direct p53 target.**

## Key results
| Analysis | Result |
|---|---|
| Notebook 01 | 183 samples from 178 patients (179 tumour, 4 normal); median follow-up 1.3 years; 95 deceased samples (93 patients) |
| Notebook 02 | FOXM1 ranks 8th of 12 cancer types in PAAD (median 3.05 log2 TPM); highest in ESCA |
| Tumour vs normal | +3.94 log2 (about 15-fold), p = 1.4e-54 (178 tumour vs 167 normal) |
| TP53 mutant vs wild-type | +0.42 log2 (~ 1.3-fold), p = 0.0017 (103 mutant vs 67 wild-type) |
| Verdict | **up** |

## Repository contents
| File | Purpose |
|---|---|
| `Copy_of_00_start_here.ipynb` | Project instructions and setup check |
| `294080_01_cohort_table.ipynb` | Cleans the raw patient export and builds Table 1 |
| `294080_02_p53_analysis.ipynb` | Landscape, two statistical comparisons, figure, and the assembled answer |

## Data 
All the data comes from open-access TCGA (tumours) and GTEx (normal tissue), de-identified and downloaded automatically by the notebooks. 

## How to run
1. Open each notebook in Google Colab.
2. In the first code cell, set 'STUDENT_ID' to your sussex username. It sets the gene and camcer type.
3. Choose **Runtime -> Restart and run all**. The data files download automatically.
4. Notebook 01 and 02 are independent, so can be run in either order

## Code design 
- **'load_and_clean'** reads every column as text, turn all "missing" spellings into NaN *before* converting into numbers, converts follow-up days into years, and drops duplicate samples.
- **'compare_groups'** is one function called twice (tumour vs normal, and TP53 mutant vs wild-type), rather than two almost identical functions. It uses a two-sided Mann-Whitney U test, because expression data is skewed.
- **'run_analysis'** reuses 'expression_landscape' and 'compare_groups' instead of repeating their code.
- **'plot_comparison'** overlays every sample as a point on the boxes, with sample sizes in the axis labels, so the number of samples behind each box is visible.

## Testing 
Each function has a check cell that runs it on a worked example with known answers, column order, group sizes, differences and verdict. All checks passed.
