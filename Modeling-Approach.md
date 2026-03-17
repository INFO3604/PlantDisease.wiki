# Modeling Approach

## Overview

The current repository uses two major modeling strategies:

- **CNN baselines** for deep learning-based image classification
- **Random Forest ensemble modeling** for feature-engineered classification

This dual approach is useful because it balances representation learning with interpretability and benchmarking.

## CNN baseline

The CNN pathway uses transfer learning with pretrained backbones such as:

- MobileNetV3-Small,
- MobileNetV3-Large,
- EfficientNet-B0.

### Why CNNs matter here

CNNs are well suited for image classification because they learn hierarchical visual features directly from the data. For plant images, this means they can learn patterns related to:

- texture,
- lesion shapes,
- colour transitions,
- regional damage,
- structural visual cues.

### Project strengths in the CNN design

The repository’s CNN approach includes:

- transfer learning,
- a custom classifier head,
- top-k predictions,
- uncertainty thresholding,
- TorchScript export,
- ONNX export,
- checkpoint support.

These features make the CNN models more practical for real application use.

## Random Forest ensemble

The classical ML pathway now uses a **Random Forest ensemble** rather than XGBoost.

This model learns from the project’s engineered **55-feature vector**, which combines:

- Gabor texture measurements,
- CIELAB colour statistics,
- severity ratios,
- lesion morphology features.

### Why Random Forest matters here

This backend is valuable because it:

- provides a strong non-deep-learning comparison,
- works naturally with structured feature vectors,
- supports interpretable feature importance,
- trains quickly,
- gives the project a more explainable baseline.

### Why feature-engineered modeling is important

A feature-engineered model is especially useful in this project because the final app is expected to move beyond plain classification. Structured features are easier to connect to:

- disease explanations,
- expert heuristics,
- leaf-to-root linkage rules,
- future diagnostic evidence summaries.

## Why both backends are useful

A serious project benefits from more than one modeling route. Using both CNN and Random Forest supports:

- benchmarking,
- error comparison,
- robustness analysis,
- design justification,
- future ensemble thinking.

## Role in the future app

In the completed Plant App, the classifier output should not be the final answer. Instead, model outputs should feed a diagnostic reasoning layer that combines:

- disease class,
- confidence,
- severity,
- feature evidence,
- crop context,
- root-linkage rules or probabilities.

## Future model expansion

The project could later expand to:

- multitask learning,
- multimodal models using leaf and root images,
- hierarchical classifiers,
- symptom explanation models,
- temporal monitoring across repeated scans.

## Design principle

The modeling approach should remain scientifically honest:

- classification outputs are evidence,
- severity is evidence,
- extracted features are evidence,
- linkage is an inference layer,
- the app should expose uncertainty rather than overclaim certainty.
