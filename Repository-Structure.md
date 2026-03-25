## Overview

The repository is organized as a modular machine-learning project. That modularity matters because preprocessing, feature engineering, training, evaluation, and utilities are kept separate.

## Top-level structure

```text
PlantDisease/
├── src/plantdisease/
│   ├── config.py
│   ├── data/
│   │   ├── ingestion.py
│   │   ├── splits.py
│   │   └── preprocess/
│   ├── features/
│   │   └── extract_features.py
│   ├── models/
│   │   ├── cnn_baseline.py
│   │   ├── train_rf.py
│   │   ├── train_svm.py
│   │   ├── train_logistic_regression.py
│   │   ├── train_knn.py
│   │   ├── train_xgboost.py
│   │   ├── train_catboost.py
│   │   ├── rf_ensemble.py
│   │   ├── evaluate.py
│   │   ├── train.py
│   │   └── utils.py
│   └── utils/
├── scripts/
├── tests/
├── data/
├── models/
├── exports/
├── config.yaml
├── requirements.txt
├── pyproject.toml
└── PREPROCESSING_README.md
```

## Key directories

### `src/plantdisease/`

Contains the main project source code.

### `src/plantdisease/data/`

Handles:

- ingestion,
- splitting,
- preprocessing-related workflows.

### `src/plantdisease/data/preprocess/`

Contains the image-processing modules used for:

- background removal,
- shadow handling,
- disease segmentation,
- denoising,
- grayscale conversion,
- resize standardization.

### `src/plantdisease/features/`

Contains the feature-engineering layer that converts pipeline outputs into the **55-feature vector** used by the traditional ML branch.

### `src/plantdisease/models/`

Contains the model implementations and support code for:

- CNN baselines,
- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost,
- evaluation utilities.

### `scripts/`

Contains command-line scripts for:

- demo preprocessing,
- feature extraction across the dataset,
- CNN training,
- Random Forest training,
- evaluation,
- split generation,
- CNN inference workflows.

### `tests/`

Contains the automated test suite for preprocessing, CNN models, traditional classifiers, Random Forest utilities, and split logic.

### `data/`

Contains raw data, processed artifacts, extracted features, demo input, and demo outputs.

## Why this structure is useful

Because the repository is modular, it can later support a cleaner app layer without mixing UI logic directly into research and training code.

## Suggested future additions for the full app

A later deployment-oriented version of Plant App may add directories such as:

```text
app/
├── api/
├── ui/
├── inference/
├── linkage/
└── schemas/
```

That would separate:

- research code,
- deployment code,
- UI logic,
- diagnostic reasoning,
- app-facing outputs.
