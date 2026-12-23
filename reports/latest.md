# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-23T01:34:01+00:00 | Runs: 6 | Inception: 2026-12-21T18:36:37.769651+00:00
- 10 strategies x $5,000 paper. Leader: **7 RSI均值回归 $5,112.99**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,112.99 | $+112.99 | +2.26% | -0.08% | $7.88 | 0% | $5,112.99 | cash | 0 |
| 2 | 8 网格低吸 Grid-Lite | $5,103.00 | $+103.00 | +2.06% | -0.12% | $11.23 | 35% | $3,197.14 | XRP-USD +35% | 1 |
| 3 | 9 定投趋势 DCA | $5,068.51 | $+68.51 | +1.37% | -0.82% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 5 MACD趋势 | $5,023.89 | $+23.89 | +0.48% | -1.09% | $5.60 | 45% | $2,738.66 | ETH-USD +8%, SOL-USD +8%, DOGE-USD +8%, LINK-USD +8%, LTC-USD +8%, DOT-USD +8% | 0 |
| 5 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 10 波动率目标 Vol Target | $4,940.99 | $-59.01 | -1.18% | -1.18% | $3.47 | 0% | $4,940.99 | cash | 1 |
| 8 | 6 布林带突破 Bollinger Breakout | $4,935.99 | $-64.01 | -1.28% | -1.28% | $6.66 | 0% | $4,935.99 | cash | 4 |
| 9 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 1 |
| 10 | 4 EMA金叉 EMA Cross | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 1 |

Prices: BTC-USD 47,221.6400, ETH-USD 1,520.3100, SOL-USD 58.9500, XRP-USD 0.7672, DOGE-USD 0.0498, ADA-USD 0.1266, LINK-USD 7.7140, AVAX-USD 5.7250, LTC-USD 41.5710, DOT-USD 0.5468

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
