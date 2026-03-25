## Overview

Plant App can be understood as two connected architectural layers:

1. the **implemented leaf-analysis pipeline**,
2. the **future app and linkage layer**.

The first already exists in the repository. The second is the project’s next major direction.

## High-level architecture

```mermaid
flowchart TD
    A[Leaf image] --> B[Preprocessing pipeline]
    B --> C[Disease masks and severity]
    C --> D[CNN pathway]
    C --> E[55-feature extraction]
    E --> F[Traditional ML pathway]
    D --> G[Leaf disease prediction]
    F --> G
    G --> H[Confidence-aware summary]
    H --> I[Future linkage engine]
    I --> J[Possible root-linked guidance]
    J --> K[User-facing explanation]
```

## Implemented architecture

### 1. Data layer

The repository includes modules for:

- ingestion,
- dataset splitting,
- preprocessing,
- feature generation.

### 2. Preprocessing layer

This is one of the strongest parts of the current system. It handles:

- rembg/U2-Net background removal,
- resize standardization,
- HSV shadow correction,
- HSV disease segmentation,
- severity estimation.

### 3. Feature engineering layer

The pipeline converts segmented disease evidence into a **55-dimensional feature vector** composed of:

- Gabor texture features,
- CIELAB colour statistics,
- severity ratios,
- morphology descriptors.

### 4. Modeling layer

The repository currently supports two modeling families.

#### CNN family

- MobileNetV3-Small,
- MobileNetV3-Large,
- EfficientNet-B0.

#### Traditional ML family

- Random Forest,
- SVM,
- Logistic Regression,
- KNN,
- XGBoost,
- CatBoost.

### 5. CLI and testing layer

The codebase includes scripts for:

- demo preprocessing,
- feature extraction,
- CNN training,
- Random Forest training,
- model evaluation,
- test execution.

## Important implementation note

The repository’s classical-ML layer is broader than a single Random Forest path. However, some CLI support is still more specialized than the overall README summary, so the project should be treated as an **evolving but modular research codebase**.

## Future app architecture

To become a full product, the project will likely add:

- an inference service or API layer,
- a mobile/web UI,
- result formatting and explanation logic,
- a root-linkage module,
- user feedback and retraining loops.

## Why the current architecture is strong

The main strength of the repository is modularity. Preprocessing, feature extraction, model training, and evaluation are already separated, which makes it easier to attach a future application layer without rebuilding everything.
