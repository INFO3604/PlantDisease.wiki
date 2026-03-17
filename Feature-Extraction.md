
## Overview

Feature extraction is now a central part of the Plant App pipeline.

Instead of relying only on end-to-end deep learning, the repository also builds a structured **55-feature vector** from each processed image. This turns segmented disease regions into measurable descriptors that can be used for classical machine learning, interpretation, debugging, and future diagnostic reasoning.

## Why feature extraction matters

Feature extraction is important because it gives the system a more explicit description of disease expression. Rather than only learning patterns implicitly, the app can measure:

- lesion texture,
- lesion colour distribution,
- disease coverage ratios,
- lesion count and size,
- overall shape and spread of diseased regions.

This is especially valuable for a future root-linkage system, because interpretable features are easier to connect to expert rules and biological hypotheses.

## The 55-feature vector

The current repository organizes the feature vector into four groups.

### 1. Gabor texture features

These features measure the textural response of diseased tissue using a bank of Gabor filters with multiple orientations and frequencies.

They help describe patterns such as:

- roughness,
- streaking,
- directional texture,
- lesion surface variation.

### 2. CIELAB colour features

These features summarize disease-region colour in **L\***, **a\***, and **b\*** channels using means and standard deviations.

This is useful because disease progression often changes colour in meaningful ways, such as:

- yellow chlorosis,
- brown necrosis,
- darker damaged tissue,
- broader brightness shifts.

### 3. Severity ratios

These ratios quantify how much of the leaf is affected by visible symptoms.

The current feature set includes ratios for:

- overall disease,
- yellow regions,
- brown regions.

These help bridge segmentation output and model input.

### 4. Morphological lesion features

These features describe the structure of diseased regions using connected components and shape statistics.

They include ideas such as:

- lesion count,
- total disease area,
- average lesion area,
- perimeter,
- circularity,
- eccentricity,
- solidity,
- extent.

These measurements help capture whether lesions are sparse, merged, circular, elongated, compact, or irregular.

## Where features come from in the pipeline

The feature extraction layer sits after preprocessing and segmentation.

```mermaid
flowchart LR
    A[Leaf image] --> B[Preprocessing pipeline]
    B --> C[Leaf mask + disease masks]
    C --> D[55-feature extraction]
    D --> E[Random Forest ensemble]
    D --> F[Feature inspection and analysis]
```

## Why this strengthens the app

The feature-extraction layer gives the project several advantages:

- a strong non-CNN baseline,
- improved interpretability,
- easier ablation and debugging,
- reusable inputs for future linkage rules,
- a path toward explainable outputs in the final app.

## Role in the future root-linkage system

In the long-term app, these features can support more than classification. They can become evidence for diagnostic reasoning such as:

- whether lesions are diffuse or concentrated,
- whether chlorosis dominates over necrosis,
- whether the damage pattern looks consistent with systemic stress,
- whether the user should inspect roots, drainage, or vascular symptoms next.

## Design principle

Feature extraction in this project should be treated as **structured evidence generation**. It does not replace biological diagnosis, but it gives the app measurable visual signals that can support more careful and explainable disease reasoning.
