# Plant App Wiki

Welcome to the official wiki for the **Plant App** project.

This project is building an intelligent plant-health application around the idea that **visible leaf symptoms can help flag deeper root-zone problems**. The long-term vision is a **Solanaceae-focused diagnostic app** that does not stop at leaf classification, but uses leaf evidence to guide users toward likely root disease checks, root inspection steps, and better whole-plant reasoning.

## What this project is about

The current codebase combines computer vision, preprocessing, feature engineering, and machine learning to:

- identify disease patterns from plant imagery,
- segment diseased regions and estimate severity,
- classify disease categories with **CNN** and **Random Forest** backends,
- extract interpretable features from segmented disease regions,
- support a future app workflow where **leaf evidence is linked to root disease hypotheses**, and
- keep the broader product direction centered on **Solanaceae diagnosis**.

## Why this matters

In real growing conditions, root disease often appears indirectly through the leaves. A plant may show chlorosis, necrosis, reduced vigor, or irregular spotting above ground while the underlying problem is actually occurring below the soil line. A practical app should therefore do more than say “the leaf looks diseased.” It should help answer:

- **What is the visible leaf disease or stress pattern?**
- **How severe is the visible damage?**
- **Could this point to a root-zone issue or systemic stress?**
- **What should the user inspect next?**

That is the central idea behind this Plant App.

## Current implementation status

The current repository already contains a strong **leaf-image disease detection pipeline** built around:

- image preprocessing,
- disease segmentation,
- severity quantification,
- a dedicated **feature extraction layer**,
- CNN baselines using MobileNetV3 and EfficientNet,
- a **Random Forest ensemble** trained on engineered features,
- CLI scripts for preprocessing, training, and evaluation, and
- automated tests for core components.

At the moment, the repository is still primarily implemented around **leaf-based image analysis**. The **leaf-to-root linkage engine** remains the next major application layer and research extension. In this wiki, that distinction is made clearly:

- **Current system** = leaf disease preprocessing, feature extraction, and classification
- **Expanded app vision** = leaf-to-root disease linkage for Solanaceae diagnosis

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

## At a glance

| Area | Current Status |
| --- | --- |
| Leaf disease preprocessing | Implemented |
| Disease severity estimation | Implemented |
| Feature extraction pipeline | Implemented |
| CNN baseline models | Implemented |
| Random Forest ensemble | Implemented |
| CLI-based training/evaluation | Implemented |
| Root image analysis | Planned extension |
| Leaf-to-root disease linkage engine | Planned extension |
| Mobile / end-user diagnosis app | In progress as project direction |

## Recommended reading order

If you are new to the project, start with these pages:

1. [[Project Vision and Scope]]
2. [[Problem Statement]]
3. [[Disease Linkage Concept]]
4. [[System Architecture]]
5. [[Preprocessing Pipeline]]
6. [[Feature Extraction]]
7. [[Modeling Approach]]
8. [[Roadmap]]

## Summary

The Plant App is not just a classifier. It is a developing **decision-support system** for crop disease diagnosis. The present codebase provides the technical foundation through leaf analysis, interpretable feature engineering, and dual modeling backends, while the broader application vision extends that work into **root-linked plant health inference**.
