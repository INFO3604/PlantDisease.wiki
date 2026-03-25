## Why preprocessing matters

Plant images are rarely clean in practice. Background clutter, lighting variation, and shadows can easily confuse a model. Plant App addresses that with a structured preprocessing pipeline that runs before downstream classification and feature extraction.

## Core purpose

The preprocessing layer is designed to:

- isolate the leaf,
- remove background contamination,
- reduce shadow-related false positives,
- segment visible disease regions,
- quantify disease severity,
- produce standardized inputs for later stages.

## Implemented pipeline stages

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
    J --> J5[Feature extraction inputs]
```

### 1. Background removal

The repository uses **rembg / U2-Net** to remove the background and produce an RGBA image whose alpha channel is used to define the leaf mask.

### 2. Resize and standardization

Images are resized with **Lanczos-4 interpolation** to a standard **300 × 300** representation while preserving the alpha channel.

### 3. Shadow removal

The pipeline uses HSV thresholds to detect shadows on the leaf surface. Shadow pixels are identified using low-value and low-saturation conditions and corrected using local neighbourhood statistics within the leaf region.

### 4. Disease segmentation

Disease segmentation uses HSV colour ranges to capture visible symptom types such as:

- yellow chlorosis,
- brown necrosis,
- reddish-brown tones,
- dark necrotic tissue.

Morphological cleanup is then applied to reduce noise and remove tiny artefacts.

### 5. Severity calculation

Severity is estimated as:

```text
severity_percent = diseased_pixels / total_leaf_pixels × 100
```

The pipeline also tracks yellow and brown symptom proportions separately.

### 6. Normalization

Final outputs are standardized for downstream model use.

## Why this matters for the app

This preprocessing stage does more than clean the image. It creates structured evidence that can support:

- disease overlays,
- severity reporting,
- feature extraction,
- future explanation logic,
- later root-linkage reasoning.

## Outputs that matter downstream

The preprocessing layer can provide:

- a cleaned leaf image,
- disease masks,
- shadow masks,
- severity percentages,
- overlay visualizations,
- symptom pixel statistics.

## Why it is especially important for linkage

A future root-linked app must be careful about false visual cues. If background clutter or shadows are misread as disease, then any higher-level inference becomes weaker. That makes preprocessing one of the most important trust layers in the entire project.
