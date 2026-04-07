---
title: "Brain-Muscle Architecture"
tags: [ai-agents, architecture, cost-optimization, model-selection]
---

# Brain-Muscle Architecture

A framework for understanding and optimizing the cost structure of autonomous AI agent systems. Introduced in the [[AI Agent Cost Optimization Guide|AI Agent Cost Optimization]] source, the pattern separates agent components into two categories based on visibility and intelligence requirements.

## The Two Components

### The Brain
The primary conversational model — the intelligence that interprets user requests, plans actions, and coordinates responses. This is where personality lives, where complex reasoning happens, and where quality most visibly matters. Users interact with the brain directly.

**Invest in quality here** — poor brain performance equals poor user experience.

### The Muscles
Specialized models or tools the brain calls upon for specific tasks: coding, web search, image analysis, monitoring, data extraction. Each muscle can run a different model optimized for its function. Users never see muscle models directly — only the outcomes the brain presents.

**Optimize for cost here** — improvements are invisible to users.

## The 60-25-15 Rule

Empirical observation from running 24/7 autonomous agents:
- **~60%** of activity: Simple pattern matching, status checks, routine processing → cheapest models (Haiku)
- **~25%**: Moderate reasoning — content analysis, standard code, basic writing → mid-tier models (Sonnet)
- **~15%**: Complex problem-solving, nuanced writing, sophisticated architecture → premium models (Opus)

Paying premium prices across 100% of operations for that 15% is the primary cost driver in unoptimized agent systems.

## Implementation: Complexity-Based Routing

Route requests to appropriate models based on task analysis:

| Task Type | Model Tier | Examples |
|---|---|---|
| Background monitoring | Haiku | Heartbeat checks, queue polling, status checks |
| Standard operations | Sonnet | Feature implementations, summarization, data extraction |
| Complex reasoning | Opus | Architecture decisions, creative writing, debugging, client-facing |

The routing can be keyword-based (simple) or learned from task characteristics (sophisticated).

## Results

Applied to a 24/7 autonomous agent: $847/month → $47/month (94% reduction) with no measurable user satisfaction decline.

## Cross-Source Application

The brain-muscle pattern appears across multiple practitioner sources:
- **Marketing**: [[Claude Code]] (brain) coordinates Phantom Buster, Instantly AI, Facebook Ads API (muscles)
- **Trading**: Claude (brain) coordinates [[Alpaca]] API, [[Capitol Trades]] data (muscles)
- **Design**: Claude (brain) coordinates multimodal AI mockup generation, code implementation (muscles)

## See Also

- [[Claude Code]]
- [[MCP Integration]]
- [[AI Agent Cost Optimization Guide|AI Agent Cost Optimization]]
