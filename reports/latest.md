# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-24T07:24:36+00:00 | Runs: 11 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **8 网格低吸 Grid-Lite $5,153.12**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 8 网格低吸 Grid-Lite | $5,153.12 | $+153.12 | +3.06% | -0.19% | $25.58 | 0% | $5,032.70 | cash | 0 |
| 2 | 7 RSI均值回归 | $5,138.48 | $+138.48 | +2.77% | -0.88% | $15.22 | 0% | $5,138.48 | cash | 3 |
| 3 | 9 定投趋势 DCA | $5,104.23 | $+104.23 | +2.08% | -1.66% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 5 MACD趋势 | $5,061.41 | $+61.41 | +1.23% | -2.18% | $7.67 | 45% | $2,108.92 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, DOGE-USD +5%, LINK-USD +5%, DOT-USD +5% | 0 |
| 5 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,010.89 | $+10.89 | +0.54% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 6 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 9 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 11 做空动量多空 加密 Short Momentum L/S | $4,990.17 | $-9.83 | -0.20% | -0.36% | $3.19 | 45% | $5,121.79 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 11 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,989.86 | $-10.14 | -0.51% | -0.51% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 12 | 10 波动率目标 Vol Target | $4,940.99 | $-59.01 | -1.18% | -1.18% | $3.47 | 0% | $4,940.99 | cash | 0 |
| 13 | 4 EMA金叉 EMA Cross | $4,930.89 | $-69.11 | -1.38% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 14 | 6 布林带突破 Bollinger Breakout | $4,921.91 | $-78.09 | -1.56% | -2.20% | $18.09 | 45% | $2,705.37 | ETH-USD +15%, DOGE-USD +15%, LINK-USD +15% | 3 |
| 15 | 12 做空趋势多空 加密 Short Trend L/S | $4,921.85 | $-78.15 | -1.56% | -1.56% | $3.38 | 45% | $7,246.58 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 16 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,954.51 | $-45.49 | -2.27% | -2.27% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,917.63 | $-82.37 | -4.12% | -4.12% | $6.51 | 0% | $1,917.63 | cash | 1 |

Prices: BTC-USD 47,748.2800, ETH-USD 1,550.6900, SOL-USD 59.7200, XRP-USD 0.7865, DOGE-USD 0.0500, ADA-USD 0.1285, LINK-USD 7.7920, AVAX-USD 5.8680, LTC-USD 42.3770, DOT-USD 0.5597

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
