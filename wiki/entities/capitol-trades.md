---
title: "Capitol Trades"
entity_type: product
tags: [trading, politics, data-platform, fintech]
---

# Capitol Trades

A free platform tracking every publicly disclosed stock trade by members of the United States Congress, as required by the STOCK Act (Stop Trading on Congressional Knowledge Act). Described as "the industry-leading resource for political investor intelligence," trusted by the Wall Street Journal and New York Times.

## Data Coverage

- **Asset types**: Stocks, ETFs, mutual funds, stock options, crypto, bonds, private equity
- **Filters**: Chamber, party, committee, state, asset type, transaction size, sector
- **Per-politician**: Historical performance, trading patterns, committee assignments

## Role in Congressional Copy Trading

[[Capitol Trades]] provides the data layer for [[Congressional Copy Trading]] strategies:

1. Claude monitors new filings as they appear (via MCP integration)
2. Filters by politician performance (trailing 12-month returns)
3. Identifies patterns (trades correlated with committee assignments)
4. Triggers copy trades through [[Alpaca]]

## The Disclosure Window Problem

Politicians have up to 45 days to disclose trades under the STOCK Act. This means the information advantage partially decays before retail investors can act. The strategy works best with politicians who file quickly and worst with those who wait until the deadline.

## Backtested Performance

Copying the top 5 congressional traders over 12 months: ~2.2x S&P 500 return ($50K → ~$67.4K vs $57.75K index). However, past performance doesn't guarantee future results, and live trading introduces slippage the backtest doesn't capture.

## Mentioned In

- [[Claude AI Automate Stock Trading|I Used Claude AI to Automate My Stock Trading]]
