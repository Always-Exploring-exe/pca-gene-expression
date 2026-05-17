# PCA on Gene Expression Data

This project applies Principal Component Analysis (PCA) to breast cancer gene expression data to reproduce the analysis from the Nature Primer *"What is principal component analysis?"* (Jolliffe & Cadima, 2016).

## The Dataset

The data comes from [GSE5325](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5325), a study of 105 breast cancer patients. Each patient is labeled as either **ER+** (estrogen receptor positive) or **ER−**. The expression matrix has ~16,000 genes, but two genes in particular — **XBP1** and **GATA3** — are known markers of ER status and are the focus of this analysis.

## What I Did

The analysis is done in a Jupyter notebook (`pca_analysis.ipynb`). It reproduces all six panels of Figure 1 from the Nature Primer:

| Figure | Description |
|--------|-------------|
| **a** | Scatter plot of XBP1 vs GATA3 expression, colored by ER status |
| **b** | Same scatter with PC1 and PC2 eigenvectors drawn as arrows |
| **c** | 1D projection onto PC1, showing all patients then ER−/ER+ separately |
| **d** | Scree plot — proportion of variance explained per principal component |
| **e** | Full-matrix PCA (PC1 vs PC2) with XBP1 and CCNB2 gene loadings labeled |
| **f** | Same PC1 vs PC2 plot colored by K-Means clustering (unsupervised) |

## How to Run

You'll need Python 3 with the following packages installed:

```bash
pip install numpy pandas matplotlib scikit-learn
```

Then either open the notebook in Jupyter/VS Code:

```bash
jupyter notebook pca_analysis.ipynb
```



## Key Takeaway

Even though the data has ~16,000 dimensions, a single principal component (PC1) is enough to cleanly separate ER+ from ER− patients. This is exactly what PCA is designed to do — find the directions of maximum variance that happen to carry the most biological signal.

## Files

```
PCA_Gene_Expression/
├── pca_analysis.ipynb    # Main notebook with all 6 figures inline
├── data/                 # Gene expression data (from GEO GSE5325)
│   ├── filtered.tsv.gz   # Expression matrix (105 patients × ~16k genes)
│   ├── columns.tsv.gz    # Gene ID to symbol mapping
│   └── class.tsv         # ER status labels (1 = ER+, 0 = ER−)
└── fig1a_scatter.png     # Output figures (generated on run)
```
