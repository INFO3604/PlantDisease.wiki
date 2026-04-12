# Preprocessing Pipeline

## Why preprocessing matters

Plant images are rarely clean in practice. Background clutter, shadows, lighting variation, and noisy lesion boundaries can all weaken downstream inference. Plant App addresses that with a structured preprocessing pipeline that runs before feature extraction and classification.

## Core purpose

The preprocessing layer is designed to:

- isolate the leaf,
- remove background contamination,
- reduce shadow-related false positives,
- segment visible disease regions,
- quantify disease severity,
- produce standardized inputs for later stages.

## Pipeline flow diagram

```mermaid
flowchart TD
    A[Input leaf image] --> B[Background removal<br/>rembg / U2-Net]
    B --> C[RGBA output and leaf mask]
    C --> D[Resize and standardization<br/>300 x 300, Lanczos-4]
    D --> E[Shadow detection and correction<br/>HSV low-value / low-saturation rules]
    E --> F[Disease segmentation<br/>yellow chlorosis, brown necrosis, dark lesions]
    F --> G[Morphological cleanup]
    G --> H[Severity calculation<br/>diseased pixels / total leaf pixels x 100]
    H --> I[Normalization]
    I --> J[Outputs for downstream stages]

    J --> J1[Cleaned leaf image]
    J --> J2[Disease mask and overlay]
    J --> J3[Shadow mask]
    J --> J4[Severity statistics]
    J --> J5[109-feature extraction inputs]
    J --> J6[Web app visualisation inputs]
```

## Implemented pipeline stages

### 1. Background removal

The repository uses **rembg / U2-Net** to remove the background and produce an RGBA image whose alpha channel is used to define the leaf mask.

### 2. Resize and standardization

Images are resized with **Lanczos-4 interpolation** to a standard **300 × 300** representation while preserving the alpha channel.

### 3. Shadow removal

The pipeline uses HSV thresholds to detect shadows on the leaf surface. Shadow pixels are identified using low-value and low-saturation conditions and corrected within the leaf region.

### 4. Disease segmentation

Disease segmentation uses HSV colour ranges to capture visible symptom types such as:

- yellow chlorosis,
- brown necrosis,
- reddish-brown tones,
- dark necrotic tissue.

Morphological cleanup is then applied to reduce noise and remove small artefacts.

### 5. Severity calculation

Severity is estimated as:

```text
severity_percent = diseased_pixels / total_leaf_pixels × 100
```

The pipeline also tracks yellow and brown symptom proportions separately.

### 6. Normalization and downstream packaging

The final outputs are standardized for downstream use in:

- the feature extractor,
- CNN workflows,
- disease overlays,
- the SolanaSense web app.

## Why this matters for the app

This preprocessing stage does more than clean the image. It creates structured evidence that supports:

- disease overlays,
- severity reporting,
- 109-feature extraction,
- confidence-aware explanation,
- before/after views in the app,
- future root-linkage reasoning.

## Outputs that matter downstream

The preprocessing layer can provide:

- a cleaned leaf image,
- leaf masks,
- disease masks,
- shadow-corrected images,
- severity percentages,
- overlay visualizations,
- symptom pixel statistics.

## Why it is especially important for linkage

A future leaf-to-root assistant must avoid treating shadows or background clutter as disease evidence. If the first visual layer is unreliable, every higher-level explanation becomes weaker. That is why preprocessing is one of the project’s core trust layers.
