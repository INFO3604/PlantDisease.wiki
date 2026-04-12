# Repository Structure

## Overview

The updated repository is now better described as a **hybrid ML + application codebase**.

It contains:

- core ML source code,
- training and evaluation scripts,
- exported model artifacts,
- a Streamlit web app,
- tests and acceptance scripts.

## Top-level structure

```text
PlantDisease/
├── .devcontainer/
├── .streamlit/
├── data/
├── exports/
├── models/
├── scripts/
├── src/plantdisease/
├── tests/
├── webapp/
├── PREPROCESSING_README.md
├── README.md
├── analyze_features.py
├── check_features.py
├── config.yaml
├── pyproject.toml
├── requirements.txt
├── run_tests_table.py
├── test_acceptance_criteria.py
└── validate_acceptance_criteria.py
```

## Core source layer

### `src/plantdisease/`

This is the main ML and preprocessing package.

#### `src/plantdisease/data/`

Contains ingestion, splitting, and preprocessing modules.

#### `src/plantdisease/data/preprocess/`

Contains the preprocessing implementation for:

- background removal,
- shadow handling,
- disease segmentation,
- denoising,
- grayscale conversion,
- resize standardization.

#### `src/plantdisease/features/`

Contains `extract_features.py`, which builds the **109-feature vector** used by the traditional ML branch and the current web app.

#### `src/plantdisease/models/`

Contains the model implementations and utilities for:

- CNN baselines,
- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost,
- evaluation helpers.

## Script layer

### `scripts/`

The updated script layer includes:

- preprocessing demos,
- dataset-wide feature extraction,
- classifier comparison,
- CNN training,
- Random Forest training,
- evaluation utilities,
- split generation,
- inference utilities.

A particularly important addition is `evaluate_all_classifiers.py`, which trains and compares all six traditional classifiers and exports their artifacts.

## Artifact layer

### `models/`

Stores model checkpoints and exported artifacts.

### `models/exports/`

This folder is especially important for the app because it stores files such as:

- exported classifier pickles,
- class names,
- feature column order.

## Application layer

### `webapp/`

This is the user-facing application layer.

It contains:

- the Streamlit entry page,
- diagnosis page,
- glossary and references pages,
- static branding assets.

## Validation layer

### `tests/`

Contains the main test suite.

### Acceptance scripts

The repo also includes standalone validation helpers such as:

- `test_acceptance_criteria.py`,
- `validate_acceptance_criteria.py`,
- `run_tests_table.py`.

These strengthen the repo’s documentation and delivery quality.

## Why this structure matters

The updated structure shows that the project is no longer only about experiments. It now supports a full path from:

1. raw image,
2. preprocessing,
3. feature generation,
4. model comparison,
5. artifact export,
6. app-based inference.
