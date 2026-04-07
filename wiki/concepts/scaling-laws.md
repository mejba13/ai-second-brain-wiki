---
title: "Scaling Laws"
tags: [compute, training, capabilities, core-concept]
---

# Scaling Laws

The empirical observation that AI model capabilities improve predictably as you scale compute, data, and model size. Scaling laws provide the quantitative foundation for capability forecasting in [[AI 2027]] and the broader AI futures research landscape.

## Two Components of AI Progress

[[AI 2027]] breaks down AI progress into:

1. **Increasing compute**: More computational power for training and inference. This produces more powerful AIs but costs more. Scaling is constrained by hardware, power, and capital.

2. **Improved algorithms**: Better training methods that translate compute into performance more efficiently. This produces more capable AIs without proportional cost increases. This is what [[AI R&D Automation]] primarily accelerates.

Each component contributes roughly half of current AI progress. When AI automates algorithmic research but hardware still scales normally, total progress speedup is roughly half the R&D multiplier.

## Compute Scaling in AI 2027

| Model | Training Compute | Multiple of GPT-4 |
|---|---|---|
| GPT-3 | 3×10^23 FLOP | 0.015x |
| GPT-4 | 2×10^25 FLOP | 1x |
| Agent-0 | 10^27 FLOP | 50x |
| Agent-1 | ~10^28 FLOP | 500x |

The scenario forecasts that new datacenters enable 10^28 FLOP training runs — 1000x GPT-4.

## When Scaling Bottlenecks

The scenario shows scaling laws hitting their limits in several ways:

- **Compute bottleneck**: By June 2027, OpenBrain's progress is bottlenecked on physical compute for running experiments, not on algorithmic ideas. They decide against new giant training runs in favor of continuous RL.
- **Diminishing returns to labor**: 200,000 Agent-3 copies speed up progress "only" 4x despite being 50,000 equivalent top-human-coders, due to bottlenecks and diminishing returns
- **Training data**: Growing reliance on synthetic data; billions spent on human task recordings

## Algorithmic Efficiency

The article references research showing the compute cost to train a GPT-4-class model has been halving regularly through algorithmic improvements alone. This "algorithmic efficiency" trend is what AI R&D automation accelerates.

Key insight: if the cost to train GPT-4-class has halved every year under human research, and AI gives a 100x multiplier, it would halve every ~3.65 days — but diminishing returns and hard limits would bite after 5-10 halvings over weeks/months.

## See Also

- [[AI R&D Automation]]
- [[Intelligence Explosion]]
- [[AI Takeoff Speed]]
- [[Superhuman Coder Milestone]]
