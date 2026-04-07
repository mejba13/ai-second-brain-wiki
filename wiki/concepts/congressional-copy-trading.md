---
title: "Congressional Copy Trading"
tags: [trading, politics, strategy, data-driven]
---

# Congressional Copy Trading

A trading strategy that mirrors the stock trades of members of the United States Congress, exploiting the information asymmetry created by legislators' access to non-public information relevant to markets they invest in.

## Legal Basis

The STOCK Act (Stop Trading on Congressional Knowledge Act) requires every U.S. Senator and Representative to publicly disclose stock transactions within 45 days of execution. [[Capitol Trades]] aggregates this data into a filterable, trackable platform.

## The Information Edge

Per CNN analysis (February 2026): senators' stock trades directly overlapped with their committee work — trading stocks in industries they were actively legislating. Multiple independent analyses show certain members consistently outperform the S&P 500 by significant margins.

**Backtested performance**: Copying top 5 congressional traders over 12 months yielded ~2.2x S&P 500 return ($50K → ~$67.4K vs. $57.75K index).

## Implementation via AI

[[Claude Code]] + [[Capitol Trades]] + [[Alpaca]] via [[MCP Integration]]:

1. **Monitor**: Check for new filings every 30 minutes during market hours
2. **Filter**: Focus on top 5 performers by trailing 12-month returns; weight toward committee members with direct market influence (Finance, Commerce, Armed Services)
3. **Evaluate**: Only mirror buys over $15K (filter out small speculative positions)
4. **Execute**: Proportional position sizing through Alpaca API (max 10% per ticker)
5. **Mirror sells**: If tracked politician sells, sell corresponding position if held

## Limitations

### The 45-Day Window
Politicians can delay disclosure up to 45 days. By then, the catalyst may have played out. Strategy works best with politicians who file quickly. Filter accordingly.

### Ethical Ambiguity
The data is legal and public. But the underlying edge may derive from information gained through government positions. Several bills have been proposed to ban congressional stock trading entirely. "Make your own decision about the ethics."

### Performance Caveats
- Backtested returns include no slippage (live trading would reduce returns)
- Information advantage varies by politician and filing speed
- Not uniform — some months underperform; requires patience
- Past performance doesn't guarantee future results

## See Also

- [[Capitol Trades]]
- [[Alpaca]]
- [[AI Trading Automation]]
- [[Claude Code]]
