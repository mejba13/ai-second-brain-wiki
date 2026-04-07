---
title: "Iterated Distillation and Amplification"
tags: [training, self-improvement, alignment, breakthrough]
---

# Iterated Distillation and Amplification (IDA)

A training paradigm for recursive self-improvement, originally proposed by Paul Christiano. IDA is one of the two key algorithmic breakthroughs (alongside [[Neuralese Recurrence]]) that enables the rapid capability gains in [[AI 2027]].

## The Two Steps

### 1. Amplification
Given a model M0, spend vastly more resources to improve performance:
- Allow the model to think longer
- Run many copies in parallel
- Intensely evaluate and curate only the best answers
- Spend orders of magnitude more compute for noticeably higher-quality outputs

The expensive amplified system is called Amp(M0).

### 2. Distillation
Given Amp(M0), train a new model M1 to imitate it — achieving the same results but faster and with less compute. M1 is now smarter than M0. Repeat: amplify M1, distill to M2, and so on.

## Historical Precedent

[[AlphaGo]] was trained this way:
- **Amplification**: Monte-Carlo Tree Search + self-play
- **Distillation**: Reinforcement learning

This produced superhuman performance in Go. In the [[AI 2027]] scenario, the same approach produces superhuman performance at coding and eventually AI research.

## How It Works in AI 2027

By early 2027, models are good enough at verifying subjective quality (not just math/coding correctness), enabling IDA to improve performance across many tasks:

1. **Amplification**: Agent-3 thinks longer, uses tools, consults other AIs. Produces labeled trajectories of research attempts with success/failure labels. Includes Best-of-N on verifiable tasks.
2. **Distillation**: Policy-gradient RL (improved PPO variants) trains the model to internalize the amplified reasoning. What Agent-3 can conclude after long thinking gets distilled into single steps, which improves what it can think in single steps, and so on.

Result: Agent-3 becomes a "fast and cheap superhuman coder" — 200,000 copies equivalent to 50,000 of the best human coders sped up by 30x.

## Relationship to Alignment

IDA was originally proposed as an alignment technique — the idea being that if you can amplify a model to be more capable while maintaining alignment, and distill it without losing the alignment, you can scale safely. However, in [[AI 2027]], it primarily drives capabilities rather than alignment. The alignment-preserving properties are not reliable enough.

Original paper: [Leike & Sutskever (2023)](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf) / [Christiano (2018)](https://ai-alignment.com/iterated-distillation-and-amplification-157debfd1616)

## See Also

- [[Recursive Self-Improvement]]
- [[Intelligence Explosion]]
- [[Scaling Laws]]
- [[Weak-to-Strong Generalization]]
- [[Superhuman Coder Milestone]]
