# Web App Interface

## Overview

The updated repository includes a real web application layer under `webapp/`.

The app is branded **SolanaSense** and is built with **Streamlit**. It provides a user-facing diagnostic experience on top of the preprocessing and model pipeline.

## Main entry points

The current app structure includes:

- `webapp/app/main.py` — landing page,
- `webapp/app/pages/1_diagnose.py` — diagnosis workflow,
- `webapp/app/pages/2_glossary.py` — glossary page,
- `webapp/app/pages/3_references.py` — references page,
- `webapp/app/static/` — visual assets.

## Landing page

The landing page presents SolanaSense as a plant-disease detection interface for Solanaceae crops.

It highlights:

- AI-powered detection,
- support for 10 disease classes,
- visual analysis,
- actionable insights.

## Diagnose page

The diagnose page is the most important application page.

### What it supports

- image upload,
- camera capture,
- optional scan animation,
- optional pipeline view,
- optional before/after comparison,
- tabbed results.

## Inference workflow inside the app

The current app workflow is:

```mermaid
flowchart LR
    A[User uploads leaf image] --> B[PreprocessingPipeline.run]
    B --> C[extract_features_from_pipeline_result]
    C --> D[Reorder features using feature_columns.json]
    D --> E[Load exported svm.pkl]
    E --> F[Prediction + probabilities]
    F --> G[Diagnosis interface]
```

## Current loaded artifacts

The diagnose page loads:

- `models/exports/svm.pkl`,
- `models/exports/class_names.json`,
- `models/exports/feature_columns.json`.

That means the web app currently deploys the **exported SVM classifier**.

## Result tabs

The diagnosis page can display:

- diagnosis,
- explanation,
- metrics,
- before/after comparison,
- preprocessing pipeline stages,
- root causes,
- recommendations.

## Root-cause section

The root-cause section is one of the most distinctive user-facing features in the app.

However, it must be documented carefully:

- it is **not** a direct root-image classifier,
- it is **not** proof of root disease,
- it is a **knowledge-based explanation layer** linked to the leaf diagnosis.

This is useful for users, but the docs should clearly distinguish explanation from direct root diagnosis.

## Current UI strengths

The current app already adds several product-like features:

- crop-aware disease labels,
- top-prediction confidence display,
- health score,
- severity percentages,
- disease overlays,
- explanation cards,
- recommendation cards,
- low-confidence warning banner.

## Why this page matters

Earlier versions of the wiki described the repository mostly as an ML project. The updated codebase now clearly includes a **front-end experience**, so the wiki should reflect that the repo has already crossed into **application territory**.
