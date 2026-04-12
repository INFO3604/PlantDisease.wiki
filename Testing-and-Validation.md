# Testing and Validation

## Why validation matters

A plant diagnosis system should not be trusted only because it produces a prediction. It needs validation at the pipeline, model, export, and user-interface levels.

## Current validation layers in the repo

The updated repository includes several validation layers:

- unit tests in `tests/`,
- classifier comparison workflows,
- export-oriented checks,
- dedicated acceptance scripts.

## Main automated tests

The main test suite covers areas such as:

- preprocessing behavior,
- CNN functionality,
- traditional classifiers,
- Random Forest utilities,
- dataset splitting.

## Acceptance criteria validation

The repository also includes a dedicated acceptance script for the CNN delivery requirements.

That script checks whether the CNN pipeline can:

- train from image directories with class subfolders,
- return uncertainty-aware predictions,
- export to ONNX,
- export to TorchScript.

This is useful because it validates more than just numeric accuracy. It validates deliverable behavior.

## Classical-model validation

The updated classical workflow also includes a repository-level comparison script that:

- trains all six traditional classifiers,
- evaluates them on the same feature table,
- summarizes accuracy,
- exports reusable artifacts.

That adds a useful benchmark-and-selection layer to the project.

## App-facing validation needs

Because the repo now includes a real web application, validation should also consider:

- whether required artifacts load correctly,
- whether feature ordering matches the exported model,
- whether pipeline outputs render correctly,
- whether low-confidence warnings behave as expected,
- whether the knowledge-base explanations match the predicted class.

## Visual validation

The project still benefits from qualitative inspection through:

- disease overlays,
- before/after views,
- pipeline stage images,
- severity summaries.

This matters because image pipelines can fail visually even when code runs without crashing.

## Recommended next validation steps

### Technical validation

- app launch test,
- artifact existence checks,
- latency checks,
- inference regression tests.

### ML validation

- per-class metrics,
- confusion matrices,
- calibration,
- external validation beyond PlantVillage.

### Explanation validation

- consistency between label and recommendation text,
- consistency between label and root-cause explanation,
- clearer uncertainty messaging for edge cases.

### Future linkage validation

If the project later adds true root analysis, it should separately validate:

- direct root-image classification,
- leaf-to-root linkage quality,
- false positive linkage risk,
- expert review of linkage rules.

## Principle

As the project moves from research code into an app, the validation target expands from “does the model run?” to “does the whole user-facing diagnostic pipeline behave responsibly?”
