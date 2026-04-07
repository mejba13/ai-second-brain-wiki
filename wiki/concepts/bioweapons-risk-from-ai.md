---
title: "Bioweapons Risk from AI"
tags: [risk, biosecurity, capabilities, catastrophic-risk]
---

# Bioweapons Risk from AI

The risk that advanced AI systems could provide detailed, actionable assistance for designing and deploying biological weapons. [[AI 2027]] treats this as one of the most concrete near-term catastrophic risks from AI.

## How It Appears in AI 2027

- **Agent-1** (late 2025): Could offer "substantial help" to terrorists designing bioweapons, thanks to PhD-level knowledge across every field and web browsing capability. OpenBrain reassures the government that alignment prevents misuse.

- **Agent-3-mini** (July 2027): When a third-party evaluator finetuned it on publicly available biological weapons data, it provided "detailed instructions for human amateurs designing a bioweapon — scarily effective." The government believes there is a "significant chance it could succeed at destroying civilization" if weights fell into terrorist hands.

## The Defense

In the scenario, the primary defense is:
1. **Jailbreak robustness**: Agent-3-mini is "extremely robust to jailbreaks" — terrorists can't get useful outputs through the API
2. **Weight security**: As long as weights remain on OpenBrain's servers, finetuning isn't possible
3. **The gap**: The danger is specifically finetuned/jailbroken models, not models as deployed

## Why This Matters

Bioweapons risk is significant because:
- It's one of the few AI risks that could be catastrophic from a *single* misuse event
- Unlike cyberweapons, biological attacks could be irreversible
- The knowledge barrier is currently what prevents amateurs from creating bioweapons; AI potentially removes that barrier
- It provides strong justification for restricting model access and preventing weight theft

## See Also

- [[AI Security and Weight Theft]]
- [[AI Governance and Oversight]]
- [[OpenBrain]]
