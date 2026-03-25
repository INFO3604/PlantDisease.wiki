## Phase 1: Implemented foundation

This phase is already strongly represented in the repository.

### Goals achieved

- modular project structure,
- preprocessing pipeline,
- disease segmentation,
- severity quantification,
- 55-feature extraction,
- CNN baselines,
- six traditional ML baselines,
- CLI workflows,
- automated tests,
- model export support.

## Phase 2: Clean inference layer

### Goals

- streamline inference workflows,
- unify evaluation entry points,
- produce clearer result formatting,
- improve confidence-aware summaries,
- prepare reusable app-facing outputs.

## Phase 3: App-facing diagnosis layer

### Goals

- user upload flow,
- crop-specific prediction screens,
- severity explanation,
- visual overlays in the results page,
- history of past scans.

## Phase 4: Disease linkage engine

### Goals

- define a root-disease ontology for Solanaceae,
- map leaf symptoms to deeper root-linked possibilities,
- create rule-based or probabilistic linkage logic,
- integrate uncertainty handling,
- support “inspect next” recommendations.

## Phase 5: Multimodal diagnosis

### Goals

- support leaf + root image input,
- support metadata such as watering, drainage, and symptom history,
- compare leaf and root evidence jointly,
- improve diagnostic confidence.

## Phase 6: Productization

### Goals

- mobile or web interface,
- persistent scan history,
- user feedback capture,
- retraining loop,
- deployment optimization.

## Stretch goals

- explainable AI overlays,
- disease progression tracking,
- greenhouse dashboards,
- farmer advisory integration,
- offline inference support.

## Strategic direction

The roadmap should preserve one core principle:

> The app must remain honest about what is observed directly, what is predicted by a model, and what is still only a higher-level inference.
