# Project Vision and Scope

## Vision

The vision of Plant App is to create a practical, explainable, and expandable disease-detection platform for **Solanaceae crops** that starts from visible **leaf evidence** and evolves toward stronger **whole-plant reasoning**, including possible links between leaf symptoms and root-zone disease.

## Big idea

The app is built around a simple but useful question:

> Can visible leaf symptoms be used not only to classify disease, but also to guide the user toward deeper inspection of possible root-related causes?

That question is what separates SolanaSense from a basic image classifier.

## Scope of the current repository

The current codebase already covers the main technical foundation required for that vision:

- preprocessing and leaf isolation,
- HSV-based disease segmentation,
- severity quantification,
- CNN-based classification,
- engineered feature extraction,
- six traditional ML classifiers,
- command-line training and evaluation workflows,
- test coverage for core modules.

## Current crop scope

The implemented repository is currently aligned around the Solanaceae subset represented in the code and dataset:

- pepper,
- potato,
- tomato.

The broader family framing remains important for the app concept, but the current implementation should be described honestly as a **pepper-potato-tomato Solanaceae pipeline**.

## Scope of the full Plant App concept

The complete app concept includes both the current system and its future diagnostic extensions.

### Implemented foundation

- plant image ingestion,
- leaf/background separation,
- shadow correction,
- disease-mask generation,
- severity estimation,
- CNN inference,
- feature-based ML inference,
- testing and reproducible workflows.

### Planned extension

- root-disease ontology for Solanaceae,
- symptom-to-root linkage logic,
- optional root image input,
- richer diagnostic explanations,
- crop-aware user guidance,
- mobile/web product layer.

## In-scope outputs

The project is intended to produce:

- disease class predictions,
- severity percentages,
- interpretable visual overlays,
- engineered feature evidence,
- confidence-aware diagnostic summaries,
- later-stage linkage guidance for follow-up inspection.

## Out of scope for now

The current repository does **not** yet implement a complete production root-disease engine. It also does **not** yet prove root disease directly from confirmed root imagery. That part is still a future application layer.

## Success criteria

A successful Plant App should eventually:

1. classify visible Solanaceae leaf disease reliably,
2. estimate severity clearly,
3. generate interpretable evidence,
4. guide users toward likely next inspection steps,
5. stay honest about uncertainty,
6. scale into deployable app workflows.

## Guiding principle

The project should always distinguish between:

- what is **observed** in the image,
- what is **measured** by the pipeline,
- what is **predicted** by a model,
- what is **inferred** about deeper plant conditions.
