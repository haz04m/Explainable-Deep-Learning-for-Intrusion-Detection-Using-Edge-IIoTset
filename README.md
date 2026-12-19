# Explainable-IIoT-IDS

Reproducible Google Colab notebooks for Edge-IIoTset binary intrusion detection, Logistic Regression, MLP, SHAP, permutation importance, and feature ablation.

## Structure
- `notebooks/`: nine notebooks in execution order.
- `data/`: placeholder for locally generated preprocessing arrays (not committed).
- `results/`: placeholder for generated metrics and figures (not committed).
- `models/`: trained models generated during execution (not committed).

## Dataset setup
The original `DNN-EdgeIIoT-dataset.csv` is not included because it is large. Obtain it from the official Edge-IIoTset source and place it in the root of your Google Drive. Change `DATA_PATH` in the notebooks if needed.

## Execution order
Run notebooks 01 through 09 in numerical order in Google Colab. Notebook 04 creates the arrays required by notebooks 05–09.

## Main settings
- Target: `Attack_label` (0=Normal, 1=Attack).
- `Attack_type` is retained for stratification and category-level analysis, not used as an input feature.
- 18 numerical input features are explicitly listed in each notebook.
- Split: original 70/15/15 stratified split, random seed 42.
- Imputation: median; scaling: StandardScaler; both fitted on training only.
- MLP: Dense(128, ReLU), Dense(64, ReLU), Dropout(0.3), Dense(1, sigmoid); Adam 0.001; batch size 1024; up to 50 epochs.

## Important evaluation limitation
The original split was later audited and identical feature vectors were found across partitions, including 73,562 test records with exact matches in training and three groups with conflicting labels. These notebooks reproduce the original workflow, not a group-separated evaluation. Report this limitation clearly; do not claim the original test set is fully independent.
