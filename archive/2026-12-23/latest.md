# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-23T07:50:49+00:00 | Runs: 7 | Inception: 2026-12-21T18:36:37.769651+00:00
- 10 strategies x $5,000 paper. Leader: **7 RSI均值回归 $5,109.73**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,109.73 | $+109.73 | +2.19% | -0.08% | $11.14 | 42% | $2,936.71 | BTC-USD +20%, SOL-USD +10%, XRP-USD +12% | 3 |
| 2 | 8 网格低吸 Grid-Lite | $5,109.59 | $+109.59 | +2.19% | -0.12% | $16.61 | 35% | $3,200.38 | DOT-USD +35% | 2 |
| 3 | 9 定投趋势 DCA | $5,068.97 | $+68.97 | +1.38% | -0.82% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 4 | 5 MACD趋势 | $5,018.03 | $+18.03 | +0.36% | -1.21% | $7.67 | 45% | $2,108.92 | BTC-USD +20%, ETH-USD +5%, SOL-USD +5%, DOGE-USD +5%, LINK-USD +5%, DOT-USD +5% | 2 |
| 5 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 10 波动率目标 Vol Target | $4,940.99 | $-59.01 | -1.18% | -1.18% | $3.47 | 0% | $4,940.99 | cash | 0 |
| 8 | 6 布林带突破 Bollinger Breakout | $4,933.40 | $-66.60 | -1.33% | -1.33% | $9.26 | 35% | $3,205.80 | ETH-USD +35% | 1 |
| 9 | 3 动量轮动 Momentum | $4,912.86 | $-87.14 | -1.74% | -1.74% | $5.13 | 0% | $4,912.86 | cash | 0 |
| 10 | 4 EMA金叉 EMA Cross | $4,910.28 | $-89.72 | -1.79% | -1.79% | $7.71 | 35% | $3,190.78 | LTC-USD +35% | 1 |

Prices: BTC-USD 47,279.2600, ETH-USD 1,524.4000, SOL-USD 59.0000, XRP-USD 0.7723, DOGE-USD 0.0494, ADA-USD 0.1267, LINK-USD 7.6820, AVAX-USD 5.7090, LTC-USD 41.8750, DOT-USD 0.5418

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
