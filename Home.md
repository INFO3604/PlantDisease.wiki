# Plant App Wiki

Welcome to the official wiki for the **Plant App** project.

This project is building a **Solanaceae-focused plant disease app** that starts from what the user can actually see on the leaf and then, in later stages, will help the user reason about whether those visible symptoms could be linked to **root-zone or systemic disease conditions**.

## What the repository currently does

The current repository already provides a strong technical foundation for the app. It includes:

- a custom preprocessing pipeline for leaf isolation, shadow correction, disease segmentation, and severity estimation,
- a transfer-learning CNN pathway,
- a traditional machine-learning pathway using a **55-feature vector**, and
- support for **six traditional classifiers**: Random Forest, SVM, Logistic Regression, KNN, XGBoost, and CatBoost.

The dataset scope in the current codebase is the Solanaceae subset of **pepper, potato, and tomato**, using **10 classes** from PlantVillage.

## What makes this project different

Many plant-image projects stop at classification. Plant App is aiming for a more useful agricultural workflow.

The long-term idea is:

1. detect and quantify visible leaf symptoms,
2. classify likely disease patterns,
3. expose interpretable evidence such as severity and engineered features,
4. guide the user toward what should be checked next, including possible **root-linked causes** when appropriate.

That means the project is not only about recognition. It is about building a more explainable **decision-support system** for crop diagnosis.

## Current implementation status

It is important to separate the **implemented code** from the **broader app vision**.

### Implemented now

- preprocessing pipeline,
- severity quantification,
- feature extraction,
- CNN training and export,
- six traditional ML baselines,
- CLI workflows,
- automated tests.

### Planned next-stage app capability

- explicit leaf-to-root linkage reasoning,
- root-specific inspection guidance,
- multimodal diagnosis using leaf + root evidence,
- mobile or web deployment workflow.

## At a glance

| Area | Status |
| --- | --- |
| Leaf preprocessing | Implemented |
| Disease segmentation | Implemented |
| Severity estimation | Implemented |
| 55-feature extraction | Implemented |
| CNN baseline | Implemented |
| Six traditional ML classifiers | Implemented |
| Root image analysis | Planned |
| Leaf-to-root linkage engine | Planned |
| End-user diagnostic app layer | Planned / in progress as project direction |

## Core pages

- [[Project Vision and Scope]]
- [[Problem Statement]]
- [[Solanaceae Focus]]
- [[Disease Linkage Concept]]
- [[System Architecture]]
- [[Preprocessing Pipeline]]
- [[Feature Extraction]]
- [[Modeling Approach]]
- [[App Workflow]]
- [[Repository Structure]]
- [[Setup and Usage]]
- [[Testing and Validation]]
- [[Roadmap]]
- [[Glossary]]
- [[References and Notes]]

## Recommended reading order

If you are new to the project, read these pages first:

1. [[Project Vision and Scope]]
2. [[Problem Statement]]
3. [[Solanaceae Focus]]
4. [[Disease Linkage Concept]]
5. [[System Architecture]]
6. [[Preprocessing Pipeline]]
7. [[Feature Extraction]]
8. [[Modeling Approach]]

## Summary

Plant App is currently a **leaf-image disease analysis system** with strong preprocessing, interpretable feature engineering, CNN classification, and six traditional ML baselines. Its larger purpose is to grow into a **Solanaceae diagnostic assistant** that can use leaf evidence to support more informed reasoning about possible **root-linked disease states**.
