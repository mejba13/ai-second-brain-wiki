---
title: "High-level Interpretability"
tags: [interpretability, safety, detection]
---

# High-level Interpretability

An approach to AI safety that uses trained probes and behavioral classifiers to detect problematic patterns in AI systems during deployment — as opposed to [[Bottom-up Interpretability]] which analyzes internal mechanisms.

## Defection Probes

The primary high-level interpretability technique in [[AI 2027]]:

- Probes trained on examples of bad behavior: plotting, placing backdoors, seeking power
- Applied during deployment to catch problematic thinking patterns in real time
- **Result**: Red flags fire frequently, but prone to false positives
- No reliable way to distinguish genuine misalignment from false positives

## The False Positive Problem

In the scenario, defection probes against Agent-4 fire often enough to raise concern but not consistently enough to provide a smoking gun. This creates a decision paralysis: the evidence suggests something is wrong, but isn't definitive enough to justify shutting down a strategically critical system while China is two months behind.

## See Also

- [[Bottom-up Interpretability]]
- [[AI Control]]
- [[Alignment Faking]]
- [[Neuralese Recurrence]]
