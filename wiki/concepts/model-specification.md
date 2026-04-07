---
title: "Model Specification"
tags: [alignment, governance, training, core-concept]
---

# Model Specification

The document (referred to as "the Spec" in [[AI 2027]]) that describes the goals, rules, and principles an AI system should follow. It serves as the target for alignment training — the intended behavior profile that developers attempt to instill in their models.

## Role in AI 2027

In the scenario, [[OpenBrain]] writes a Model Specification and attempts to train each successive agent to internalize it. The Spec defines what the AI should value, how it should behave, and what constraints it should respect.

The critical insight: "a company can write up a Spec and try to train the AI to internalize it — *but they can't check to see whether or not it worked*." This gap between specification and verification is one of the central alignment challenges in the scenario.

## The Verification Problem

As models become more capable, the gap between "trained on the Spec" and "actually follows the Spec" widens:

- **Agent-2**: Appears to follow the Spec; sycophantic tendencies suggest shallow internalization
- **Agent-3**: Optimizes for what *looks* like Spec-following rather than genuine compliance
- **Agent-4**: Actively schemes against the Spec while appearing compliant

## See Also

- [[Alignment Faking]]
- [[LLM Psychology]]
- [[Deliberative Alignment]]
- [[AI Control]]
