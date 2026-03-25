## Why validation matters

A plant disease app needs more than a training notebook. It needs evidence that its components behave consistently and predictably while the project is still evolving.

## Current validation strengths

The repository includes automated coverage for:

- preprocessing,
- CNN models,
- Random Forest utilities,
- traditional classifiers,
- dataset splitting.

## What is currently covered

The documented test coverage includes:

- CNN initialization, forward pass, export, and training behaviour,
- Random Forest training, prediction, evaluation, save/load, and feature importance,
- synthetic checks for all six traditional classifiers,
- preprocessing filters and utility functions,
- train/validation/test split validation.

## Visual pipeline validation

The repository also supports demo-style visual checking through the single-image processing workflow. This is important because segmentation and overlay quality should be inspected qualitatively, not only through metrics.

## Why this matters for the future app

A root-linked diagnostic assistant will need even stronger validation than a leaf classifier. Later versions should add validation for:

- linkage accuracy,
- uncertainty calibration,
- false root-link suggestions,
- robustness to poor image quality,
- user understanding of explanations.

## Recommended future validation layers

### 1. Technical validation

- image quality checks,
- inference latency,
- export integrity,
- API/integration tests.

### 2. ML validation

- per-class metrics,
- confusion matrices,
- calibration curves,
- ablation studies,
- external validation.

### 3. Linkage validation

- expert-reviewed symptom-to-root mappings,
- rule quality checks,
- threshold tuning,
- consistency across crop classes.

### 4. UX validation

- whether users understand outputs,
- whether severity explanations are clear,
- whether inspection guidance is actionable.

## Principle

As the app’s diagnostic claims become stronger, its validation standards must become stronger too. The project should always earn its conclusions through measurable evidence.
