# Predicting Cancer Dependencies from RPPA Protein Expression

A replication study based on Chen et al. (2020) - "Predicting Cancer Cell Line Dependencies From the Protein Expression Data of Reverse-Phase Protein Arrays" published in *JCO Clinical Cancer Informatics*.

## Overview

This project implements a simplified version of the machine learning pipeline described in the paper to predict cancer cell line dependencies using RPPA (Reverse-Phase Protein Arrays) protein expression data.

## Project Structure

```
.
├── README.md
├── analysis_notebook.ipynb    # Main analysis notebook
├── data/
│   ├── CCLE_RPPA_20181003.csv # RPPA protein expression (899 cell lines × 214 proteins)
│   ├── gene_effect_19Q1.csv   # CRISPR/Cas9 dependency scores (download required)
│   └── sample_info.csv        # Cell line mapping (CCLE Name ↔ DepMap_ID)
└── figures/
    ├── rppa_vs_dependency_scatter.png  # Scatter plots for top genes
    └── model_comparison_r2.png         # Model performance comparison
```

## Data Sources

| Dataset | Source | Description |
|---------|--------|-------------|
| RPPA protein expression | CCLE | 214 protein markers across 899 cell lines |
| CRISPR/Cas9 dependency | DepMap19Q1 | Gene effect scores (0 = not essential, -1 = essential) |
| Cell line mapping | CCLE | Links CCLE names to DepMap IDs |

## Methodology

Following the ML schema from Figure 2 of the paper:

1. **Data Preprocessing**
   - Align cell lines between RPPA and dependency datasets
   - Map RPPA antibodies to gene names
   - Filter for genes with matching protein and dependency data

2. **Machine Learning Pipeline**
   - **Train/Test Split:** 70% training, 30% testing
   - **Cross-Validation:** 10-fold CV repeated 10 times
   - **Models:** Baseline (mean), Linear Regression, Random Forest
   - **Metrics:** RMSE and R² for evaluation

3. **Predictability Criterion**
   - A gene is "predictable" if at least one model outperforms baseline on both training and test sets

## Results

Top predictable genes from our analysis:

| Gene | R² (Test) | Predictable |
|------|-----------|-------------|
| BCL2 | 0.32 | Yes |
| CCNE1 | 0.29 | Yes |
| ERBB2 | 0.20 | Yes |

These results align with the paper's finding that protein expression contains substantial predictive power for cancer dependencies.

## Requirements

```
pandas
numpy
scikit-learn
matplotlib
seaborn
```

## Setup

### Download Required Data

The DepMap gene effect file (`gene_effect_19Q1.csv`) is too large for GitHub. Download it manually:

1. Go to [DepMap Portal](https://depmap.org/portal/download/)
2. Download **CRISPR (DepMap 19Q1)** gene effect data
3. Save as `data/gene_effect_19Q1.csv`

Alternatively, download directly:
```bash
# From DepMap (may require account)
wget -O data/gene_effect_19Q1.csv "https://ndownloader.figshare.com/files/14221385"
```

### Run Analysis

1. Ensure all data files are in the `data/` directory
2. Open and run `analysis_notebook.ipynb`
3. Results and figures will be generated automatically

## Note

The most challenging part of this study for me was organizing the data, because finding the predictor X variables and the dependent Y variables depends on it. The data was very disorganized, and I had to rely on tools to make sense of it. Ideally, the genes would have been clearly identified with their corresponding proteins, because knowing that would have made the workflow toward machine learning or other methods very straightforward. The real challenge in understanding this, from my perspective, was data organization—especially since I believe the datasets have been updated and names have changed. Nevertheless, the analyses were performed correctly.

## References

Chen MJ, Li J, Mills GB, Liang H. (2020). "Predicting Cancer Cell Line Dependencies From the Protein Expression Data of Reverse-Phase Protein Arrays." *JCO Clinical Cancer Informatics*, 4:357-366.
