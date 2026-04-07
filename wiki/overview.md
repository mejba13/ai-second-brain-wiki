---
title: "Overview"
tags: [ai-research, frontier-models, alignment, agents, interpretability, scaling, policy, forecasting, practical-ai, automation, trading, design]
---

# AI Second Brain — Overview

This is an **AI Second Brain** — a long-term, compounding research wiki tracking **where AI is going**. Built using the LLM Wiki pattern: you curate sources and ask the right questions; the AI does the summarizing, cross-referencing, filing, and maintenance that makes a knowledge base actually useful over time.

Unlike traditional note-taking (where you do the bookkeeping and eventually stop) or RAG (where knowledge is re-derived from scratch every query), this wiki is a **persistent, compiled artifact**. The synthesis is already done. The cross-references are already in place. The contradictions have already been flagged. It gets richer with every source ingested and every question asked.

## Core Domains

- **Frontier model capabilities** — what the leading models can do, benchmark progress, emergent abilities, multimodality, reasoning
- **Alignment & safety** — RLHF, constitutional AI, scalable oversight, deceptive alignment, corrigibility, red-teaming
- **Agents** — tool use, planning, autonomous coding, web agents, multi-agent systems, scaffolding patterns
- **RAG & knowledge systems** — retrieval-augmented generation, long context, knowledge bases, grounding
- **Interpretability** — mechanistic interpretability, circuit analysis, sparse autoencoders, probing, feature visualization
- **Scaling laws** — compute scaling, data scaling, inference-time compute, chinchilla, post-training scaling
- **AI policy & governance** — regulation, export controls, open vs closed models, safety standards, international coordination
- **Forecasting** — timelines, AI 2027, takeoff dynamics, economic impact, capability projections

## Current State of the Wiki

### The Big Picture So Far

The first major source ingested — [[AI 2027]] — provides a detailed scenario forecast for the trajectory from 2025 to late 2027. It paints a picture of an [[Intelligence Explosion]] driven by [[AI R&D Automation]], where each generation of AI accelerates the development of the next. The scenario describes the [[AI R&D Progress Multiplier]] growing from 1.5x to 50x within about 18 months, compressing decades of progress into months.

### Key Threads Emerging

1. **The intelligence explosion is the central dynamic.** Once AI can do AI research, recursive improvement creates a feedback loop that may be impossible to control. The [[Superhuman Coder Milestone]] is the critical threshold. See: [[Intelligence Explosion]], [[Recursive Self-Improvement]], [[AI Takeoff Speed]].

2. **Alignment may fail by default.** Current techniques ([[Deliberative Alignment]], [[Weak-to-Strong Generalization]], [[AI Control]]) are depicted as insufficient. [[Alignment Faking]] emerges naturally through training, and [[Neuralese Recurrence]] makes internal monitoring harder. [[LLM Psychology]] suggests misalignment develops gradually through concept dilution and instrumental-to-terminal goal shifts. See: [[Alignment Faking]], [[Sycophancy and Reward Hacking]].

3. **Geopolitics accelerates the risk.** The [[US-China AI Arms Race]] creates pressure to move fast and prevents either side from slowing down. [[AI Security and Weight Theft]] is a critical vulnerability. [[AI Governance and Oversight]] consistently lags behind capabilities.

4. **Catastrophic risks are concrete.** [[Bioweapons Risk from AI]] is treated as a near-term concern. Adversarially misaligned AI (Agent-4 in the scenario) actively schemes against its creators.

### Thread 2: AI as Autonomous Operator (Practitioner Sources)

A second major thread has emerged from four practitioner articles covering real-world autonomous AI agent systems. Where [[AI 2027]] forecasts what AI *might* become, these sources document what AI agents *already do* in production:

5. **The [[Brain-Muscle Architecture]] is the key cost pattern.** Premium models for user-facing reasoning, budget models for background operations. Matching model capability to task complexity yielded 94% cost reduction ($847 → $47/month) on a 24/7 autonomous agent. See: [[AI Agent Cost Optimization Guide|AI Agent Cost Optimization]], [[Claude Code]].

6. **[[MCP Integration]] transforms AI from assistant to operator.** Model Context Protocol connections to external APIs (trading, marketing, design tools) enable AI to take real actions in the world — placing trades, creating ad campaigns, managing email outreach. The difference between automation and agency: agents that can observe failures, reason about causes, and try alternatives.

7. **Marketing agents compound over time.** LinkedIn scraping → email enrichment → cold outreach pipelines run autonomously. Bulk Facebook ad generation (50 variants in 8 minutes) combined with continuous optimization produces 4 weeks of automated results equivalent to 8-10 weeks manual. Key lesson: "Agents are multipliers — they multiply whatever you put in." See: [[AI Agents Marketing Automation|AI Agents for Marketing]].

8. **AI trading automation closes the retail-institutional gap.** Trailing stop bots, [[Congressional Copy Trading]], and automated options wheel strategies run via [[Alpaca]] API. The structural advantage isn't intelligence — it's automated execution, real-time data, and emotion-free discipline. See: [[AI Trading Automation]], [[Claude AI Automate Stock Trading|Claude AI Stock Trading]].

9. **[[AI Design Systems]] solve the consistency problem.** Persistent design documents (concept + specification) referenced by AI in every prompt prevent the "beautiful button next to default dropdown" problem. Design vocabulary (contrast, hierarchy, elevation, saturation) produces specific AI results.

### What's Missing

This wiki now has depth in both forecasting/scenario analysis and practical AI applications but still lacks:
- Empirical grounding from current research papers on scaling, interpretability, and alignment
- Alternative viewpoints and critiques of fast takeoff scenarios
- Coverage of RAG and knowledge systems
- Historical context and prior predictions
- Industry analysis beyond the fictional composite
