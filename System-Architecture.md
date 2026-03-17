# System Architecture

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
    C --> E[Feature path 2: 55-feature extraction]
    E --> F[Random Forest ensemble]
    D --> G[Leaf disease prediction]
    F --> G
    G --> H[Confidence-aware result]
    H --> I[Future linkage engine]
    I --> J[Possible root-disease hypothesis]
    J --> K[User guidance and next inspection step]
```

## Implemented architecture

### 1. Data layer

The repository includes modules for:

- ingestion,
- preprocessing,
- feature extraction,
- train/validation/test splits.

### 2. Preprocessing layer

This is one of the strongest parts of the current system. It handles:

- background removal,
- resizing and standardization,
- shadow correction,
- disease segmentation,
- severity quantification.

### 3. Feature engineering layer

The repository now includes an explicit feature engineering stage between segmentation and classical ML prediction.

This layer converts visual disease evidence into:

- texture features,
- colour statistics,
- severity ratios,
- morphology descriptors.

### 4. Modeling layer

Two backend families are included:

- **CNN models** for deep feature learning
- **Random Forest ensemble** for engineered-feature classification

### 5. Evaluation and testing layer

The repository includes evaluation logic, CLI scripts, and test suites for preprocessing, models, and dataset splitting.

## Future app architecture

The complete Plant App should include additional layers.

### Root linkage engine

This layer would consume:

- predicted leaf class,
- severity score,
- confidence score,
- feature evidence,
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
- severity visualization,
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

The codebase already supports deployment-oriented export features on the CNN side and practical CLI workflows on the feature-engineered side. That means the repository is not just an experiment; it is already structured with deployment in mind.

## Architectural strength

The biggest architectural strength is that the project is modular. That modularity makes it easier to attach the future app layer without rewriting the whole repository.
