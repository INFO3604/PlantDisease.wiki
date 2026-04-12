# Roadmap

## Phase 1: Implemented foundation

This phase is already well represented in the repository.

### Goals achieved

- modular preprocessing pipeline,
- disease segmentation,
- severity quantification,
- 109-feature extraction,
- CNN baselines,
- six traditional ML classifiers,
- model comparison and export workflow,
- Streamlit web app,
- explanations, metrics, and recommendation tabs.

## Phase 2: Stronger application integration

### Goals

- standardize artifact generation,
- simplify app startup,
- document deployment paths more clearly,
- align model-export and UI expectations,
- reduce friction between training and inference.

## Phase 3: Better explainability

### Goals

- surface feature-level explanations,
- expose classifier confidence more clearly,
- connect disease masks to text explanations,
- improve low-confidence user guidance.

## Phase 4: True root-linkage layer

### Goals

- separate explanatory root-cause text from modeled linkage,
- design a formal root-linkage ontology,
- create rule-based or probabilistic leaf-to-root reasoning,
- introduce explicit “check next” decision logic.

## Phase 5: Multimodal diagnosis

### Goals

- support root image upload,
- support stem and whole-plant context,
- accept environment metadata such as irrigation and drainage,
- compare leaf and root evidence jointly.

## Phase 6: Productization

### Goals

- persistent scan history,
- deployment-ready packaging,
- user accounts or session memory,
- farmer-facing and agronomist-facing views,
- performance optimization for real-world use.

## Stretch goals

- explainable feature-importance panels,
- disease progression tracking,
- agronomic intervention logs,
- offline inference support,
- multilingual farmer guidance.

## Strategic direction

The roadmap should preserve one rule:

> The app must always distinguish between what was directly detected from the leaf image and what is only an inferred explanation or next-step suggestion.
