## Why validation matters

A plant disease app needs more than a training script. It needs evidence that its components behave consistently and can be trusted during development.

## Current validation strengths

The repository includes:

- preprocessing tests,
- CNN tests,
- XGBoost tests,
- data split tests,
- visual pipeline testing.

## Unit test coverage

The current repository reports:

- 21 preprocessing tests,
- 17 CNN tests,
- 18 XGBoost tests,
- 3 data split tests,
- 61 total tests passing.

## Visual pipeline validation

The repository also includes a visual pipeline test across 28 images and 7 disease classes with successful segmentation results reported in the current documentation.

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
