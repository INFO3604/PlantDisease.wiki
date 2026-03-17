## Vision

The vision of the Plant App is to create a practical, explainable, and scalable disease detection platform for **Solanaceae crops** that can infer plant health from visible symptoms and eventually connect **leaf-level evidence** to **likely root-level disease states**.

The final product is intended to support:

- early disease awareness,
- more informed field inspection,
- student and research use,
- greenhouse or small-farm monitoring,
- mobile-assisted diagnosis, and
- structured disease severity reporting.

## Big idea

Many plant diagnosis tools stop at image classification. This project goes further by asking a more useful agricultural question:

> Can visible symptoms on the leaf help us identify diseases or stress conditions that originate in the roots or root zone?

That question shapes the app’s direction.

## What the app is solving

Traditional diagnosis often depends on expert inspection, repeated observation, or destructive checking of the roots. This is slow, sometimes expensive, and not always feasible for non-experts. The Plant App aims to reduce that gap by using machine learning and symptom linkage logic.

## Scope of the current repository

The current repository covers the computational foundation needed for the app:

- leaf image preprocessing,
- disease region segmentation,
- disease severity quantification,
- CNN classification baselines,
- Random Forest ensemble classification,
- feature extraction,
- train/validation/test splitting,
- evaluation scripts, and
- test coverage for core components.

## Scope of the full Plant App concept

The full application scope includes both the **implemented system** and the **planned diagnostic extension**.

### Implemented foundation

- Plant image ingestion
- Background removal
- Shadow correction
- Disease colour segmentation
- Severity percentage estimation
- Leaf disease classification
- Feature-based evidence generation
- Model evaluation and testing

### Planned extension

- Root disease ontology for Solanaceae crops
- Cross-symptom mapping between leaves and roots
- Probabilistic linkage engine
- Multi-image diagnosis using leaf + root inputs
- User-facing mobile or web interface
- Actionable recommendations and inspection prompts

## In-scope crop family

The project is limited to the **Solanaceae family**, which gives the app a focused agricultural domain and reduces unnecessary class confusion. This narrower scope supports stronger data consistency, clearer symptom mapping, and more meaningful disease reasoning.

## In-scope technical outputs

The project is designed to generate:

- disease class predictions,
- severity estimates,
- confidence-aware outputs,
- interpretable preprocessing results,
- engineered feature evidence,
- future root-disease likelihood suggestions,
- exportable models, and
- reproducible pipelines for experimentation.

## Out of scope for now

The current system does **not** yet claim to fully diagnose root disease directly from confirmed root imagery in production. It also does not yet provide a medically precise agronomic recommendation engine. Those are future stages of the project.

## Success criteria

A successful Plant App should eventually:

1. detect visible leaf disease reliably,
2. estimate damage severity clearly,
3. connect symptoms to possible root causes when appropriate,
4. remain understandable to non-experts,
5. scale to deployment formats such as TorchScript or ONNX,
6. be testable and reproducible, and
7. remain focused on the biology and disease patterns of Solanaceae crops.
