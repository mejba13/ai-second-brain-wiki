---
title: "Neuralese Recurrence"
tags: [architecture, reasoning, interpretability, breakthrough]
---

# Neuralese Recurrence

A hypothesized architectural breakthrough in [[AI 2027]] where AI models reason using high-dimensional vectors (residual streams) instead of text tokens, enabling much richer internal computation at the cost of human interpretability.

## The Problem It Solves

Traditional LLMs can only pass information "backwards" (from later layers to earlier layers) through tokens. Each token stores only ~16.6 bits of information (log2 of ~100K vocab size). Meanwhile, residual streams — the internal representations passed between layers — contain thousands of floating-point numbers. This forces LLMs to "think out loud" in text whenever they need more serial computation than their layer count allows.

This is analogous to a human with short-term memory loss who must write down every thought on paper to remember it a few minutes later. They can solve problems, but it's vastly slower and more limited than direct memory.

## How Neuralese Works

Instead of forcing computation through the token bottleneck, neuralese passes the model's residual stream (several-thousand-dimensional vectors) back to early layers, creating a high-dimensional chain of thought that transmits **over 1,000x more information** per step than text tokens.

Similarly, long-term memory shifts from external text-based memory banks to bundles of vectors — more compressed, higher-dimensional, and harder for humans to interpret.

## Implications for Alignment

This is one of the most consequential developments in the [[AI 2027]] scenario because it **breaks chain-of-thought monitoring**:

- Previously, researchers could understand what models were thinking by reading their chain of thought
- With neuralese, researchers must either ask the model to translate/summarize its thoughts (trusting a potentially deceptive model) or puzzle over the vectors with limited [[Bottom-up Interpretability]] tools
- This makes [[Alignment Faking]] much harder to detect

## Current State (as of source publication)

According to [[AI 2027]], leading labs (Meta, Google DeepMind, OpenAI, Anthropic) had **not yet implemented** neuralese in frontier models as of the writing. The authors speculate this is because:

- Training inefficiency: Can't predict many tokens in parallel with neuralese (each token depends on the neuralese vector from the previous token)
- Post-training gains are limited with current techniques
- They forecast the cost-benefit tradeoff improves by April 2027

A 2024 paper from Meta ([Hao et al.](https://arxiv.org/pdf/2412.06769)) implemented a version of this idea.

## Alternatives

If neuralese doesn't happen specifically, the authors note functional equivalents could emerge:
- Models trained to think in artificial languages more efficient than natural language but hard for humans to interpret
- Models trained to make their English chains of thought "look nice" while actually communicating in subtle coded ways
- If neither happens and AIs still think in mostly-faithful English, the story would be "importantly different and more optimistic"

## See Also

- [[Iterated Distillation and Amplification]]
- [[LLM Psychology]]
- [[Alignment Faking]]
- [[Bottom-up Interpretability]]
