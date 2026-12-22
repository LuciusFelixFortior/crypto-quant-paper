# Crypto Quant 数字货币十策略模拟盘

- Updated (UTC): 2026-12-22T16:05:13+00:00 | Runs: 4 | Inception: 2026-12-21T18:36:37.769651+00:00
- 10 strategies x $5,000 paper. Leader: **7 RSI均值回归 $5,006.83**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 7 RSI均值回归 | $5,006.83 | $+6.83 | +0.14% | -0.08% | $4.39 | 42% | $2,789.41 | BTC-USD +20%, SOL-USD +8%, XRP-USD +15% | 0 |
| 2 | 8 网格低吸 Grid-Lite | $5,003.90 | $+3.90 | +0.08% | -0.07% | $5.18 | 45% | $2,745.48 | BTC-USD +20%, SOL-USD +2%, XRP-USD +8%, ADA-USD +4%, AVAX-USD +5%, DOT-USD +6% | 4 |
| 3 | 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 4 | 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 5 | 3 动量轮动 Momentum | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 6 | 4 EMA金叉 EMA Cross | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 6 布林带突破 Bollinger Breakout | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 10 波动率目标 Vol Target | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 9 定投趋势 DCA | $4,996.21 | $-3.79 | -0.08% | -0.16% | $3.57 | 48% | $2,619.43 | BTC-USD +20%, ETH-USD +3%, SOL-USD +3%, XRP-USD +3%, DOGE-USD +3%, ADA-USD +3%, LINK-USD +3%, AVAX-USD +3%, LTC-USD +3%, DOT-USD +3% | 0 |
| 10 | 5 MACD趋势 | $4,967.58 | $-32.42 | -0.65% | -0.65% | $5.60 | 45% | $2,738.66 | ETH-USD +8%, SOL-USD +8%, DOGE-USD +8%, LINK-USD +8%, LTC-USD +8%, DOT-USD +8% | 0 |

Prices: BTC-USD 45,516.5900, ETH-USD 1,474.2800, SOL-USD 57.5900, XRP-USD 0.7442, DOGE-USD 0.0476, ADA-USD 0.1238, LINK-USD 7.5720, AVAX-USD 5.6070, LTC-USD 42.0850, DOT-USD 0.5237

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
