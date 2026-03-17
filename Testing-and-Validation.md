
## Why validation matters

A plant disease app needs more than a training script. It needs evidence that its components behave consistently and can be trusted during development.

## Current validation strengths

The repository includes:

- preprocessing tests,
- CNN tests,
- Random Forest ensemble tests,
- data split tests,
- visual pipeline testing.

## What is currently covered

The documented test coverage includes:

- CNN initialization, forward pass, export, and training behavior,
- Random Forest training, prediction, evaluation, save/load, and feature importance,
- preprocessing filters and utilities,
- train/validation/test split validation.

## Visual pipeline validation

The repository also includes demo-style visual testing so the preprocessing and segmentation stages can be inspected qualitatively rather than only through metrics.

## Why this is important for the future app

A root-linked diagnostic app will need even stronger validation than a leaf classifier. Future testing should cover:

- linkage accuracy,
- uncertainty calibration,
- false root-link suggestions,
- crop-family generalization,
- user-facing explanation quality,
- robustness to poor image quality.

## Recommended future validation layers

### 1. Technical validation

- image quality checks,
- segmentation quality,
- inference latency,
- export integrity,
- app API testing.

### 2. ML validation

- classification metrics,
- per-class confusion matrices,
- calibration curves,
- ablation studies,
- external validation.

### 3. Diagnostic linkage validation

- expert-reviewed symptom mappings,
- rule quality testing,
- probability threshold tuning,
- multimodal consistency checks.

### 4. UX validation

- whether users understand the output,
- whether severity explanation is clear,
- whether guidance leads to better inspection decisions.

## Principle

The stronger the app’s diagnostic claims become, the stronger its testing and validation must become too.
