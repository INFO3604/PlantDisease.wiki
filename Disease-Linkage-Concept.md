# Disease Linkage Concept

## Main idea

The defining idea behind the Plant App is the linkage between **leaf symptoms** and **root disease conditions**.

In many real cases, a grower notices the leaf first. The leaf may show:

- chlorosis,
- necrosis,
- spot development,
- curl or wilt,
- reduced vigor,
- uneven coloration, or
- generalized stress.

However, the actual cause may exist in the roots, the vascular system, the soil environment, or a combination of these.

## What linkage means in this project

In this project, “linkage” does **not** mean the app will invent unseen root disease labels without evidence. It means the app is designed to infer structured possibilities from the leaf and guide the user toward deeper inspection.

The linkage layer is expected to answer questions like:

- Does this leaf symptom pattern match stress signatures often associated with root disease?
- Is the pattern more likely foliar-only, systemic, or root-originating?
- What root conditions should the user inspect next?
- How certain is the system about that connection?

## Diagnostic reasoning layers

The future linkage system can be designed in layers.

### Layer 1: visible leaf evidence

This includes:

- segmented disease areas,
- colour changes,
- lesion distribution,
- severity percentage,
- class probabilities, and
- confidence thresholds.

### Layer 2: contextual interpretation

This includes:

- crop type,
- symptom spread,
- possible environmental metadata,
- recurrence pattern,
- disease history, and
- user-supplied notes.

### Layer 3: root-disease hypothesis generation

This layer would produce outputs such as:

- likely root stress,
- possible root rot or damage,
- probable vascular involvement,
- inspect soil moisture/drainage,
- inspect root discoloration,
- inspect root texture and decay,
- collect root image for confirmation.

## Example of the logic

A simplified reasoning chain could look like this:

1. The leaf image is preprocessed.
2. Diseased regions are segmented.
3. Severity is estimated.
4. The classifier predicts a likely leaf disease or stress class.
5. A linkage module checks whether that visible pattern is commonly associated with root-related causes.
6. The app returns both a classification result and a structured inspection recommendation.

## Important honesty point

The current repository already implements the image-processing and classification foundation. The actual **root-linkage reasoning engine** should be treated as the **next-stage system design**, not as a finished production capability.

## Future linkage strategies

The project can evolve toward several linkage methods:

- **Rule-based linkage**: handcrafted symptom-to-root mappings
- **Probabilistic linkage**: weighted associations with uncertainty
- **Multimodal linkage**: leaf image + root image + metadata
- **Hierarchical classification**: foliar class first, root-origin hypothesis second
- **Graph-based disease ontology**: symptom nodes linked to disease and organ-level effects

## Why this page matters

This page defines what makes the Plant App different from a standard leaf classifier. The project’s real value is in building a bridge from **surface symptom recognition** to **deeper plant-health reasoning**.
