# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-28T03:03:11+00:00 | Runs: 28 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,141.58**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,141.58 | $+141.58 | +2.83% | -0.88% | $23.35 | 35% | $3,346.18 | DOT-USD +35% | 0 |
| 2 | 8 网格低吸 Grid-Lite | $5,084.85 | $+84.85 | +1.70% | -1.40% | $37.47 | 45% | $2,711.02 | DOGE-USD +4%, ADA-USD +13%, AVAX-USD +14%, DOT-USD +15% | 2 |
| 3 | 9 定投趋势 DCA | $5,084.08 | $+84.08 | +1.68% | -1.77% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,021.56 | $+21.56 | +1.08% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,047.61 | $+47.61 | +0.95% | -0.36% | $8.09 | 45% | $5,119.61 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 6 | 5 MACD趋势 | $5,038.62 | $+38.62 | +0.77% | -2.18% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,974.00 | $-26.00 | -0.52% | -2.55% | $3.38 | 45% | $7,246.34 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,983.58 | $-16.42 | -0.82% | -1.76% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 4 EMA金叉 EMA Cross | $4,903.05 | $-96.95 | -1.94% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 15 | 10 波动率目标 Vol Target | $4,882.36 | $-117.64 | -2.35% | -2.35% | $13.76 | 0% | $4,882.36 | cash | 0 |
| 16 | 6 布林带突破 Bollinger Breakout | $4,881.31 | $-118.69 | -2.37% | -2.37% | $37.33 | 35% | $3,172.02 | ETH-USD +35% | 2 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,932.83 | $-67.17 | -3.36% | -3.36% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,917.63 | $-82.37 | -4.12% | -4.12% | $6.51 | 0% | $1,917.63 | cash | 0 |

Prices: BTC-USD 48,545.9100, ETH-USD 1,558.9500, SOL-USD 59.1000, XRP-USD 0.7795, DOGE-USD 0.0475, ADA-USD 0.1229, LINK-USD 7.6370, AVAX-USD 5.6310, LTC-USD 41.6990, DOT-USD 0.5269

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
