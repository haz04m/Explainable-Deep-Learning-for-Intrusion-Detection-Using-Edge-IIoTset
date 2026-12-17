# Explainable Deep Learning for Intrusion Detection Using Edge-IIoTset

An analysis workspace for checking the Edge-IIoTset CSV, examining attack labels, and profiling features by attack type before developing explainable deep-learning intrusion detectors.

## Structure

- `data/README.md` explains how to obtain and place the dataset.
- `notebooks/01_dataset_exploration.ipynb` checks CSV record integrity.
- `notebooks/02_data_quality_analysis.ipynb` summarizes binary and attack-type label distributions.
- `notebooks/03_feature_analysis.ipynb` builds per-attack feature profiles in chunks.
- `reports/` contains placeholder CSVs for the six planned analyses.

## Run in Google Colab

The notebooks expect the dataset at:

```
/content/drive/MyDrive/DNN-EdgeIIoT-dataset.csv
```

Mount Google Drive before running the code cells. Notebook 03 writes `reports/03_feature_class_profile.csv`; run it with the repository root as the notebook working directory.

Notebook 03 reads 100,000 rows per chunk to limit memory use. The full dataset may take some time to process.

## Dataset

The CSV is not included in this repository. See `data/README.md` for the dataset source and citation details.
