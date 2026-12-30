# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-30T16:07:03+00:00 | Runs: 36 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,137.03**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,137.03 | $+137.03 | +2.74% | -1.01% | $36.84 | 0% | $5,137.03 | cash | 0 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,037.89 | $+37.89 | +1.89% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 3 | 9 定投趋势 DCA | $5,078.61 | $+78.61 | +1.57% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 8 网格低吸 Grid-Lite | $5,070.83 | $+70.83 | +1.42% | -2.40% | $41.30 | 45% | $2,571.71 | XRP-USD +9%, DOGE-USD +6%, ADA-USD +3%, AVAX-USD +9%, LTC-USD +9%, DOT-USD +8% | 0 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,070.66 | $+70.66 | +1.41% | -0.36% | $8.09 | 45% | $5,119.53 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 6 | 5 MACD趋势 | $5,029.25 | $+29.25 | +0.58% | -3.12% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,991.54 | $-8.46 | -0.17% | -2.55% | $3.38 | 45% | $7,246.18 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,981.31 | $-18.69 | -0.93% | -1.76% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,882.36 | $-117.64 | -2.35% | -2.35% | $13.76 | 0% | $4,882.36 | cash | 0 |
| 15 | 4 EMA金叉 EMA Cross | $4,821.11 | $-178.89 | -3.58% | -3.67% | $10.16 | 0% | $4,821.11 | cash | 0 |
| 16 | 6 布林带突破 Bollinger Breakout | $4,805.57 | $-194.43 | -3.89% | -3.89% | $48.88 | 35% | $3,122.73 | ETH-USD +35% | 1 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,905.92 | $-94.08 | -4.70% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 48,890.2000, ETH-USD 1,576.3400, SOL-USD 59.8500, XRP-USD 0.7489, DOGE-USD 0.0464, ADA-USD 0.1248, LINK-USD 7.4760, AVAX-USD 5.5980, LTC-USD 39.8120, DOT-USD 0.5322

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
