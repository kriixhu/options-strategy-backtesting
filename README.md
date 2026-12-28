# Options Strategy Backtesting

A repository for documenting and backtesting options strategies, with a focus on rule-based entries, exits, and risk management. Code will be added over time; this README describes the strategies being studied.

## Strategies

### BTC Iron Condor

An Iron Condor is a defined-risk, range-bound options strategy. It combines a short put spread below the current price with a short call spread above it, collecting premium while expecting the underlying to stay within a range until expiry.

For Bitcoin (BTC), this approach is studied as a way to express a neutral, range-bound view in a market known for sharp moves. Backtesting focuses on:

- How strike selection and spread width affect the risk-reward profile
- How implied volatility at entry relates to the premium collected
- When to adjust, roll, or exit a position if price approaches a short strike
- How expiry choice and time decay (theta) influence outcomes
- Position sizing and maximum-loss limits per trade

### Technical Supply and Demand

This approach uses technical analysis of supply and demand zones — price areas where buying or selling pressure previously caused a strong move — to plan entries and exits.

Backtesting focuses on:

- Identifying fresh supply and demand zones on the chart
- Waiting for price to return to a zone before considering a trade
- Using the zone boundary to define invalidation and stop-loss placement
- Combining zone analysis with options structures so risk stays defined
- Recording market context, such as trend direction, for each setup

## Backtesting Approach

- Define entry, exit, and adjustment rules before testing, and apply them consistently
- Record every trade, including losing ones, to avoid selection bias
- Account for fees, slippage, and liquidity when evaluating results
- Review drawdowns and worst-case outcomes, not only average results
- Treat past performance as research input, not a guarantee of future results

## Tools

Python, SQL, and Power BI for data analysis and reporting.

## Disclaimer

This repository is for education and research only and is not financial advice. Options trading involves substantial risk of loss.
