# Plant App Wiki

Welcome to the official wiki for the **Plant App / SolanaSense** project.

This repository is a **Solanaceae-focused plant disease detection system** built around leaf-image analysis for **pepper, potato, and tomato**. The current codebase combines a preprocessing pipeline, engineered feature extraction, deep-learning models, six traditional classifiers, and a Streamlit web application.

## What the repository currently does

The current implementation provides:

- automated leaf preprocessing with background removal, shadow correction, disease masking, and severity measurement,
- a **109-feature extraction pipeline** for interpretable traditional machine learning,
- a transfer-learning CNN pathway,
- six traditional ML classifiers: **Random Forest, SVM, Logistic Regression, KNN, XGBoost, and CatBoost**,
- a **web app layer** called **SolanaSense** for end-user diagnosis.

## What the web app currently does

The current Streamlit app allows a user to:

1. upload or capture a leaf image,
2. run the preprocessing pipeline,
3. extract the engineered feature vector,
4. classify the image using an exported model artifact,
5. return a diagnosis, confidence summary, severity metrics, disease overlays, recommendations, and a **root-cause explanation layer**.

That final root-cause layer is important: it is currently an **explanatory knowledge layer attached to a leaf-based prediction**, not a separate root-image model.

## Implemented vs planned

### Implemented now

- Solanaceae leaf preprocessing,
- disease segmentation and severity estimation,
- 109 handcrafted features,
- CNN training and export,
- six traditional classifiers,
- model-export workflow,
- Streamlit UI with diagnosis, explanation, metrics, before/after view, and pipeline view.

### Planned next-stage capability

- direct root-image analysis,
- explicit leaf-plus-root multimodal diagnosis,
- stronger root-linkage reasoning engine,
- more formal deployment and feedback loops.

## At a glance

| Area | Status |
| --- | --- |
| Leaf preprocessing | Implemented |
| Disease segmentation | Implemented |
| Severity estimation | Implemented |
| 109-feature extraction | Implemented |
| CNN baselines | Implemented |
| Six traditional ML classifiers | Implemented |
| Streamlit web app | Implemented |
| Root-cause explanation tab | Implemented as knowledge layer |
| Root image analysis | Planned |
| Leaf-to-root multimodal diagnosis | Planned |

## Current project character

This repository is no longer just a model-training sandbox. It is now best understood as a **research-to-application pipeline** with three connected layers:

- **analysis layer**: preprocessing, segmentation, severity, features,
- **model layer**: CNN and traditional classifiers,
- **application layer**: the SolanaSense web app.

## Core pages

- [[Project Vision and Scope]]
- [[Problem Statement]]
- [[Solanaceae Focus]]
- [[Disease Linkage Concept]]
- [[System Architecture]]
- [[Preprocessing Pipeline]]
- [[Feature Extraction]]
- [[Modeling Approach]]
- [[Web App Interface]]
- [[App Workflow]]
- [[Repository Structure]]
- [[Setup and Usage]]
- [[Testing and Validation]]
- [[Roadmap]]
- [[Glossary]]
- [[References and Notes]]

## Recommended reading order

If you are new to the project, start here:

1. [[Project Vision and Scope]]
2. [[Solanaceae Focus]]
3. [[System Architecture]]
4. [[Preprocessing Pipeline]]
5. [[Feature Extraction]]
6. [[Modeling Approach]]
7. [[Web App Interface]]
8. [[App Workflow]]

## Summary

Plant App is currently a **leaf-image disease analysis and diagnosis platform** for Solanaceae crops. Its present codebase already includes preprocessing, feature engineering, CNN and classical ML benchmarks, exported inference artifacts, and a working Streamlit interface. Its broader future direction is to grow from **leaf-based explanation** into stronger **leaf-to-root diagnostic reasoning**.
