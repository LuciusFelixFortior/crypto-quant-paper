# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-23T15:26:59+00:00 | Runs: 8 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **8 网格低吸 Grid-Lite $5,099.89**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 8 网格低吸 Grid-Lite | $5,099.89 | $+99.89 | +2.00% | -0.19% | $22.06 | 45% | $2,685.14 | XRP-USD +17%, ADA-USD +9%, AVAX-USD +15%, DOT-USD +4% | 4 |
| 2 | 7 RSI均值回归 | $5,068.22 | $+68.22 | +1.36% | -0.88% | $11.53 | 42% | $2,681.38 | BTC-USD +20%, SOL-USD +8%, XRP-USD +10%, ADA-USD +5% | 1 |
| 3 | 9 定投趋势 DCA | $5,025.93 | $+25.93 | +0.52% | -1.66% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 5 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 7 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 11 做空动量多空 加密 Short Momentum L/S | $4,996.81 | $-3.19 | -0.06% | -0.06% | $3.19 | 45% | $5,121.81 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 4 |
| 9 | 12 做空趋势多空 加密 Short Trend L/S | $4,996.63 | $-3.37 | -0.07% | -0.07% | $3.38 | 45% | $7,246.63 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 10 |
| 10 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,998.13 | $-1.87 | -0.09% | -0.09% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 2 |
| 11 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,996.01 | $-3.99 | -0.20% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 4 |
| 12 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,995.99 | $-4.01 | -0.20% | -0.20% | $4.01 | 0% | $1,802.55 | L0.22xput46295 | 1 |
| 13 | 18 期权买跨式 Long Straddle $2,000 | $1,995.92 | $-4.08 | -0.20% | -0.20% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 2 |
| 14 | 5 MACD趋势 | $4,968.96 | $-31.04 | -0.62% | -2.18% | $7.67 | 45% | $2,108.92 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, DOGE-USD +5%, LINK-USD +5%, DOT-USD +5% | 0 |
| 15 | 10 波动率目标 Vol Target | $4,940.99 | $-59.01 | -1.18% | -1.18% | $3.47 | 0% | $4,940.99 | cash | 0 |
| 16 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 17 | 4 EMA金叉 EMA Cross | $4,894.14 | $-105.86 | -2.12% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 18 | 6 布林带突破 Bollinger Breakout | $4,892.66 | $-107.34 | -2.15% | -2.15% | $11.79 | 0% | $4,892.66 | cash | 1 |

Prices: BTC-USD 46,294.7900, ETH-USD 1,490.6900, SOL-USD 58.2000, XRP-USD 0.7565, DOGE-USD 0.0484, ADA-USD 0.1247, LINK-USD 7.5710, AVAX-USD 5.6140, LTC-USD 41.4820, DOT-USD 0.5410

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
