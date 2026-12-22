# Climate Data Analysis, Prediction and Clustering (Algeria)

Data Mining project, M2 SII, USTHB (2026–2027).

**Authors:** Tazir Ghofrane, Larbi Mounira  
**Supervisor:** Dr. Houacine Naila

## Overview

We use ERA5-Land monthly data over Algeria (January 2015 – September 2026, 12 climate variables) for two tasks:

1. **Supervised learning:** predict the 2 m temperature class (Cold, Moderate, Hot) of the following month.
2. **Unsupervised learning:** identify climate zones and follow them from 2016 to 2025.

## Notebooks

Run them in this order:

| Notebook | Content |
|---|---|
| `Partie1*.ipynb` | Data correction, EDA and supervised preprocessing |
| `Partie2.ipynb` | Rebalancing, classification models and evaluation |
| `Partie3Unsupervised_Dataset_Preparation.ipynb` | Annual dataset for clustering |
| `Partie3Clustering.ipynb` | Clustering, comparison and evolution maps |

## Data

- Climate data: [ERA5-Land monthly averaged reanalysis](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-monthly-means) (Copernicus Climate Data Store)
- Boundaries: [SimpleMaps, Algeria](https://simplemaps.com/gis/country/dz)

The accumulated variables of the monthly averaged product are wrong from September 2022 to February 2024 (known ECMWF issue). They were replaced with the *monthly averaged by hour of day* product at 00:00.

## Requirements

The notebooks were written for Google Colab and read data from Google Drive. Update the paths to match your own folder.

```bash
pip install numpy pandas scipy xarray netcdf4 regionmask matplotlib seaborn scikit-learn imbalanced-learn scikit-optimize optuna joblib
```

## Main results

**Classification** (stratified test sample of 40,000 instances, training sample of 20,000, SMOTE):

| Model | F1-macro | MCC |
|---|---|---|
| **SVM** | **0.910** | **0.878** |
| Soft Voting | 0.895 | 0.857 |
| Hard Voting | 0.893 | 0.855 |
| AdaBoost | 0.889 | 0.856 |
| Random Forest | 0.886 | 0.846 |
| KNN | 0.869 | 0.821 |

**Clustering:** DBSCAN with PCA obtained the best mean rank among the tested variants. It finds one large Saharan cluster and two small northern clusters every year. Noise points are excluded from its metrics, and no lasting shift of the zones was observed.
