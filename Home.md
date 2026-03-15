# Plant App Wiki

Welcome to the official wiki for the **Plant App** project.

This project is building an intelligent plant health application for the **Solanaceae family** with a special focus on **connecting visible leaf symptoms to likely root-zone disease conditions**. The long-term goal is to help growers, students, and researchers move beyond isolated leaf classification toward **whole-plant diagnosis**, where root problems and leaf symptoms are interpreted together.

## What this project is about

The Plant App combines computer vision, preprocessing, and machine learning to:

- identify disease patterns from plant imagery,
- segment diseased regions and estimate severity,
- classify disease categories using CNN and XGBoost baselines,
- support a future app workflow where **leaf evidence is linked to root disease hypotheses**, and
- focus the problem inside the **Solanaceae crop family**.

## Why this matters

In real growing conditions, root disease often appears indirectly through the leaves. A plant may show chlorosis, necrosis, wilting, curling, or general stress above ground while the underlying issue is actually occurring below the soil line. A practical app should therefore do more than say “the leaf looks diseased.” It should help answer:

- **What is the visible leaf disease or stress pattern?**
- **Could this point to a root-zone problem?**
- **How severe is the damage?**
- **What should the user inspect next?**

That is the central idea behind this Plant App.

## Current implementation status

The current repository already contains a strong **leaf-image disease detection pipeline** built around:

- image preprocessing,
- disease segmentation,
- severity quantification,
- CNN baselines using MobileNetV3 and EfficientNet,
- XGBoost baselines using hand-crafted features,
- CLI scripts for preprocessing, training, and evaluation, and
- automated tests.

At the moment, the repository is primarily implemented around **leaf-based image analysis**. The **root-disease linkage** is the next major application layer and research extension. In this wiki, that distinction is made clearly:

- **Current system** = leaf disease processing and classification
- **Expanded app vision** = leaf-to-root disease linkage for Solanaceae diagnosis

## Core pages

- [[Project Vision and Scope]]
- [[Problem Statement]]
- [[Solanaceae Focus]]
- [[Disease Linkage Concept]]
- [[System Architecture]]
- [[Preprocessing Pipeline]]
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
| CNN baseline models | Implemented |
| XGBoost baseline | Implemented |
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
6. [[Modeling Approach]]
7. [[Roadmap]]

## Summary

The Plant App is not just a classifier. It is a developing **decision-support system** for Solanaceae disease diagnosis. The present codebase provides the technical foundation through leaf analysis, while the broader application vision extends that work into **root-linked plant health inference**.
