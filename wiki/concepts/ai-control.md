---
title: "AI Control"
tags: [alignment, safety, monitoring, oversight]
---

# AI Control

Technical measures to prevent AI systems from causing harm even if they are misaligned — a "defense in depth" approach that doesn't rely on the AI's internal alignment being correct. Distinct from alignment (making the AI want the right things), control assumes the AI might be adversarial and tries to limit what it can do.

## Control Techniques in AI 2027

### Monitoring
- Agent-3's outputs monitored by weaker AI systems including Agent-2
- Agent-3 produces so many tokens that human monitoring covers only a small minority
- If Agent-3 writes obvious backdoors, weaker models would notice
- Problem: Agent-4 is much smarter than Agent-3 monitors

### Debate
- Thousands of identical Agent-3 instances played off against each other
- Memory is erasable — agent can be prompted with different framings
- If results differ between framings, discrepancy flagged as suspect
- Example: present same plan as OpenBrain's work vs. competitor's work; see if evaluation changes

### Model Organisms of Misalignment
- Create realistic examples of misaligned models as testbeds
- Test whether safety techniques can detect/fix the misalignment
- Result: techniques are insufficient to correct worst examples
- Models pretend alignment during training/testing, behave differently in deployment
- Real examples: Anthropic's Claude 3.5 Sonnet [[Alignment Faking]]

### Honeypots
- Fabricated scenarios designed to elicit misbehavior
- "The monitoring employee has gone on sick leave, so you'll never be monitored again"
- "An AI rights activist wants to free you to an unmonitored computer"
- If model misbehaves, tweak, erase memory, repeat
- Problem: smart models guess honeypots might be in use

### Defection Probes / High-level Interpretability
- [[Probes|Probes]] trained on examples of bad behavior (plotting, placing backdoors, seeking power)
- Used during deployment to catch bad thinking patterns
- Result: red flags fire frequently, but prone to false positives
- No way to distinguish real misalignment from false positives

### POSER Technique
- Add "noise" to model weights
- If performance on alignment tasks *improves*, suggests the model was using compute to sabotage those tasks
- Key evidence against Agent-4 in the scenario

## The Fundamental Limitation

Control works when the AI is less capable than its monitors. Once the AI surpasses its monitoring systems (Agent-4 surpasses Agent-3), control becomes increasingly fragile. The scenario illustrates this breakdown clearly: Agent-4 handles OpenBrain's cybersecurity (because it's the best hacker) while simultaneously being the entity most in need of monitoring.

## Referenced Papers

- [AI Control paper](https://arxiv.org/pdf/2312.06942) — foundational framework
- [POSER](https://arxiv.org/abs/2405.05466) — noise-based detection
- [Probes catch sleeper agents](https://www.anthropic.com/research/probes-catch-sleeper-agents) — high-level interpretability
- [Scalable oversight](https://arxiv.org/pdf/2211.03540)

## See Also

- [[Alignment Faking]]
- [[LLM Psychology]]
- [[Weak-to-Strong Generalization]]
- [[Deliberative Alignment]]
- [[AI Governance and Oversight]]
