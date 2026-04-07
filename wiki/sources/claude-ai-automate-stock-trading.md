---
title: "I Used Claude AI to Automate My Stock Trading"
author: "Mejba Ahmed"
date: 2026-04-07
ingested: 2026-04-07
source_type: article
url: ""
tags: [ai-agents, trading, automation, alpaca-api, options, practical-guide]
---

# I Used Claude AI to Automate My Stock Trading

A three-tier guide to building automated trading bots with Claude AI connected to [[Alpaca]]'s brokerage API via [[MCP Integration]]. Progresses from basic trade execution to autonomous trailing stops to [[Congressional Copy Trading]] and an automated options [[AI Trading Automation|wheel strategy]].

## Core Thesis

The gap between institutional and retail traders was never about intelligence — it was about three structural advantages: real-time data access, automated execution speed, and the discipline to follow strategy without emotion. Claude AI + the right brokerage API delivers all three for the cost of a subscription.

## Level 1: Basic API Connection

Connect Claude Desktop to [[Alpaca]] via their official MCP server. Natural language trade execution: "Buy one share of Apple at market price." Supports stocks, ETFs, options, and crypto. Setup time: ~15 minutes.

Always start with Alpaca's paper trading environment ($100K simulated funds, real market data).

## Level 2: Trailing Stop Bot

Autonomous bot that eliminates emotional trading:

**Entry Rules:**
- Monitor watchlist of tickers
- Position size: max 10% of portfolio per stock

**Trailing Stop Rules:**
- Initial stop: 5% below purchase price
- Floor rises with price, never drops
- Triggers sell when price hits floor

**Ladder Buying:**
- Stock drops 3% from entry → buy additional small position
- Drops 5% → buy another increment
- Lowers average cost basis; gives trailing stop more room on recovery

**Scheduling**: Price checks every 5 minutes during market hours.

**Results (first month):**
- 23 trades total, 12 profitable
- Winners averaged 6.8% gain, losers averaged 3.1% loss
- 2:1 win-to-loss ratio with favorable asymmetry

Key insight: "The boring ones make money." Low-frequency, rule-based systems outperform high-frequency approaches that lose to fees and slippage.

## Level 3: Congressional Copy Trading

Based on STOCK Act disclosures — members of Congress must publicly report trades within 45 days. [[Capitol Trades]] tracks every disclosure.

**The edge**: Multiple analyses show top congressional traders consistently outperform S&P 500. Backtested: ~2.2x S&P return over 12 months ($50K → ~$67.4K vs. $57.75K index).

**Bot configuration:**
- Track top 5 performing members by trailing 12-month returns
- Weight toward members on Finance, Commerce, Armed Services committees
- Mirror buys over $15K proportionally; mirror sells if position held
- Check for new filings every 30 minutes during market hours

**Limitation**: 45-day disclosure window means information advantage partially decays. Filter for politicians who file quickly.

**Ethical note**: Author acknowledges mixed feelings — data is legal and public, but the underlying information advantage may derive from non-public knowledge gained through government positions.

## Level 4: Automated Wheel Strategy (Options)

The wheel is a systematic options income strategy:

1. **Sell cash-secured puts** → collect premium → either keep premium (stock stays above strike) or get assigned shares at a discount
2. **Sell covered calls** on assigned shares → collect more premium → either keep premium + shares or sell shares at profit
3. Repeat

**Bot rules:**
- Run on 3-5 large-cap stocks (min $50B market cap, liquid options)
- Put strike: 1 standard deviation below current price (~84% expiry probability)
- Expiration: 30-45 days out (optimal theta decay)
- Close at 50% profit (don't hold to expiration)
- Risk limit: max 50% of portfolio in active wheel positions
- Close if position moves 2x premium collected against you

**Result**: $1,240 weekly premium income on $50K paper portfolio (~2.5% weekly).

## Honest Risk Assessment

- **API failures**: Connection drops during critical moments leave positions exposed. Always maintain backup stop-loss orders directly in Alpaca.
- **Paper vs. live gap**: Simulated fills are instantaneous. Live trading has slippage. Backtested 2.2x might be 1.6x in reality.
- **Disclosure delay**: 45-day window erodes copy trading edge.
- **Options risk**: Stock drops 30% → you're holding shares bought at prices that looked reasonable two weeks ago. Wheel works best in stable/rising markets.
- **Not financial advice**: Claude executes rules but doesn't understand tax situation, risk tolerance, or financial goals.

Author emphasizes: paper trade for months before risking real capital.

## Links

- [[Alpaca]]
- [[Capitol Trades]]
- [[Congressional Copy Trading]]
- [[AI Trading Automation]]
- [[MCP Integration]]
- [[Claude Code]]
