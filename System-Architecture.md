## Overview

The Plant App architecture can be understood as two connected layers:

1. **Current implemented ML pipeline**
2. **Future application and disease-linkage layer**

The first already exists in the repository. The second is the direction that turns the codebase into a full plant diagnosis app.

## High-level architecture

```mermaid
flowchart TD
    A[User captures leaf image] --> B[Image preprocessing pipeline]
    B --> C[Disease segmentation and severity estimation]
    C --> D[Feature path 1: CNN classifier]
    C --> E[Feature path 2: XGBoost classifier]
    D --> F[Leaf disease prediction]
    E --> F
    F --> G[Confidence-aware result]
    G --> H[Future linkage engine]
    H --> I[Possible root-disease hypothesis]
    I --> J[User guidance and next inspection step]
```

## Implemented architecture

### 1. Data layer

The repository includes modules for:

- dataset download,
- ingestion,
- preprocessing,
- feature extraction, and
- train/validation/test splits.

### 2. Preprocessing layer

This is one of the strongest parts of the current system. It handles:

- background removal,
- resizing and standardization,
- shadow correction,
- disease segmentation,
- severity quantification,
- augmentation support.

### 3. Modeling layer

Two baseline families are included:

- **CNN models** for deep feature learning
- **XGBoost models** for engineered feature classification

### 4. Evaluation and testing layer

The repository includes evaluation logic, CLI scripts, and test suites for preprocessing, models, and dataset splitting.

## Future app architecture

The complete Plant App should include additional layers.

### Root linkage engine

This layer would consume:

- predicted leaf class,
- severity score,
- confidence score,
- crop identity,
- optional environmental metadata,
- optional root imagery.

It would output:

- likely root-origin hypothesis,
- ranked possibilities,
- uncertainty level,
- user inspection prompts.

### User interface layer

A mobile or web app would likely provide:

- image upload,
- crop selection,
- results page,
- explanation panel,
- severity visualisation,
- suspected root-link indicators,
- care or inspection guidance.

### Storage and feedback layer

A future deployment version may also need:

- scan history,
- user feedback capture,
- retraining dataset curation,
- error analysis logs,
- annotation workflow.

## Deployment thinking

The codebase already supports export formats useful for deployment, including:

- TorchScript,
- ONNX,
- confidence-aware prediction outputs.

That means the repository is not just an experiment; it is already structured with deployment in mind.

## Architectural strength

The biggest architectural strength is that the project is already modular. That modularity makes it easier to attach the future app layer without rewriting the whole repository.
