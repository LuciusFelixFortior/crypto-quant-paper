# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2027-01-01T19:02:59+00:00 | Runs: 44 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,106.15**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,106.15 | $+106.15 | +2.12% | -2.29% | $44.77 | 42% | $2,767.53 | LINK-USD +8%, AVAX-USD +13%, LTC-USD +6%, DOT-USD +16% | 1 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,037.92 | $+37.92 | +1.90% | -1.14% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 3 | 9 定投趋势 DCA | $5,090.20 | $+90.20 | +1.80% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 8 网格低吸 Grid-Lite | $5,087.57 | $+87.57 | +1.75% | -2.40% | $50.81 | 45% | $2,863.43 | XRP-USD +10%, DOGE-USD +10%, LINK-USD +2%, AVAX-USD +7%, LTC-USD +8%, DOT-USD +9% | 2 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,064.14 | $+64.14 | +1.28% | -0.61% | $10.53 | 45% | $5,138.86 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 6 | 5 MACD趋势 | $5,041.99 | $+41.99 | +0.84% | -3.12% | $12.07 | 45% | $2,487.54 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, ADA-USD +5%, LINK-USD +5%, DOT-USD +5% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,974.72 | $-25.28 | -0.51% | -2.55% | $3.38 | 45% | $7,246.05 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,981.25 | $-18.75 | -0.94% | -2.38% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,768.45 | $-231.55 | -4.63% | -4.63% | $29.75 | 35% | $3,100.23 | ETH-USD +35% | 0 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,905.87 | $-94.13 | -4.71% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,758.81 | $-241.19 | -4.82% | -4.82% | $17.64 | 35% | $3,093.96 | ETH-USD +35% | 0 |
| 17 | 6 布林带突破 Bollinger Breakout | $4,693.51 | $-306.49 | -6.13% | -6.16% | $64.81 | 35% | $3,049.93 | ETH-USD +35% | 2 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 48,905.1900, ETH-USD 1,610.6400, SOL-USD 60.5200, XRP-USD 0.7493, DOGE-USD 0.0460, ADA-USD 0.1272, LINK-USD 7.5150, AVAX-USD 5.6460, LTC-USD 40.4180, DOT-USD 0.5324

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
