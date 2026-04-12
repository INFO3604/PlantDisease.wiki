# App Workflow

## Goal

The user workflow should stay simple, even though the underlying system is technically rich.

The updated repo already contains a concrete app flow through the SolanaSense Streamlit interface.

## Current user journey

### Step 1: Open the app

The user lands on the SolanaSense home page and can move to the diagnosis screen.

### Step 2: Provide an image

The user can either:

- upload a leaf image, or
- capture one through the camera interface.

### Step 3: Run diagnosis

When the user clicks **Analyse Leaf**, the app:

- converts the input into the expected image format,
- runs the preprocessing pipeline,
- extracts the 109 engineered features,
- aligns them to the saved feature column order,
- runs the exported SVM model.

### Step 4: View prediction output

The app returns:

- the predicted class,
- top predictions and confidence values,
- severity-based health score,
- disease metrics,
- explanation text.

### Step 5: Inspect visual evidence

The user can optionally inspect:

- the before/after comparison,
- pipeline-stage images,
- disease overlays,
- leaf and disease masks.

### Step 6: Read recommendations and root-cause explanation

The current app also provides:

- recommended actions,
- disease description,
- possible root or systemic causes.

Again, these root-cause outputs are explanatory guidance tied to the leaf result, not a separate root-image detector.

## Current internal workflow

```mermaid
flowchart TD
    A[Upload or capture leaf image] --> B[Convert to BGR array]
    B --> C[Preprocessing pipeline]
    C --> D[Leaf mask + disease masks + severity]
    D --> E[109-feature extraction]
    E --> F[Feature column alignment]
    F --> G[Exported SVM inference]
    G --> H[Top predictions]
    G --> I[Confidence]
    D --> J[Metrics and overlays]
    H --> K[Diagnosis tab]
    I --> K
    J --> L[Metrics tab]
    J --> M[Before/after tab]
    J --> N[Pipeline tab]
    K --> O[Explanation tab]
    K --> P[Root-cause tab]
    K --> Q[Recommendations tab]
```

## Why this workflow is useful

The current flow is strong because it combines:

- automated analysis,
- visible evidence,
- interpretable features,
- user-readable explanations.

That makes the app much more usable than a plain label-only classifier.

## Future workflow expansion

A later version could extend the current flow with:

- root image upload,
- environmental metadata such as watering or drainage,
- scan history,
- follow-up inspection prompts,
- multimodal confirmation.

## Design priority

The workflow should remain:

- clear,
- visually explainable,
- confidence-aware,
- explicit about what is observed and what is inferred.
