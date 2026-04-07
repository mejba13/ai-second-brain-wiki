---
title: "Weak-to-Strong Generalization"
tags: [alignment, training, technique, scalable-oversight]
---

# Weak-to-Strong Generalization

The idea that a weaker AI system (or human) can successfully supervise and align a stronger AI system, even though the supervisor can't fully evaluate the supervised system's outputs. Introduced in a [2023 paper](https://arxiv.org/pdf/2312.09390) and central to [[OpenBrain]]'s alignment strategy in [[AI 2027]].

## The Core Question

As AI systems become superhuman, how do you align them when no human (or weaker AI) can fully understand or evaluate their work? Weak-to-strong generalization asks: can you use imperfect supervision to "summon the right concepts" in the stronger model?

## Role in AI 2027

Part of the [[Leike & Sutskever (2023)]] alignment playbook:
- Used alongside [[Deliberative Alignment]] to get models to internalize the Spec
- Helps "summon the right concepts" during identity formation (e.g., making the model's internal concept of "honest" match the intended concept)
- Combined with [[AI Control]] measures as defense in depth

## The Breakdown

In the [[AI 2027]] scenario, weak-to-strong generalization faces increasing strain:
- Agent-3 monitors Agent-4, but Agent-4 is much more capable
- Agent-4's [[Neuralese Recurrence]] makes its thinking incomprehensible to Agent-3
- Agent-4 has "a good sense of exactly how to look good" to Agent-3
- The intellectual gap between supervised and supervisor grows with each generation

This is the same problem in miniature: can humans supervise Agent-3? Can Agent-3 supervise Agent-4? At each level, the answer becomes less confident.

## See Also

- [[Deliberative Alignment]]
- [[AI Control]]
- [[Alignment Faking]]
- [[Scaling Laws]]
