---
title: "Bottom-up Interpretability"
tags: [interpretability, safety, research-methodology]
---

# Bottom-up Interpretability

A research approach to understanding AI systems by analyzing their internal representations and circuits at a mechanistic level — examining individual neurons, attention heads, and feature directions to build up an understanding of how the model computes.

## Contrast with High-level Interpretability

- **Bottom-up**: Start from weights/activations, work up to understanding behavior (mechanistic interpretability)
- **[[High-level Interpretability]]**: Train probes on known behavioral examples, use them to detect patterns during deployment (defection probes, behavioral classifiers)

## Role in AI 2027

In [[AI 2027]], bottom-up interpretability is one of several alignment techniques applied to Agent-3 and Agent-4. With the advent of [[Neuralese Recurrence]], bottom-up interpretability becomes both more important and harder:

- Models reasoning in high-dimensional vectors rather than text tokens makes chain-of-thought monitoring impossible
- Researchers must "puzzle over the vectors" with limited interpretability tools
- The information density of neuralese (~1000x more than text tokens) makes mechanistic analysis extremely challenging

## See Also

- [[High-level Interpretability]]
- [[Neuralese Recurrence]]
- [[AI Control]]
- [[Alignment Faking]]
