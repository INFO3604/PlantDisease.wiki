## Main idea

The defining idea behind Plant App is the relationship between **visible leaf symptoms** and **possible deeper plant problems**, including conditions that may originate in the roots or root zone.

## What linkage means in this project

In this project, “linkage” does **not** mean the system should guess unseen root diseases with false certainty. It means the app is being designed to use leaf evidence as a structured signal that can help guide deeper inspection.

A future linkage layer should help answer questions such as:

- Does this leaf pattern look local or systemic?
- Could the visible symptoms be consistent with root-zone stress?
- What should the user inspect next?
- How confident is the system in that suggestion?

## Why linkage matters

In practice, the leaf is often the first place the grower notices something wrong. The leaf may show:

- chlorosis,
- necrosis,
- spotting,
- reduced vigor,
- generalized stress,
- spread patterns that suggest a deeper issue.

The app’s long-term value is in turning that visible evidence into a more useful diagnostic workflow.

## Three-layer reasoning model

### Layer 1: direct visual evidence

This includes what the current repository already measures:

- disease masks,
- yellow and brown symptom regions,
- severity percentage,
- class probabilities,
- engineered feature values.

### Layer 2: contextual interpretation

A future app can add:

- crop type,
- symptom spread history,
- watering/drainage notes,
- recurrence pattern,
- user observations.

### Layer 3: root-linked hypothesis generation

A later linkage engine could output:

- likely foliar-only issue,
- possible systemic stress,
- possible root-origin issue,
- ranked follow-up inspections,
- uncertainty-aware guidance.

## Important honesty point

The current repository already implements the **leaf-analysis foundation**. The actual **leaf-to-root linkage engine** should still be documented as a planned extension, not as a finished production capability.

## Why engineered features help linkage

The 55-feature vector gives the project a strong basis for future linkage work because structured features are easier to connect to:

- plant pathology reasoning,
- expert heuristics,
- rules about symptom spread,
- explainable diagnostic summaries.

## Strategic value

This page captures what makes Plant App more ambitious than a standard leaf classifier. The goal is not only to say what a leaf looks like. The goal is to use that evidence to support more intelligent **whole-plant inspection decisions**.
