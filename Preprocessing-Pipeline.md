
## Why preprocessing matters

Preprocessing is central to the Plant App because plant images are rarely clean in real settings. Lighting, background clutter, shadows, and noise can reduce model quality. The project addresses this with a structured preprocessing pipeline before classification.

## Core purpose

The preprocessing pipeline is designed to:

- isolate the leaf,
- reduce visual distractions,
- standardize the image,
- segment diseased regions,
- quantify severity,
- produce cleaner inputs for downstream models.

## Implemented stages

### 1. Background removal

The repository uses **rembg / U2-Net**-based background removal to isolate the leaf and create an RGBA output with a leaf mask.

### 2. Resize and standardization

Images are resized to a controlled resolution so that downstream models receive consistent spatial input.

### 3. Shadow removal

HSV-based thresholds are used to identify and correct shadowed regions on the leaf surface.

### 4. Disease segmentation

HSV colour ranges are used to identify visible diseased regions such as:

- yellow chlorosis,
- brown necrosis,
- darker damaged regions.

### 5. Severity estimation

The system estimates severity by comparing diseased pixels against the total leaf region.

### 6. Normalization

The final image representation is standardized for model consumption.

## Why this matters for the app

This preprocessing pipeline does more than “clean” an image. It gives the app structured evidence that can later support explainability:

- where the disease is,
- how much of the leaf is affected,
- whether the symptom distribution is localized or broad,
- whether the damage may suggest deeper systemic stress.

## App relevance

For a root-linked diagnostic app, preprocessing is important because weak image quality can distort symptom interpretation. If the leaf mask is wrong, if shadows are misread as disease, or if colour distortion is left uncorrected, then any attempt to infer a root problem becomes less trustworthy.

## Outputs that matter

The preprocessing layer can feed the app with:

- cleaned image,
- disease overlay,
- severity percentage,
- yellow and brown pixel statistics,
- intermediate visualizations for user explanation.

## Practical benefit

This makes the project more explainable than a black-box classifier because the user can potentially see how the app arrived at its result.
