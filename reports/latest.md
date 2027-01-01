# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2027-01-01T11:41:44+00:00 | Runs: 43 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,107.63**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,107.63 | $+107.63 | +2.15% | -2.29% | $44.52 | 42% | $2,935.80 | LINK-USD +7%, AVAX-USD +14%, LTC-USD +9%, DOT-USD +13% | 4 |
| 2 | 9 定投趋势 DCA | $5,106.22 | $+106.22 | +2.12% | -2.81% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 3 | 8 网格低吸 Grid-Lite | $5,086.47 | $+86.47 | +1.73% | -2.40% | $50.16 | 45% | $2,818.05 | XRP-USD +11%, DOGE-USD +7%, AVAX-USD +10%, LTC-USD +12%, DOT-USD +5% | 3 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,032.86 | $+32.86 | +1.64% | -1.14% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,077.78 | $+77.78 | +1.56% | -0.36% | $10.53 | 45% | $5,138.87 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 6 | 5 MACD趋势 | $5,062.29 | $+62.29 | +1.25% | -3.12% | $12.07 | 45% | $2,487.54 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, ADA-USD +5%, LINK-USD +5%, DOT-USD +5% | 2 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,966.96 | $-33.04 | -0.66% | -2.55% | $3.38 | 45% | $7,246.07 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,972.57 | $-27.43 | -1.37% | -2.38% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 18 期权买跨式 Long Straddle $2,000 | $1,912.73 | $-87.27 | -4.36% | -4.89% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 15 | 10 波动率目标 Vol Target | $4,770.93 | $-229.07 | -4.58% | -4.58% | $29.75 | 35% | $3,100.23 | ETH-USD +35% | 1 |
| 16 | 4 EMA金叉 EMA Cross | $4,761.28 | $-238.72 | -4.77% | -4.77% | $17.64 | 35% | $3,093.96 | ETH-USD +35% | 1 |
| 17 | 6 布林带突破 Bollinger Breakout | $4,709.58 | $-290.42 | -5.81% | -6.16% | $62.37 | 45% | $2,587.94 | BTC-USD +22%, ETH-USD +22% | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,872.80 | $-127.20 | -6.36% | -6.36% | $13.82 | 0% | $1,872.80 | cash | 0 |

Prices: BTC-USD 49,468.7300, ETH-USD 1,613.0300, SOL-USD 60.7000, XRP-USD 0.7491, DOGE-USD 0.0465, ADA-USD 0.1280, LINK-USD 7.5460, AVAX-USD 5.6140, LTC-USD 39.9070, DOT-USD 0.5404

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
