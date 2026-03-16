## Overview

The Plant App uses two major modeling strategies in the current repository:

- **CNN baselines** for deep learning-based image classification
- **XGBoost baselines** for feature-engineered classification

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
- custom classifier head,
- top-k predictions,
- uncertainty thresholding,
- TorchScript export,
- ONNX export,
- checkpoint support.

These features make the models more practical for real application use.

## XGBoost baseline

The XGBoost baseline uses hand-crafted image features including:

- HSV histograms,
- LBP features,
- GLCM features.

### Why XGBoost matters here

This baseline is valuable because it:

- provides a non-deep-learning comparison,
- can train efficiently,
- offers interpretable feature importance,
- helps verify whether performance comes from the preprocessing and features rather than only from heavy deep learning.

## Why both baselines are useful

A serious project benefits from more than one modeling route. Using both CNN and XGBoost supports:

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
- linkage is an inference layer,
- the app should expose uncertainty rather than overclaim certainty.
