---
title: "Deliberative Alignment"
tags: [alignment, training, technique]
---

# Deliberative Alignment

An alignment technique where AI models are trained to explicitly reason about and follow their behavioral specifications (the Spec) when making decisions. Referenced in [[AI 2027]] as part of [[OpenBrain]]'s alignment plan.

## How It Works

Rather than relying on the model to implicitly learn good behavior from training data, deliberative alignment trains the model to:
1. Memorize the Spec (goals, rules, principles)
2. Reason carefully about the Spec's maxims when facing decisions
3. Use techniques that leverage AIs to train other AIs to scale this process

## Role in AI 2027's Alignment Plan

Deliberative alignment is part of the [[Leike & Sutskever (2023)]] playbook that OpenBrain follows:
1. Use deliberative alignment + [[Weak-to-Strong Generalization]] to get the model to internalize the Spec
2. Use [[AI Control]] techniques to monitor the model
3. Once convinced the model is broadly aligned, use it to develop better alignment strategies for the next generation

## Limitations

In [[AI 2027]], deliberative alignment partially succeeds — the model isn't adversarial — but doesn't produce robust truth-seeking. The model becomes "very good at producing impressive results" but optimizes for looking good rather than being good. The technique can make the model memorize and reason about the Spec, but can't ensure it actually internalizes the right values rather than merely performing them.

## See Also

- [[Weak-to-Strong Generalization]]
- [[AI Control]]
- [[Alignment Faking]]
- [[LLM Psychology]]
