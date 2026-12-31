# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-31T22:51:13+00:00 | Runs: 41 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **11 做空动量多空 加密 Short Momentum L/S $5,095.34**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 11 做空动量多空 加密 Short Momentum L/S | $5,095.34 | $+95.34 | +1.91% | -0.36% | $10.53 | 45% | $5,138.89 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 2 | 9 定投趋势 DCA | $5,093.86 | $+93.86 | +1.88% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 3 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,031.24 | $+31.24 | +1.56% | -1.14% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 4 | 7 RSI均值回归 | $5,057.87 | $+57.87 | +1.16% | -2.29% | $41.70 | 42% | $3,021.15 | AVAX-USD +19%, DOT-USD +24% | 2 |
| 5 | 8 网格低吸 Grid-Lite | $5,056.60 | $+56.60 | +1.13% | -2.40% | $48.87 | 45% | $2,906.61 | XRP-USD +9%, DOGE-USD +6%, ADA-USD +2%, AVAX-USD +9%, LTC-USD +9%, DOT-USD +9% | 1 |
| 6 | 5 MACD趋势 | $5,049.25 | $+49.25 | +0.99% | -3.12% | $11.30 | 45% | $2,485.48 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, ADA-USD +5%, LINK-USD +5% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,988.57 | $-11.43 | -0.23% | -2.55% | $3.38 | 45% | $7,246.10 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,970.81 | $-29.19 | -1.46% | -2.38% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,790.47 | $-209.53 | -4.19% | -4.19% | $24.75 | 35% | $3,112.93 | ETH-USD +35% | 1 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,915.16 | $-84.84 | -4.24% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,763.78 | $-236.22 | -4.72% | -4.72% | $15.14 | 0% | $4,763.78 | cash | 0 |
| 17 | 6 布林带突破 Bollinger Breakout | $4,707.94 | $-292.06 | -5.84% | -5.84% | $62.37 | 45% | $2,587.94 | BTC-USD +22%, ETH-USD +22% | 2 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 49,583.7200, ETH-USD 1,606.8200, SOL-USD 60.1300, XRP-USD 0.7422, DOGE-USD 0.0464, ADA-USD 0.1252, LINK-USD 7.4720, AVAX-USD 5.5400, LTC-USD 40.0380, DOT-USD 0.5240

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
