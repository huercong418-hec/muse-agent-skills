---
name: quant_backtest
description: 量化策略回测（A股）。用户要验证交易策略（均线、动量、网格等）、比较参数、看收益/回撤/胜率时使用。基于 AKShare 历史数据 + pandas 回测，只做研究分析，不自动下单。
author: huercong418-hec
---

# 量化回测

维护者于 2026-12-13 要求安装。参考了 skills.sh 上的 backtesting-frameworks / vectorbt 回测技能思路，落地为本地 pandas 回测（轻量、无重依赖）。

## 环境与脚本
- Python：`./local-tools`（AKShare 1.20.78 + pandas）
- 示例脚本：`./local-tools <代码>`（双均线 5/20，新浪源前复权日线，信号用前一日均线避免未来函数）
- AKShare 新浪源函数：`ak.stock_zh_a_hist_sina(symbol="sh600519", adjust="qfq")`（旧名 stock_zh_a_daily 已改名）；东方财富源可能限流，失败换源、不高频重试。

## 实测（2026-12-13）
贵州茅台 600519，2023-11-09 至 2026-12-11 共 750 个交易日：
- 双均线 5/20：总收益 -17.70%，最大回撤 -35.36%，仓位变化 47 次
- 买入持有：总收益 -4.33%，最大回撤 -27.92%
结论如实汇报：该策略在此区间跑输持有，不美化。

## 规范
- 信号必须用已收盘数据（shift 防未来函数）；注明区间、复权口径、是否含手续费/滑点（默认未含，需说明）。
- 警惕过拟合：参数在样本内调优不等于未来有效；优先样本外验证、多标的验证。
- 回测不等于实盘收益；只做研究参考，不自动下单，不索要券商凭据。

---
Created and maintained by [huercong418-hec](https://github.com/huercong418-hec).
