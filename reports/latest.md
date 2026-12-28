# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-28T11:21:00+00:00 | Runs: 29 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **7 RSI均值回归 $5,103.76**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,103.76 | $+103.76 | +2.08% | -0.94% | $23.35 | 35% | $3,346.18 | DOT-USD +35% | 0 |
| 2 | 8 网格低吸 Grid-Lite | $5,063.98 | $+63.98 | +1.28% | -1.81% | $38.24 | 45% | $2,759.95 | XRP-USD +5%, DOGE-USD +5%, ADA-USD +8%, AVAX-USD +13%, LTC-USD +2%, DOT-USD +13% | 2 |
| 3 | 11 做空动量多空 加密 Short Momentum L/S | $5,063.84 | $+63.84 | +1.28% | -0.36% | $8.09 | 45% | $5,119.60 | BTC-USD +20%, ETH-USD +1%, SOL-USD +1%, AVAX-USD -8%, LTC-USD -8%, DOT-USD -8% | 0 |
| 4 | 9 定投趋势 DCA | $5,062.22 | $+62.22 | +1.24% | -2.19% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 5 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,022.50 | $+22.50 | +1.13% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 6 | 5 MACD趋势 | $5,013.52 | $+13.52 | +0.27% | -2.41% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 12 做空趋势多空 加密 Short Trend L/S | $4,999.93 | $-0.07 | -0.00% | -2.55% | $3.38 | 45% | $7,246.32 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 12 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,986.20 | $-13.80 | -0.69% | -1.76% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 13 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 14 | 10 波动率目标 Vol Target | $4,882.36 | $-117.64 | -2.35% | -2.35% | $13.76 | 0% | $4,882.36 | cash | 0 |
| 15 | 4 EMA金叉 EMA Cross | $4,857.76 | $-142.24 | -2.84% | -2.84% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 16 | 6 布林带突破 Bollinger Breakout | $4,855.92 | $-144.08 | -2.88% | -2.88% | $39.86 | 0% | $4,855.92 | cash | 1 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,930.61 | $-69.39 | -3.47% | -3.47% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,917.63 | $-82.37 | -4.12% | -4.12% | $6.51 | 0% | $1,917.63 | cash | 0 |

Prices: BTC-USD 48,319.5300, ETH-USD 1,538.1000, SOL-USD 58.8100, XRP-USD 0.7694, DOGE-USD 0.0472, ADA-USD 0.1235, LINK-USD 7.4900, AVAX-USD 5.5800, LTC-USD 40.5960, DOT-USD 0.5158

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
