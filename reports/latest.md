# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-31T09:51:44+00:00 | Runs: 39 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **9 定投趋势 DCA $5,159.09**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 9 定投趋势 DCA | $5,159.09 | $+159.09 | +3.18% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 2 | 7 RSI均值回归 | $5,133.75 | $+133.75 | +2.68% | -1.01% | $40.12 | 42% | $2,950.52 | AVAX-USD +21%, DOT-USD +21% | 2 |
| 3 | 8 网格低吸 Grid-Lite | $5,124.40 | $+124.40 | +2.49% | -2.40% | $45.02 | 45% | $2,695.52 | XRP-USD +21%, AVAX-USD +19%, DOT-USD +5% | 4 |
| 4 | 5 MACD趋势 | $5,113.66 | $+113.66 | +2.27% | -3.12% | $10.56 | 45% | $2,494.90 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, ADA-USD +5%, LINK-USD +5%, DOT-USD +5% | 2 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,080.43 | $+80.43 | +1.61% | -0.36% | $9.32 | 45% | $5,059.17 | BTC-USD +20%, ETH-USD +1%, LINK-USD -8%, AVAX-USD -8%, LTC-USD +1%, DOT-USD -8% | 2 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,018.62 | $+18.62 | +0.93% | -1.14% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,927.50 | $-72.50 | -1.45% | -2.55% | $3.38 | 45% | $7,246.14 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 13 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,952.37 | $-47.63 | -2.38% | -2.38% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 14 | 10 波动率目标 Vol Target | $4,868.44 | $-131.56 | -2.63% | -2.63% | $18.87 | 48% | $2,554.72 | ETH-USD +24%, LTC-USD +24% | 2 |
| 15 | 18 期权买跨式 Long Straddle $2,000 | $1,934.17 | $-65.83 | -3.29% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,818.58 | $-181.42 | -3.63% | -3.67% | $12.69 | 35% | $3,131.19 | ETH-USD +35% | 1 |
| 17 | 6 布林带突破 Bollinger Breakout | $4,779.07 | $-220.93 | -4.42% | -4.42% | $56.23 | 45% | $2,744.94 | BTC-USD +22%, ETH-USD +22% | 2 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 50,840.4800, ETH-USD 1,633.4200, SOL-USD 60.5400, XRP-USD 0.7591, DOGE-USD 0.0479, ADA-USD 0.1294, LINK-USD 7.6980, AVAX-USD 5.6810, LTC-USD 41.4180, DOT-USD 0.5480

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
