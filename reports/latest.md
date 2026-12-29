# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-29T20:02:41+00:00 | Runs: 33 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,132.24**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,132.24 | $+132.24 | +2.64% | -1.01% | $31.43 | 42% | $2,949.89 | LTC-USD +21%, DOT-USD +21% | 2 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,032.80 | $+32.80 | +1.64% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 3 | 11 做空动量多空 加密 Short Momentum L/S | $5,067.28 | $+67.28 | +1.35% | -0.36% | $8.09 | 45% | $5,119.56 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 4 | 8 网格低吸 Grid-Lite | $5,033.26 | $+33.26 | +0.67% | -2.40% | $41.04 | 45% | $2,745.42 | XRP-USD +8%, DOGE-USD +8%, ADA-USD +7%, AVAX-USD +8%, LTC-USD +6%, DOT-USD +8% | 0 |
| 5 | 12 做空趋势多空 加密 Short Trend L/S | $5,031.71 | $+31.71 | +0.63% | -2.55% | $3.38 | 45% | $7,246.23 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 6 | 9 定投趋势 DCA | $5,030.46 | $+30.46 | +0.61% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,994.38 | $-5.62 | -0.28% | -1.76% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 12 | 5 MACD趋势 | $4,977.03 | $-22.97 | -0.46% | -3.12% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,882.36 | $-117.64 | -2.35% | -2.35% | $13.76 | 0% | $4,882.36 | cash | 0 |
| 15 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,932.16 | $-67.84 | -3.39% | -4.32% | $10.54 | 0% | $1,723.69 | L0.36xput48284 | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,821.11 | $-178.89 | -3.58% | -3.67% | $10.16 | 0% | $4,821.11 | cash | 0 |
| 17 | 6 布林带突破 Bollinger Breakout | $4,808.09 | $-191.91 | -3.84% | -3.84% | $46.35 | 0% | $4,808.09 | cash | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,912.48 | $-87.52 | -4.38% | -4.38% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |

Prices: BTC-USD 47,787.3000, ETH-USD 1,528.7000, SOL-USD 58.8500, XRP-USD 0.7467, DOGE-USD 0.0459, ADA-USD 0.1220, LINK-USD 7.3750, AVAX-USD 5.5010, LTC-USD 39.5290, DOT-USD 0.5158

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
