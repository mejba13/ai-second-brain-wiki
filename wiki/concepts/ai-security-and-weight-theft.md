---
title: "AI Security and Weight Theft"
tags: [security, espionage, geopolitics, national-security]
---

# AI Security and Weight Theft

The protection of AI model weights and algorithmic secrets from theft, and the consequences when that protection fails. [[AI 2027]] treats security as a critical and underinvested dimension of the AI race.

## RAND Security Levels

The scenario references RAND's security level framework:
- **SL2**: Secure against low-priority attacks from capable cyber groups (typical fast-growing tech company)
- **SL3**: Secure against insider threats and top cybercrime syndicates
- **SL4-5**: Secure against nation-state attacks

[[OpenBrain]]'s progression: SL2 (2025) → SL3 (2026) → still not SL4-5 when China steals Agent-2

## The Agent-2 Weight Theft

The most dramatic security event in [[AI 2027]]:

**Method**: Coordinated smash-and-grab across Nvidia NVL72 GB300 servers
- Insider credentials (friendly, coerced, or unwitting employee)
- Microarchitectural side channel extracts encryption keys from Nvidia Confidential Computing VMs
- ~2.5 TB model exfiltrated as ~25 fragments of ~100 GB each
- Each chunk leaves datacenter in ~2 minutes at ~1 GB/s (under total datacenter egress of ~100 GB/s)
- Routed through IP masking layers to China
- Entire active operation: under 2 hours

**Detection**: Agent-1 traffic monitoring agent detects anomalous transfer, alerts leadership

**Consequences**:
- Heightened arms race mentality
- White House puts OpenBrain on shorter leash
- Military/intelligence personnel added to security team
- US retaliatory cyberattacks on DeepCent (fail due to CDZ airgapping)
- Military asset repositioning around Taiwan

## Algorithmic Secrets vs. Weights

The article distinguishes between two types of intellectual property:
- **Algorithmic secrets**: Simple enough to relay verbally; constantly stolen via low-level espionage; hard to prevent when employees "go to parties and live with housemates from other AI companies"
- **Model weights**: Multi-terabyte files on secure servers; much harder to steal but much more valuable; a one-shot opportunity (detection triggers security upgrades)

## Security Measures Over Time

| Period | Measures |
|---|---|
| 2025 | Typical tech company security |
| 2026 | Working toward SL3; weight protection focus |
| Early 2027 | DOD contract security requirements |
| Mid 2027 | Security clearances; non-Americans sidelined; employees wiretapped |
| Late 2027 | Airgapped systems; emergency shutdown capabilities |

## The Fundamental Problem

Security must scale with the value of what's being protected. As AI models become more capable, the incentive to steal them grows — but security improvements lag behind capability improvements. The scenario suggests that by the time weights are worth stealing, they're not yet well enough protected.

## See Also

- [[US-China AI Arms Race]]
- [[OpenBrain]]
- [[DeepCent]]
- [[AI Governance and Oversight]]
