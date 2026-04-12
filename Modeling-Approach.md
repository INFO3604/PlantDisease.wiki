# Modeling Approach

## Overview

The repository uses a **dual modeling strategy**:

- **CNN-based image classification**,
- **traditional ML classification on engineered features**.

The updated codebase now makes the traditional branch more prominent because it is tightly connected to exported artifacts and the current web application.

## 1. CNN pathway

The CNN branch provides a strong deep-learning baseline.

### Supported backbones

- MobileNetV3-Small,
- MobileNetV3-Large,
- EfficientNet-B0.

### Why the CNN path matters

This branch is valuable because it:

- learns directly from image data,
- supports transfer learning,
- provides very strong classification performance,
- can be exported for deployment.

The CNN pathway remains an important benchmark and future deployment option.

## 2. Traditional ML pathway

The repository currently supports six classical classifiers:

- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost.

All six operate on the **109-feature vector** extracted from the preprocessing output.

## 3. Why the traditional branch matters so much now

The updated repo includes an evaluation/export workflow that trains all six traditional models, compares their accuracy, and saves the trained artifacts into `models/exports/`.

That means the classical branch is no longer just experimental. It is directly tied to deployment.

## 4. Current deployment choice in the app

The current SolanaSense diagnosis page loads an exported **SVM model artifact**.

That means the present web application is best described as:

- **leaf-image preprocessing**,
- **109-feature extraction**,
- **SVM inference**,
- **knowledge-layer explanation and recommendation rendering**.

This is an important update from the earlier wiki versions, which framed the repo mainly around Random Forest and did not document the app-facing SVM deployment clearly.

## 5. Why SVM makes sense here

An SVM on structured handcrafted features can be a good deployment choice because it offers:

- stable performance on smaller structured datasets,
- fast inference,
- lower deployment overhead than some heavier models,
- strong compatibility with feature-based explanation workflows.

## 6. Model comparison logic

The repository’s classifier-comparison workflow exists so the team can:

- benchmark multiple classical models,
- compare accuracy on the same feature table,
- export the most useful artifacts for application use.

This makes the project more rigorous than simply choosing one model early and never re-evaluating.

## 7. Interpretability vs performance

The modeling design reflects an important trade-off.

### CNN strengths

- very high image-classification performance,
- end-to-end learning,
- strong transfer-learning behavior.

### Traditional-ML strengths

- explicit feature pipeline,
- easier debugging,
- easier model export and artifact reuse,
- clearer connection between symptom evidence and prediction.

## 8. Project direction

The updated project is not locked into one model family. Instead, it keeps both:

- a **high-performance CNN benchmark**,
- a **structured, deployable, interpretable classical pipeline**.

That is a good architecture for a plant-diagnosis project that wants both accuracy and explainability.

## Summary

The modeling strategy should now be read as:

1. use preprocessing to standardize and segment the leaf,
2. derive either learned or engineered representations,
3. compare multiple classifiers,
4. export reusable inference artifacts,
5. serve predictions through the app layer.

At present, the **deployed app path is feature-based and SVM-driven**, while the broader repo still supports CNN and the full six-classifier benchmark suite.
