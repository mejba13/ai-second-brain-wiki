---
title: "Hermes Agent"
entity_type: product
tags: [ai-agent, open-source, self-improving, gapa]
---

# Hermes Agent

An open-source AI agent developed by News Research, designed as a self-improving alternative to OpenClaw. Unlike static AI agents that execute commands without adaptation, Hermes evolves by learning from its experiences through the GAPA (Generalized Autonomous Prompt Adaptation) system.

## Key Differentiators

- **Self-improvement**: GAPA system pauses every ~15 tool calls to reflect, evaluate outcomes, and update strategies
- **Automatic skill creation**: Successful tasks are packaged into reusable skills stored in memory
- **Adaptive memory**: Searches past conversations to learn user preferences and successful patterns
- **Multi-platform**: Single persistent agent accessible via Terminal, WhatsApp, Telegram, Slack
- **Open source**: Freely available, supports local models and free API providers

## Integrations

- **Model providers**: OpenRouter, Anthropic, OpenAI, local models (Gemma 4), Minimax, Zai
- **Tools**: Firecrawl (web scraping), Exa (AI search), standard file/code/terminal tools
- **Knowledge**: Obsidian vault integration for knowledge graphs
- **Frontend**: Shadcn/ui documentation import for current component APIs

## Comparison to [[Claude Code]]

Where [[Claude Code]] is a powerful static orchestration layer that requires manual configuration of workflows and optimization strategies (see [[Brain-Muscle Architecture]]), Hermes aims to learn these optimizations automatically through reflection. However, Claude Code is more mature, battle-tested, and has deeper tool integration via [[MCP Integration]].

## Mentioned In

- [[Hermes Agent Self-Improving AI|Hermes Agent: The Self-Improving AI That Learns From Every Mistake]]
