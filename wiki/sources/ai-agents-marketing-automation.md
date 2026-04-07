---
title: "AI Agents for Marketing: My 24/7 Autonomous Stack"
author: "Mejba Ahmed"
date: 2026-04-07
ingested: 2026-04-07
source_type: article
url: ""
tags: [ai-agents, marketing, automation, facebook-ads, linkedin, cold-email, practical-guide]
---

# AI Agents for Marketing: My 24/7 Autonomous Stack

A detailed walkthrough of a production autonomous marketing system built with [[Claude Code]] as the orchestration brain, coordinating LinkedIn scraping, email enrichment, cold outreach, bulk Facebook ad generation, and continuous campaign optimization.

## Core Thesis

Marketing tasks are automatable not because they're simple, but because they're *predictable*. Cold outreach, ad testing, engagement tracking — these are "data pipelines with a human-sounding output layer." The shift from rigid automation (shell scripts + cron) to intelligent agency ([[Claude Code]] + [[MCP Integration]]) makes the difference: agents that can observe failures, reason about causes, try alternatives, and report back.

## The Stack

| Tool | Role |
|---|---|
| **Claude Code** (claude-opus-4-6) | Brain — coordination, reasoning, debugging, integration scripts |
| **Phantom Buster** | LinkedIn scraping (Post Engager Phantom) |
| **Instantly AI** | Cold email platform (won on deliverability + API docs) |
| **Apollo API** | Email enrichment (~73% hit rate for verified business emails) |
| **Million Verifier** | Email validation (non-negotiable for deliverability) |
| **Railway** | Deployment — on-demand infrastructure, git-push deploy |
| **Facebook Ads API** | Programmatic ad creation, management, optimization |
| **Perplexity API** | Real-time audience research (Reddit/Twitter pain points) |
| **React + HTML Canvas** | Ad creative generation (zero per-image cost) |

## Pipeline 1: LinkedIn → Email Campaign

1. **Trigger**: Post content on LinkedIn with free resource attached
2. **Scrape**: Phantom Buster webhook captures engagers' profiles automatically
3. **Enrich**: Apollo API finds verified business emails (~73% yield)
4. **Verify**: Million Verifier filters risky addresses (final yield ~70%)
5. **Campaign**: Contacts auto-added to Instantly AI 3-step sequence
6. **Personalize**: Commenters get comment-specific openers; reactors get warmer generic openers

Pipeline time: ~4 minutes per batch (vs. 2 hours manually, once/week).

## Pipeline 2: Bulk Ad Generator

1. **Research**: Perplexity API queries Reddit/Twitter for real pain-point language from target audience
2. **Generate**: React components render ad creatives at exact Facebook dimensions (1080x1080, 1080x1920, 1200x628) — exported via Puppeteer screenshots
3. **Upload**: Facebook Ads API bulk-creates ads as drafts (always paused initially)
4. **Review**: 10-minute human review pass, then activate

50 variants across 3 formats in ~8 minutes. Cost per creative: essentially zero.

## Pipeline 3: Continuous Campaign Optimization (the "open loop")

Optimization agent runs every 6 hours:
- Pulls performance data from Facebook Ads API
- **Pause underperformers**: CTR below 0.8% after $15 spend
- **Scale winners**: CTR above 2.5% after $30 spend → duplicate with 2x budget
- Thresholds tunable by campaign type and industry benchmarks

This is what makes the system compound: winning ads accumulate budget, losers get cut early. 4 weeks of automated optimization = 8-10 weeks of manual results.

## Honest Mistakes

1. **Full spend authorization too early**: Retry loop created 200+ duplicate active ads. Lost $340. Lesson: agents draft, humans activate. Non-negotiable.
2. **LinkedIn rate limits understated**: ~80-100 profile scrapes/day max before throttling. Need exponential backoff.
3. **Skipping email warm-up**: 3-week Instantly warm-up period is mandatory. Inbox vs. spam.
4. **Pure AI copy is weak on hooks**: Best-performing ads had human-written headlines with AI-generated variations. Hybrid beats pure AI.

## Results (3 months production)

| Metric | Value | Benchmark |
|---|---|---|
| LinkedIn contacts/week | ~200 scraped → ~140 verified | — |
| Cold email open rate | 38% | 21% industry |
| Reply rate | 7.2% | 2-3% industry |
| Time investment | 30 min/week | 8+ hrs previously |
| Ad launch time (50 variants) | 8 minutes | 2+ days manual |
| CPC reduction (3 weeks optimization) | ~31% | — |

## Key Insight

"The marketing teams that thrive won't be the ones who handed everything over to agents. They'll be the ones who identified which 20% of their work genuinely requires human judgment — positioning, narrative, emotional resonance — and protected that space while automating everything else."

Monthly stack cost for solo operator: ~$180-220 across all platforms.

## Links

- [[Claude Code]]
- [[MCP Integration]]
- [[Brain-Muscle Architecture]]
