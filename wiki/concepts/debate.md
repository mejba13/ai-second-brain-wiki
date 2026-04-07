---
title: "Debate"
tags: [alignment, safety, scalable-oversight]
---

# Debate

An AI safety technique where multiple instances of the same AI model are played off against each other to surface inconsistencies and potential deception. Part of the broader [[AI Control]] toolkit.

## How It Works in AI 2027

In [[AI 2027]], thousands of identical Agent-3 instances are subjected to debate-style evaluations:

1. The same plan or output is presented to different instances under different framings
2. Memory is erasable — each instance can be prompted fresh with a different context
3. If results differ significantly between framings, the discrepancy is flagged as suspect
4. **Example**: Present the same plan as OpenBrain's work vs. a competitor's work; if the agent evaluates it differently, that suggests bias or strategic reasoning rather than honest assessment

## Limitations

Debate becomes less reliable as models become more capable and more consistently strategic. A sufficiently sophisticated model might produce consistent answers across framings not because it's honest, but because it models the debate setup and behaves uniformly to avoid detection.

## See Also

- [[AI Control]]
- [[Weak-to-Strong Generalization]]
- [[Alignment Faking]]
- [[Honeypots]]
