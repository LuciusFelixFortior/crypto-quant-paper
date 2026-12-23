# Crypto Quant 数字货币十策略模拟盘

数字货币：比特币为主（BTC 趋势门控+最低仓位锚），标的按主流交易量/市值排前10；策略用世界主流前10。每策略独立 $5,000，现货只做多。

## 规则（预先写死，不临场改）
- **10 个策略，每策略独立起始 $5,000**（本库共 $50,000 模拟资金），纯模拟，不连券商/交易所、不下真单、不动真钱、无 API key。
- 标的（10 个）：BTC-USD, ETH-USD, SOL-USD, XRP-USD, DOGE-USD, ADA-USD, LINK-USD, AVAX-USD, LTC-USD, DOT-USD
- BTC 低于50日趋势时全盘仓位减半；BTC 入选时仓位不低于20%。无杠杆、无合约、无做空。
- 信号用已完成日线（无未来函数），GitHub Actions **每15分钟**跑一次（`*/15 * * * *` UTC，可能延迟几分钟）；单标的上限35%（余下现金）；目标仓位变化 ≥3% 才调仓，单边成本 15 bps 已扣。
- 记账：`state.json`（10 账户状态）、`ledger.csv`（逐策略净值流水）、`trades.csv`（逐笔成交）、`reports/latest.md`（排行榜），每次跑完自动提交回仓库。
- **谁挣钱谁当主力**：满 20 个前向交易日后净值最高者为主力，挑战者须高出 2% 才换主力；亏钱的改策略并记录原因，不改历史账。历史回测只作参考，前向净值才算数。

## 10 策略
| 策略 | 类型 | 参数 |
|---|---|---|
| 1 双均线趋势 Dual MA | dual_ma | {"fast": 20, "slow": 60, "top_n": 6, "gross": 0.95} |
| 2 唐奇安通道 Donchian | breakout | {"window": 40, "top_n": 5, "gross": 0.95} |
| 3 动量轮动 Momentum | momentum | {"window": 50, "mom": 30, "top_n": 4, "gross": 0.95} |
| 4 EMA金叉 EMA Cross | ema_cross | {"fast": 12, "slow": 26, "top_n": 6, "gross": 0.95} |
| 5 MACD趋势 | macd | {"top_n": 6, "gross": 0.9} |
| 6 布林带突破 Bollinger Breakout | bollinger_breakout | {"window": 20, "top_n": 5, "gross": 0.9} |
| 7 RSI均值回归 | rsi_reversion | {"window": 14, "top_n": 4, "gross": 0.85, "proportional": true, "min_score": 0.1} |
| 8 网格低吸 Grid-Lite | grid | {"window": 20, "top_n": 6, "gross": 0.9, "proportional": true, "min_score": 0.05} |
| 9 定投趋势 DCA | dca | {"window": 50, "gross": 0.95} |
| 10 波动率目标 Vol Target | vol_target | {"window": 50, "gross": 0.95, "target_vol": 0.4} |

## 本地跑
```bash
python3 -m unittest test_paper -v
python3 paper.py
```
零依赖（Python 标准库），数据源 Yahoo Finance 免费日线，无需 API key。

## 上 GitHub Actions（免费）
1. 建公开仓库 `crypto-quant-paper`（勾 Add README），把本目录文件推上去。
2. 仓库 Actions 页新建 workflow，把 `.github/workflows/paper.yml` 内容贴进去提交（App 无 workflows 权限，必须本人贴一次）。
3. 点 Run workflow 立刻跑第一次；之后每15分钟自动跑、自动提交账本。公开仓 Actions 免费。

## 免责
公开理念的量化近似，非命名投资人本人公式，无背书。模拟收益不代表实盘。实盘须另行明确授权。


## 今日数据快照（2026-12-22）

数据时间 2026-12-22T08:29:26+00:00（UTC，北京时间 +8 小时），前向模拟第 3 轮，每策略起始 $5,000。
下表为该时点净值/盈亏快照；实时数据以 `reports/latest.md` 与 `ledger.csv` 为准（GitHub Actions 每15分钟更新，历史账本不改）。

| 策略 | 净值 | 盈亏 | 收益 |
|---|---|---|---|
| 1 双均线趋势 Dual MA | $5,000.00 | $+0.00 | +0.00% |
| 2 唐奇安通道 Donchian | $5,000.00 | $+0.00 | +0.00% |
| 3 动量轮动 Momentum | $5,000.00 | $+0.00 | +0.00% |
| 4 EMA金叉 EMA Cross | $5,000.00 | $+0.00 | +0.00% |
| 6 布林带突破 Bollinger Breakout | $5,000.00 | $+0.00 | +0.00% |
| 10 波动率目标 Vol Target | $5,000.00 | $+0.00 | +0.00% |
| 7 RSI均值回归 | $4,996.93 | $-3.07 | -0.06% |
| 8 网格低吸 Grid-Lite | $4,996.70 | $-3.30 | -0.07% |
| 9 定投趋势 DCA | $4,991.96 | $-8.04 | -0.16% |
| 5 MACD趋势 | $4,967.55 | $-32.45 | -0.65% |

## 风险分析（新增 analytics.py）

- `python3 analytics.py` 或 `python3 paper.py --analytics`：离线读 `ledger.csv`/`trades.csv`，输出每策略盈亏、最大回撤（峰值含 $5,000 起点）、当前回撤、每步 Sharpe/Sortino（按记账步长，不年化，避免误导）、累计费用、成交笔数。
- `python3 paper.py --check`：离线校验配置（10 策略、标的、费用），不联网、不交易。
- 排行榜 `reports/latest.md` 新增列：盈亏、最大回撤、累计费用、目标总敞口。数字货币24小时交易、波动远高于股票：回撤与费用占比要一起看，BTC门控减仓时总敞口会减半。
- 测试：`python3 -m unittest test_paper test_analytics -v`（零依赖，标准库）。
- 仍是纯模拟：不连券商/交易所、不下真单、无 API key；实盘不在本仓库范围内。


## 2026-12-23 新增：做空 + 期权（$2,000）+ 今日存档

- 新增 8 策略（原 10 策略与历史账本不动）：11 做空动量多空、12 做空趋势多空（各 $5,000 模拟，单标的 ±35% 上限、总敞口 ≤90%、借券成本按 1%/年代理扣除）；13 买 Call、14 买 Put、15 卖 Put 价差、16 卖 Call 价差（期权做空）、17 铁鹰卖方、18 买跨式（各 **$2,000** 模拟）。
- 期权为合成 Black-Scholes 定价（标的 BTC-USD，已实现波动率、30 天到期、≤7 天滚动、分数合约 0.01 步进以适配 $2,000 账户），无期权链数据、无 API key；卖方只做**有保护价差/铁鹰**，最大亏损封顶（保证金占用 ≤50%），绝不裸卖。
- 外汇库原 10 策略本就多空，本次再加 2 个显式做空策略与 6 个外汇期权合成策略；其余四库（价值/成长/宏观/加密）同样全部加做空与期权。
- 排行榜按收益率排序（$5,000 与 $2,000 账户混排可比）。
- **风险门槛**：以上全部纯模拟、不填 key、不实盘。实盘做空原门槛不变：IBKR 保证金账户净值 ≥ US$2,000 后才谈多空，且须用户另行明确授权；期权实盘还需期权交易权限审批。
- 今日数据存档：`archive/2026-12-23/`（ledger/trades/state/latest 快照，取自 GitHub Actions 当日运行）。
