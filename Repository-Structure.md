

## Overview

The repository is organized as a modular machine learning project. This is important because it keeps preprocessing, feature engineering, training, evaluation, and utility logic separated.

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
│   │   ├── rf_ensemble.py
│   │   ├── evaluate.py
│   │   └── train.py
│   └── utils/
├── scripts/
├── tests/
├── data/
├── config.yaml
├── requirements.txt
├── pyproject.toml
├── PREPROCESSING_README.md
└── Methodology_Preprocessing_Pipeline.docx
```

## Key directories

### `src/plantdisease/`

Contains the main project source code.

### `src/plantdisease/data/`

Handles:

- loading,
- splitting,
- preprocessing-related workflows.

### `src/plantdisease/data/preprocess/`

Contains the image preprocessing modules, including:

- background removal,
- denoising,
- disease segmentation,
- shadow handling,
- resizing and standardization.

### `src/plantdisease/features/`

Contains the dedicated feature engineering layer.

This is where the repository converts processed leaf imagery and disease masks into structured numeric descriptors that can be used for traditional machine learning and future evidence-based reasoning.

### `src/plantdisease/models/`

Contains the modeling logic for:

- CNN baselines,
- Random Forest ensemble classification,
- evaluation,
- training support.

### `scripts/`

Contains command-line scripts for:

- demo preprocessing,
- creating splits,
- CNN training,
- Random Forest training,
- evaluation,
- inference.

### `tests/`

Contains the test suite for preprocessing, CNNs, Random Forest, and data splits.

### `data/`

Contains raw and processed project data assets, extracted feature files, demo input, and generated outputs.

## Why the structure is useful for the app

Because the repository is modular, it can evolve into an application more cleanly. A future app layer can call the preprocessing, feature extraction, and model modules without mixing UI logic directly into training scripts.

## Suggested future additions

To support the full Plant App, future folders may include:

```text
app/
├── api/
├── ui/
├── inference/
├── linkage/
└── schemas/
```

This would allow the project to separate:

- research code,
- deployment code,
- UI logic,
- diagnostic reasoning,
- user outputs.
