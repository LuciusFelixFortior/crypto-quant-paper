# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-22T21:27:02+00:00 | Runs: 5 | Inception: 2026-12-21T18:36:37.769651+00:00
- 10 strategies x $5,000 paper. Leader: **7 RSI均值回归 $5,112.99**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,112.99 | $+112.99 | +2.26% | -0.08% | $7.88 | 0% | $5,112.99 | cash | 3 |
| 2 | 9 定投趋势 DCA | $5,110.62 | $+110.62 | +2.21% | -0.16% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 3 | 8 网格低吸 Grid-Lite | $5,108.94 | $+108.94 | +2.18% | -0.07% | $8.55 | 0% | $4,986.81 | cash | 5 |
| 4 | 5 MACD趋势 | $5,079.46 | $+79.46 | +1.59% | -0.65% | $5.60 | 45% | $2,738.66 | ETH-USD +8%, SOL-USD +8%, DOGE-USD +8%, LINK-USD +8%, LTC-USD +8%, DOT-USD +8% | 0 |
| 5 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 10 波动率目标 Vol Target | $4,998.22 | $-1.78 | -0.04% | -0.04% | $1.78 | 24% | $3,813.22 | LTC-USD +24% | 1 |
| 8 | 3 动量轮动 Momentum | $4,997.38 | $-2.62 | -0.05% | -0.05% | $2.62 | 35% | $3,247.38 | LTC-USD +35% | 1 |
| 9 | 4 EMA金叉 EMA Cross | $4,997.38 | $-2.62 | -0.05% | -0.05% | $2.62 | 35% | $3,247.38 | LTC-USD +35% | 1 |
| 10 | 6 布林带突破 Bollinger Breakout | $4,996.62 | $-3.38 | -0.07% | -0.07% | $3.38 | 45% | $2,746.62 | ETH-USD +11%, DOGE-USD +11%, LINK-USD +11%, LTC-USD +11% | 4 |

Prices: BTC-USD 47,797.3000, ETH-USD 1,534.8500, SOL-USD 60.5700, XRP-USD 0.7791, DOGE-USD 0.0511, ADA-USD 0.1287, LINK-USD 7.8790, AVAX-USD 5.7860, LTC-USD 43.6150, DOT-USD 0.5541

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
