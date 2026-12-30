# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-30T22:03:33+00:00 | Runs: 37 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,137.03**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,137.03 | $+137.03 | +2.74% | -1.01% | $36.84 | 0% | $5,137.03 | cash | 0 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,038.66 | $+38.66 | +1.93% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 3 | 11 做空动量多空 加密 Short Momentum L/S | $5,082.30 | $+82.30 | +1.65% | -0.36% | $8.09 | 45% | $5,119.52 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 4 | 9 定投趋势 DCA | $5,064.47 | $+64.47 | +1.29% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 5 | 8 网格低吸 Grid-Lite | $5,045.27 | $+45.27 | +0.91% | -2.40% | $41.30 | 45% | $2,571.71 | XRP-USD +8%, DOGE-USD +7%, ADA-USD +5%, AVAX-USD +8%, LTC-USD +8%, DOT-USD +8% | 0 |
| 6 | 5 MACD趋势 | $5,013.56 | $+13.56 | +0.27% | -3.12% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 7 | 12 做空趋势多空 加密 Short Trend L/S | $5,011.05 | $+11.05 | +0.22% | -2.55% | $3.38 | 45% | $7,246.17 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 8 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,982.12 | $-17.88 | -0.89% | -1.76% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,882.36 | $-117.64 | -2.35% | -2.35% | $13.76 | 0% | $4,882.36 | cash | 0 |
| 15 | 4 EMA金叉 EMA Cross | $4,821.11 | $-178.89 | -3.58% | -3.67% | $10.16 | 0% | $4,821.11 | cash | 0 |
| 16 | 6 布林带突破 Bollinger Breakout | $4,793.85 | $-206.15 | -4.12% | -4.12% | $51.39 | 0% | $4,793.85 | cash | 1 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,904.87 | $-95.13 | -4.76% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 48,841.8700, ETH-USD 1,567.7200, SOL-USD 59.0200, XRP-USD 0.7457, DOGE-USD 0.0459, ADA-USD 0.1234, LINK-USD 7.4310, AVAX-USD 5.5270, LTC-USD 39.4570, DOT-USD 0.5254

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
