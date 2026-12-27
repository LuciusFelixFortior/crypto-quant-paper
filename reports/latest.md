# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-27T14:59:32+00:00 | Runs: 25 | Inception: 2026-12-21T18:36:37.769651+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **9 定投趋势 DCA $5,145.96**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 9 定投趋势 DCA | $5,145.96 | $+145.96 | +2.92% | -1.66% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 2 | 7 RSI均值回归 | $5,135.78 | $+135.78 | +2.72% | -0.88% | $17.91 | 35% | $3,337.31 | DOT-USD +35% | 1 |
| 3 | 8 网格低吸 Grid-Lite | $5,127.40 | $+127.40 | +2.55% | -0.68% | $32.90 | 45% | $2,663.50 | ADA-USD +6%, AVAX-USD +6%, DOT-USD +33% | 2 |
| 4 | 5 MACD趋势 | $5,108.79 | $+108.79 | +2.18% | -2.18% | $8.63 | 45% | $2,234.50 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, XRP-USD +5%, DOGE-USD +5%, LINK-USD +5% | 0 |
| 5 | 11 做空动量多空 加密 Short Momentum L/S | $5,051.83 | $+51.83 | +1.04% | -0.36% | $6.87 | 45% | $5,049.56 | BTC-USD +20%, ETH-USD +1%, LINK-USD -8%, AVAX-USD -8%, LTC-USD +1%, DOT-USD -8% | 2 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,016.37 | $+16.37 | +0.82% | -0.20% | $3.99 | 0% | $2,143.55 | S0.40xput43980, L0.40xput41665, S0.40xcall48610, L0.40xcall50924 | 0 |
| 7 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 11 | 6 布林带突破 Bollinger Breakout | $4,945.02 | $-54.98 | -1.10% | -2.20% | $29.76 | 45% | $2,824.27 | BTC-USD +22%, ETH-USD +22% | 2 |
| 12 | 4 EMA金叉 EMA Cross | $4,943.09 | $-56.91 | -1.14% | -2.12% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 0 |
| 13 | 10 波动率目标 Vol Target | $4,924.57 | $-75.43 | -1.51% | -1.51% | $11.23 | 35% | $3,200.06 | LTC-USD +35% | 1 |
| 14 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,969.17 | $-30.83 | -1.54% | -1.54% | $1.87 | 0% | $2,065.51 | S0.40xcall48610, L0.40xcall50924 | 0 |
| 15 | 12 做空趋势多空 加密 Short Trend L/S | $4,918.43 | $-81.57 | -1.63% | -2.55% | $3.38 | 45% | $7,246.37 | BTC-USD -4%, ETH-USD -4%, SOL-USD -4%, XRP-USD -4%, DOGE-USD -4%, ADA-USD -4%, LINK-USD -4%, AVAX-USD -4%, LTC-USD -4%, DOT-USD -4% | 0 |
| 16 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 17 | 18 期权买跨式 Long Straddle $2,000 | $1,945.31 | $-54.69 | -2.73% | -2.92% | $4.08 | 0% | $1,798.87 | L0.11xcall46295, L0.11xput46295 | 0 |
| 18 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,917.63 | $-82.37 | -4.12% | -4.12% | $6.51 | 0% | $1,917.63 | cash | 0 |

Prices: BTC-USD 49,817.0800, ETH-USD 1,592.8100, SOL-USD 60.3900, XRP-USD 0.8029, DOGE-USD 0.0485, ADA-USD 0.1262, LINK-USD 7.8610, AVAX-USD 5.7700, LTC-USD 42.6740, DOT-USD 0.5375

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
