## Goal

The user-facing Plant App workflow should stay simple, even though the underlying pipeline is technically detailed.

## Proposed user journey

### Step 1: Select crop

The user chooses the crop category supported by the app, currently aligned to the Solanaceae scope represented in the repository:

- pepper,
- potato,
- tomato.

### Step 2: Capture or upload leaf image

The user provides a clear image of a symptomatic leaf.

### Step 3: Preprocessing and quality control

The backend:

- isolates the leaf,
- removes background interference,
- corrects shadows,
- standardizes the image,
- checks whether the image is usable for analysis.

### Step 4: Disease analysis

The system computes:

- disease masks,
- severity percentages,
- interpretable engineered features,
- CNN prediction,
- traditional-ML prediction pathway,
- confidence-aware summary.

### Step 5: Diagnostic explanation

The app returns a user-facing result such as:

- likely disease class,
- severity level,
- confidence information,
- disease overlay,
- explanation text.

### Step 6: Future linkage reasoning

In later versions, a linkage layer can evaluate whether the observed pattern may suggest:

- a primarily foliar issue,
- broader systemic stress,
- a possible root-zone issue,
- a need for further inspection.

### Step 7: Optional future root confirmation

A later version of the app may allow:

- root image upload,
- structured root observations,
- environmental metadata,
- stronger multimodal confirmation.

## Example output format

| Output Type | Example |
| --- | --- |
| Leaf diagnosis | Early blight-like leaf pattern |
| Severity | 18.6% affected area |
| Confidence | Moderate to high |
| Explanation | Visible brown necrotic lesions with localized spread |
| Next step | Inspect lower leaves, stem progression, and root-zone condition |

## Internal processing flow

```mermaid
flowchart LR
    A[Leaf image] --> B[Preprocessing]
    B --> C[Segmentation]
    C --> D[Severity]
    C --> E[Feature extraction]
    C --> F[CNN inference]
    E --> G[Traditional ML inference]
    D --> H[Diagnostic summary]
    F --> H
    G --> H
    H --> I[Future linkage reasoning]
    I --> J[User guidance]
```

## Design priorities

The workflow should always be:

- fast,
- explainable,
- confidence-aware,
- crop-specific,
- honest about uncertainty.
