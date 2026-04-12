# Feature Extraction

## Overview

Feature extraction is now one of the most important parts of the repository.

The updated codebase extracts a **109-dimensional feature vector** from each preprocessed leaf image. This feature set supports all six traditional ML classifiers and also gives the app a much stronger explainability story.

## Why feature extraction matters

Feature extraction turns visible leaf symptoms into structured evidence.

Instead of relying only on hidden neural-network representations, the project explicitly measures:

- disease-region texture,
- whole-leaf texture,
- disease-region colour,
- whole-leaf colour,
- severity proportions,
- lesion geometry.

That makes the system easier to debug, compare, and explain.

## Feature groups

## 1. Disease-region Gabor texture

The first texture block is computed on the **disease mask region**.

These features help quantify:

- surface roughness,
- local structure,
- texture directionality,
- lesion consistency and fragmentation.

## 2. Leaf-region Gabor texture

The updated extractor also computes Gabor texture features across the **entire leaf region**, not just the lesions.

This is useful because some disease classes are not distinguished only by lesion texture. Whole-leaf texture can also help separate healthy from diseased plants and improve crop-level discrimination.

## 3. Disease-region colour statistics

The extractor computes disease-region statistics in **CIELAB and HSV**.

This helps the model represent:

- chlorosis,
- necrosis,
- dark lesion intensity,
- saturation and hue shifts,
- brightness variation across damaged tissue.

## 4. Leaf-region colour statistics

Whole-leaf colour statistics are also computed.

This adds broader context such as:

- overall leaf greenness,
- diffuse yellowing,
- brightness imbalance,
- systemic colour change beyond clearly segmented lesions.

## 5. Severity ratios

The ratio block quantifies:

- total disease ratio,
- yellow symptom ratio,
- brown symptom ratio.

These provide a compact measure of disease burden and symptom composition.

## 6. Morphology features

Morphological features are computed from connected components in the disease mask.

They describe:

- lesion count,
- total disease area,
- average lesion area,
- maximum lesion area,
- perimeter,
- circularity,
- eccentricity,
- solidity,
- extent.

## Full 109-feature breakdown

```mermaid
flowchart TD
    A[Preprocessed leaf image] --> B[Leaf mask]
    A --> C[Disease mask]
    C --> D[Disease Gabor texture]
    B --> E[Leaf Gabor texture]
    C --> F[Disease CIELAB and HSV stats]
    B --> G[Leaf CIELAB and HSV stats]
    C --> H[Severity ratios]
    C --> I[Morphology descriptors]
    D --> J[109-feature vector]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
```

## Feature extraction workflow

The repository includes a dataset-wide extraction script that writes features into `data/processed/features.csv`.

That file becomes the standard table for:

- traditional model training,
- classifier comparison,
- feature-importance analysis,
- export workflows.

## Why this matters for the app

Because the app is currently tied to exported classical model artifacts, feature extraction is not just a research convenience. It is a **deployment dependency**.

The deployed diagnostic page depends on the feature pipeline to produce the same ordered columns expected by the saved model.

## Role in future linkage work

This feature layer can later support higher-level reasoning such as:

- whether symptoms appear localized or diffuse,
- whether discoloration dominates over tissue collapse,
- whether the pattern looks foliar-only or more systemic,
- whether the user should inspect drainage, roots, or nutrient stress next.

## Design principle

Feature extraction in Plant App should be treated as **structured symptom evidence generation**. It is one of the main reasons the project can move toward explainable diagnosis rather than black-box classification alone.
