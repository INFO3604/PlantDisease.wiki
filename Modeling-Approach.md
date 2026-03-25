## Overview

The current repository uses two major modeling strategies:

- **CNN-based image classification**,
- **traditional ML classification on engineered features**.

This dual approach is valuable because it combines strong image-learning performance with a more interpretable structured-feature pathway.

## CNN pathway

The CNN side of the project uses transfer learning with pretrained backbones such as:

- MobileNetV3-Small,
- MobileNetV3-Large,
- EfficientNet-B0.

### Why the CNN path matters

CNNs are good at learning hierarchical visual features directly from images. In this project, that helps the system capture:

- lesion texture,
- colour transitions,
- disease shape patterns,
- broader visual context.

### Practical strengths of the CNN implementation

The repository’s CNN approach includes:

- pretrained ImageNet backbones,
- a custom classifier head,
- configurable augmentation,
- scheduler options,
- checkpointing,
- TorchScript and ONNX export.

## Traditional ML pathway

The classical-ML side of the project is broader than a single baseline. The repository documents **six traditional classifiers** trained on the 55-feature vector:

- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost.

## Why this matters

This is important because it gives the project:

- benchmark diversity,
- better comparison between model families,
- more interpretable experiments,
- feature-importance opportunities,
- a stronger basis for future explainable outputs.

## Current documented performance story

The README presents the CNN as the strongest overall path and identifies **XGBoost** as the best documented traditional baseline. That means the traditional-ML branch should be described as a **six-model comparison framework**, not only as a Random Forest pipeline.

## Role of Random Forest

Random Forest still matters in the project because:

- it has a dedicated training CLI,
- it works naturally with the 55-feature vector,
- it supports interpretable feature importance,
- it gives a practical structured-feature baseline.

## Why engineered features are useful

A feature-based pathway is particularly valuable for Plant App because the final system is expected to move beyond pure classification. Structured features are easier to connect to:

- expert heuristics,
- disease explanations,
- rule-based reasoning,
- future leaf-to-root linkage logic.

## Why both backends should be kept

A serious diagnosis project benefits from more than one modeling route. The CNN path gives strong representation learning, while the traditional path provides:

- interpretability,
- comparison,
- faster debugging,
- feature-level inspection.

## Role in the future app

In the completed Plant App, the model output should not be the final answer. It should feed a higher diagnostic layer that combines:

- predicted class,
- confidence,
- severity,
- feature evidence,
- crop context,
- later root-linkage rules or probabilities.

## Design principle

The modeling layer should always remain scientifically honest:

- classification is evidence,
- severity is evidence,
- engineered features are evidence,
- linkage is a later inference layer,
- uncertainty should be exposed rather than hidden.
