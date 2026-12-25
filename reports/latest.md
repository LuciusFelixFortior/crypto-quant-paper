# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-25T20:27:32+00:00 | Runs: 17 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **8 网格低吸 Grid-Lite $5,155.52**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 8 网格低吸 Grid-Lite | $5,155.52 | $+155.52 | +3.11% | -0.19% | $25.58 | 0% | $5,032.70 | cash | 0 |
| 2 | 9 定投趋势 DCA | $5,149.74 | $+149.74 | +2.99% | -1.66% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 3 | 7 RSI均值回归 | $5,138.48 | $+138.48 | +2.77% | -0.88% | $15.22 | 0% | $5,138.48 | cash | 0 |
| 4 | 5 MACD趋势 | $5,111.56 | $+111.56 | +2.23% | -2.18% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,032.98 | $+32.98 | +0.66% | -0.36% | $5.64 | 45% | $5,114.78 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,011.01 | $+11.01 | +0.55% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 6 布林带突破 Bollinger Breakout | $4,946.01 | $-53.99 | -1.08% | -2.20% | $22.94 | 45% | $2,713.19 | BTC-USD +20%, ETH-USD +6%, SOL-USD +6%, XRP-USD +6%, LINK-USD +6% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,974.40 | $-25.60 | -1.28% | -1.45% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 10 波动率目标 Vol Target | $4,927.15 | $-72.85 | -1.46% | -1.46% | $8.65 | 0% | $4,927.15 | cash | 0 |
| 14 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 15 | 12 做空趋势多空 加密 Short Trend L/S | $4,900.96 | $-99.04 | -1.98% | -2.55% | $3.38 | 45% | $7,246.48 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 16 | 4 EMA金叉 EMA Cross | $4,898.78 | $-101.22 | -2.02% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,958.26 | $-41.74 | -2.09% | -2.27% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,917.63 | $-82.37 | -4.12% | -4.12% | $6.51 | 0% | $1,917.63 | cash | 0 |

Prices: BTC-USD 49,391.8500, ETH-USD 1,575.4100, SOL-USD 60.9100, XRP-USD 0.8145, DOGE-USD 0.0498, ADA-USD 0.1289, LINK-USD 7.8360, AVAX-USD 5.8950, LTC-USD 41.5950, DOT-USD 0.5551

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
