# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2027-01-02T00:41:41+00:00 | Runs: 45 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **17 期权铁鹰卖方 Iron Condor $2,000 $2,041.87**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,041.87 | $+41.87 | +2.09% | -1.14% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 2 | 12 做空趋势多空 加密 Short Trend L/S | $5,094.36 | $+94.36 | +1.89% | -2.55% | $3.38 | 45% | $7,246.04 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 3 | 11 做空动量多空 加密 Short Momentum L/S | $5,076.10 | $+76.10 | +1.52% | -0.61% | $10.53 | 45% | $5,138.86 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 4 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,011.91 | $+11.91 | +0.60% | -2.38% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 5 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 9 | 7 RSI均值回归 | $4,974.88 | $-25.12 | -0.50% | -3.44% | $44.77 | 42% | $2,767.53 | LINK-USD +9%, AVAX-USD +12%, LTC-USD +8%, DOT-USD +13% | 0 |
| 10 | 8 网格低吸 Grid-Lite | $4,968.37 | $-31.63 | -0.63% | -3.66% | $52.58 | 45% | $2,551.34 | XRP-USD +8%, DOGE-USD +8%, ADA-USD +8%, LINK-USD +8%, AVAX-USD +8%, LTC-USD +8% | 3 |
| 11 | 9 定投趋势 DCA | $4,964.92 | $-35.08 | -0.70% | -4.07% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 12 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 13 | 5 MACD趋势 | $4,908.71 | $-91.29 | -1.83% | -4.45% | $12.96 | 45% | $2,587.93 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, ADA-USD +5%, DOT-USD +5% | 2 |
| 14 | 18 期权买跨式 Long Straddle $2,000 | $1,898.38 | $-101.62 | -5.08% | -5.08% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 15 | 10 波动率目标 Vol Target | $4,680.33 | $-319.67 | -6.39% | -6.39% | $32.13 | 0% | $4,680.33 | cash | 1 |
| 16 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,868.89 | $-131.11 | -6.56% | -6.56% | $17.73 | 0% | $1,684.86 | L0.35xput46583 | 1 |
| 17 | 4 EMA金叉 EMA Cross | $4,670.86 | $-329.14 | -6.58% | -6.58% | $20.01 | 0% | $4,670.86 | cash | 1 |
| 18 | 6 布林带突破 Bollinger Breakout | $4,606.69 | $-393.31 | -7.87% | -7.87% | $67.14 | 0% | $4,606.69 | cash | 1 |

Prices: BTC-USD 46,582.7900, ETH-USD 1,527.8500, SOL-USD 57.2900, XRP-USD 0.7185, DOGE-USD 0.0434, ADA-USD 0.1202, LINK-USD 7.0950, AVAX-USD 5.3060, LTC-USD 38.5280, DOT-USD 0.5015

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
