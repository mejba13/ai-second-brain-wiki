---
title: "Alpaca"
entity_type: product
tags: [trading, brokerage, api, fintech]
---

# Alpaca

A commission-free brokerage platform offering API access for programmatic trading of U.S.-listed securities, options, and crypto. Used as the execution layer in [[Claude AI Automate Stock Trading|AI-automated trading systems]].

## Key Features

- **Commission-free**: Zero fees on U.S.-listed securities and options
- **Paper trading**: $100K simulated funds with real market data (no risk)
- **REST API**: Programmatic trade placement, position management, market data
- **Official MCP server**: Purpose-built for LLM integration — stocks, options, crypto, and multi-leg strategies through natural language commands via [[MCP Integration]]

## Role in AI Trading Automation

Alpaca serves as the "muscles" (see [[Brain-Muscle Architecture]]) for AI trading bots:

1. [[Claude Code]] reasons about trading rules and market conditions
2. Alpaca executes the actual trades via API
3. The MCP server translates natural language instructions into API calls

This enables setups like trailing stop bots, [[Congressional Copy Trading]], and automated options wheel strategies — all running autonomously with scheduled monitoring every 5-15 minutes during market hours.

## Risk Note

API disconnections during critical moments (e.g., flash crashes when trailing stops should trigger) are a real risk. The recommended mitigation: always maintain backup stop-loss orders directly in Alpaca as a safety net, independent of the AI connection.

## Mentioned In

- [[Claude AI Automate Stock Trading|I Used Claude AI to Automate My Stock Trading]]
