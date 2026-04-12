# Problem Statement

## Core problem

Plant diseases are often detected too late or interpreted too narrowly. In many real cases, the grower first notices a problem on the **leaf**, but the true source of the stress may involve the **roots, vascular system, or surrounding root zone**.

This creates a practical challenge:

- leaf symptoms are easier to observe than root symptoms,
- different diseases can produce overlapping leaf patterns,
- early-stage symptoms may be subtle,
- non-experts may stop at the visible symptom and miss the deeper cause.

## Why leaf-only diagnosis can be limiting

A leaf-only classifier is useful, but it is not always enough for real decision-making. Similar-looking symptoms can arise from:

- foliar disease,
- nutrient stress,
- water stress,
- vascular infection,
- root rot,
- general systemic decline.

If a tool only returns a label without context, the user may not know what to inspect next.

## The project challenge

Plant App is therefore framed around a more complete challenge:

> Build a Solanaceae disease-analysis system that can classify visible disease from leaf images while laying the groundwork for linking those symptoms to possible root-related causes.

## Immediate technical problem

The repository first has to solve a reliable image-analysis problem:

1. clean the image,
2. isolate the leaf,
3. handle shadows and noise,
4. segment visible disease,
5. quantify severity,
6. classify the disease pattern,
7. generate interpretable features.

## Broader application problem

Beyond classification, the app should help users move from:

- **what they can see now**
- to **what they should inspect next**.

That is where the future linkage layer becomes important.

## Why Solanaceae is the right scope

Restricting the system to Solanaceae improves realism and technical quality because it helps with:

- symptom consistency,
- label coherence,
- threshold tuning,
- crop-aware interpretation,
- future rule design.

## Current project response

The present repository already addresses the first half of the challenge through:

- preprocessing,
- disease segmentation,
- severity estimation,
- CNN modeling,
- hand-crafted feature extraction,
- six traditional ML baselines.

The second half of the challenge, linking leaf evidence to root-level reasoning, remains the next major app extension.

## End goal

The long-term goal is not just to classify an image. It is to create a **plant diagnostic assistant** that uses leaf evidence as a starting point for more thoughtful and biologically grounded disease reasoning.
