## Overview

The repository is organized as a modular machine learning project. This is important because it keeps preprocessing, training, evaluation, and utility logic separated.

## Top-level structure

```text
PlantDisease/
├── src/plantdisease/
│   ├── config.py
│   ├── data/
│   │   ├── download.py
│   │   ├── ingestion.py
│   │   ├── splits.py
│   │   └── preprocess/
│   ├── models/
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

- downloading,
- loading,
- splitting,
- preprocessing-related workflows.

### `src/plantdisease/data/preprocess/`

Contains the image preprocessing modules, including:

- background removal,
- denoising,
- contrast enhancement,
- disease segmentation,
- shadow handling,
- resizing and standardization,
- augmentation.

### `src/plantdisease/models/`

Contains the modeling logic for:

- CNN baselines,
- XGBoost baselines,
- evaluation,
- feature extraction,
- training support.

### `scripts/`

Contains command-line scripts for:

- dataset download,
- preprocessing,
- training,
- evaluation,
- testing demos,
- inference.

### `tests/`

Contains the test suite for preprocessing, CNN, XGBoost, and data splits.

### `data/`

Contains raw and processed project data assets, feature outputs, demo input, and generated outputs.

## Why the structure is useful for the app

Because the repository is modular, it can evolve into an application more cleanly. For example, a future app layer can call the preprocessing and model modules without mixing UI logic directly into training scripts.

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
