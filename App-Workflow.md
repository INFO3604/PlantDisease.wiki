# App Workflow

## Goal

The Plant App workflow should be simple for the user while remaining technically rigorous underneath.

## Proposed user journey

### Step 1: Select crop

The user chooses the Solanaceae crop type, such as tomato, potato, pepper, or eggplant.

### Step 2: Capture or upload leaf image

The user provides a clear image of the symptomatic leaf.

### Step 3: Preprocessing and quality control

The system:

- isolates the leaf,
- removes background noise,
- corrects shadows,
- standardizes the image,
- checks whether the image is usable.

### Step 4: Disease analysis

The app computes:

- segmented disease regions,
- severity percentage,
- extracted visual features,
- leaf disease prediction,
- confidence estimate.

### Step 5: Linkage reasoning

The future linkage layer evaluates whether the visible pattern may indicate:

- foliar-only disease,
- systemic stress,
- possible root-zone disease,
- need for root inspection.

### Step 6: Results page

The user receives:

- predicted class,
- confidence,
- severity score,
- disease overlay image,
- explanation text,
- possible root-linked warning if relevant,
- next-step inspection advice.

### Step 7: Optional root confirmation

A future version may allow the user to upload a root image or root observation details for stronger confirmation.

## Example output format

| Output Type | Example |
| --- | --- |
| Leaf diagnosis | Early blight-like foliar pattern |
| Severity | 18.6% affected area |
| Confidence | Moderate |
| Root linkage | Possible root-zone stress association |
| Suggested action | Inspect roots for discoloration, soft decay, and drainage issues |

## Internal processing flow

```mermaid
flowchart LR
    A[Leaf image] --> B[Preprocessing]
    B --> C[Segmentation]
    C --> D[Severity]
    C --> E[Feature extraction]
    C --> F[Classification]
    E --> F
    D --> G[Diagnostic summary]
    F --> G
    G --> H[Root-linkage reasoning]
    H --> I[User-facing explanation]
```

## Design priorities

The workflow should be:

- fast,
- explainable,
- confidence-aware,
- crop-specific,
- honest about uncertainty.
