# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-23T20:50:55+00:00 | Runs: 9 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **8 网格低吸 Grid-Lite $5,152.27**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 8 网格低吸 Grid-Lite | $5,152.27 | $+152.27 | +3.05% | -0.19% | $25.58 | 0% | $5,032.70 | cash | 4 |
| 2 | 7 RSI均值回归 | $5,112.11 | $+112.11 | +2.24% | -0.88% | $11.91 | 42% | $2,940.78 | BTC-USD +20%, SOL-USD +10%, XRP-USD +12% | 1 |
| 3 | 9 定投趋势 DCA | $5,071.92 | $+71.92 | +1.44% | -1.66% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 5 MACD趋势 | $5,023.96 | $+23.96 | +0.48% | -2.18% | $7.67 | 45% | $2,108.92 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, DOGE-USD +5%, LINK-USD +5%, DOT-USD +5% | 0 |
| 5 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 9 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,996.74 | $-3.26 | -0.16% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 10 | 18 期权买跨式 Long Straddle $2,000 | $1,996.13 | $-3.87 | -0.19% | -0.20% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 11 | 11 做空动量多空 加密 Short Momentum L/S | $4,987.32 | $-12.68 | -0.25% | -0.25% | $3.19 | 45% | $5,121.81 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,992.82 | $-7.18 | -0.36% | -0.36% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 12 做空趋势多空 加密 Short Trend L/S | $4,950.43 | $-49.57 | -0.99% | -0.99% | $3.38 | 45% | $7,246.61 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 14 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,977.87 | $-22.13 | -1.11% | -1.11% | $4.01 | 0% | $1,802.55 | L0.22xput46295 | 0 |
| 15 | 10 波动率目标 Vol Target | $4,940.99 | $-59.01 | -1.18% | -1.18% | $3.47 | 0% | $4,940.99 | cash | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,924.16 | $-75.84 | -1.52% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 17 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 18 | 6 布林带突破 Bollinger Breakout | $4,890.09 | $-109.91 | -2.20% | -2.20% | $14.36 | 35% | $3,177.66 | ETH-USD +35% | 1 |

Prices: BTC-USD 47,067.4100, ETH-USD 1,519.1500, SOL-USD 59.3000, XRP-USD 0.7725, DOGE-USD 0.0495, ADA-USD 0.1271, LINK-USD 7.7080, AVAX-USD 5.7710, LTC-USD 42.2130, DOT-USD 0.5541

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
