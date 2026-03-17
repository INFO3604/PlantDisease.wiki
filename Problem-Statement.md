## Core problem

Plant diseases are often diagnosed too late, too narrowly, or with too much dependence on expert inspection. In many cases, the visible symptom appears on the leaf, but the origin of the problem lies deeper in the plant system, especially in the roots or root zone.

This creates a practical problem:

- users see leaf symptoms first,
- the visible symptom may not reveal the underlying cause by itself,
- root issues are harder to observe quickly,
- early-stage disease patterns can be subtle, and
- different diseases can produce overlapping symptoms.

## Why leaf-only diagnosis is not enough

A leaf-only model is useful, but it can be limited in real agricultural practice. A plant may show yellowing, browning, curling, or loss of vigor because of:

- foliar disease,
- nutrient stress,
- water stress,
- vascular infection,
- root rot,
- root damage, or
- combined disease pressure.

If the app only predicts the leaf class without offering any deeper interpretation, the user may stop too early and miss the actual source of the issue.

## The project challenge

The Plant App is therefore framed around a more advanced challenge:

> Build a system that can classify disease from plant imagery while also laying the groundwork for linking leaf symptoms to probable root disease conditions in Solanaceae crops.

## Research and application problem

This project sits at the intersection of:

- computer vision,
- plant pathology,
- multimodal reasoning,
- agricultural decision support, and
- mobile-friendly AI deployment.

The immediate technical problem is to process plant images reliably. The broader application problem is to help users reason from **what they can see easily** to **what they should inspect next**.

## Why Solanaceae specifically

Restricting the system to Solanaceae makes the project more realistic. Disease expression can vary strongly across crop families, so a narrower domain improves:

- symptom consistency,
- label quality,
- modeling focus,
- interpretability, and
- future treatment guidance.

## Project response

The current codebase addresses the problem in stages:

1. clean the image,
2. isolate the plant,
3. reduce noise and lighting distortion,
4. segment diseased areas,
5. quantify severity,
6. extract interpretable features from visible symptoms,
7. classify disease using CNN and Random Forest backends,
8. prepare for future leaf-to-root linkage.

## End goal

The long-term goal is not just to detect disease in an image. It is to create a **more complete plant diagnostic assistant** that can use visual evidence as a gateway to deeper biological reasoning.
