# System Architecture

## Overview

The updated repository is best understood as a **three-layer architecture**:

1. **image analysis layer**,
2. **modeling and export layer**,
3. **application layer**.

The codebase already implements all three at different levels of maturity.

## High-level architecture

```mermaid
flowchart TD
    A[Leaf image input] --> B[Preprocessing pipeline]
    B --> C[Leaf mask + disease masks + severity]
    C --> D[109-feature extraction]
    C --> E[CNN inference path]
    D --> F[Traditional ML classifiers]
    F --> G[Exported model artifacts]
    E --> G
    G --> H[SolanaSense web app]
    H --> I[Diagnosis]
    H --> J[Confidence + metrics]
    H --> K[Before/after and pipeline views]
    H --> L[Recommendations and root-cause explanation]
    L --> M[Future true root-linkage engine]
```

## 1. Image analysis layer

This layer lives mainly under `src/plantdisease/data/preprocess/` and produces the structured visual evidence used downstream.

### Responsibilities

- isolate the leaf from background,
- standardize image size,
- reduce shadow artefacts,
- segment visible disease regions,
- compute severity-related statistics,
- generate masks and overlays for explanation.

## 2. Feature engineering layer

The current system extracts a **109-dimensional feature vector** from the preprocessed output.

That feature vector includes:

- disease-region Gabor texture,
- leaf-region Gabor texture,
- disease-region colour statistics,
- leaf-region colour statistics,
- severity ratios,
- lesion morphology.

This makes the classical ML branch interpretable and app-friendly.

## 3. Modeling layer

The repository supports two modeling families.

### CNN pathway

The CNN branch supports transfer learning with models such as:

- MobileNetV3-Small,
- MobileNetV3-Large,
- EfficientNet-B0.

### Traditional ML pathway

The classical branch supports:

- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost.

## 4. Export and deployment layer

The updated repo now has a clearer export story.

The evaluation/export workflow writes model artifacts into `models/exports/`, including:

- exported classifier files,
- `class_names.json`,
- `feature_columns.json`.

That makes it possible for the application layer to load a trained model without retraining inside the UI.

## 5. Application layer

The `webapp/` directory introduces a real user-facing layer.

### Current application components

- `webapp/app/main.py` for the landing page,
- `webapp/app/pages/1_diagnose.py` for diagnosis,
- additional pages for glossary and references,
- static assets such as branding and background images.

### Current app behavior

The app currently acts as a **leaf-diagnosis interface** built on exported model artifacts. It performs:

- upload or camera capture,
- inference,
- pipeline visualization,
- confidence display,
- disease explanation,
- recommendations,
- root-cause reasoning text.

## Important architectural note

The **root-cause explanations in the app are not root-image predictions**. They are a knowledge-base style explanation layer triggered by the leaf classification result.

That distinction matters for accuracy and documentation honesty.

## Why this architecture is strong

The codebase now has a better separation between:

- research modules,
- training/evaluation scripts,
- exported artifacts,
- user interface logic.

That makes future expansion much easier than if everything were embedded in a single notebook or script.
