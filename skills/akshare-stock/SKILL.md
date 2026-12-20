---
name: akshare_stock
description: 免费 A股数据与分析（行情/K线/指数/财务/资金流/板块筛选），基于 AKShare 免费数据源，无需账号和 API Key。用户问 A股行情、个股走势、选股筛选、持仓复盘时使用。仅数据与分析参考，不下单交易，不构成投资建议。
author: huercong418-hec
---

# A股数据技能（AKShare）

维护者于 2026-12-13 确认安装免费 A股数据技能。候选仓库 molezzz/openclaw-stock-skill@akshare-stock（skills.sh 11.3K installs）已审查：纯数据/分析+本地持仓记录，无券商下单、无需凭据；但克隆内容触发系统安全检查，未运行/复制其代码，改为直接用官方 AKShare 包落地同等能力。

## 环境（已实测 2026-12-13）

- venv: `./local-tools`
- akshare 1.20.78（pip 安装，免费无 Key）
- 运行: `./local-tools -c "..."` 或写脚本用该解释器

## 实测证据（2026-12-13 周日，用历史数据）

- 贵州茅台 sh600519 日线（新浪源 `stock_zh_a_hist_sina`，2026-12-01~12-13）：返回 9 行，最近交易日 2026-12-11 收盘 1542.00 元，成交量 4,968,462 股，成交额约 76.3 亿元。
- 上证指数 sh000001 日线（`index_zh_daily_sina`）：2026-12-11 收盘 3629.098 点。

## 常用接口（akshare 1.20.x 注意改名）

- 个股日线（新浪，优先）: `ak.stock_zh_a_hist_sina(symbol="sh600519", start_date="YYYYMMDD", end_date="YYYYMMDD", adjust="qfq")`；深市前缀 sz，北交所 bj。
- 指数日线: `ak.index_zh_daily_sina(symbol="sh000001")`
- 东方财富源接口后缀 `_em`（如 `stock_zh_a_hist_em`）：2026-12-13 实测 push2 服务器断连（疑似 IP 限流/代理问题），失败时不要反复重试，改用新浪源或等几分钟。
- 旧名已改名（1.20.44+）：`stock_zh_a_hist`→`stock_zh_a_hist_em`，`stock_zh_a_daily`→`stock_zh_a_hist_sina`，`stock_zh_index_daily`→`index_zh_daily_sina`。不确定时用 `ak.interface_info("接口名")` 查。
- 财务/资金流/板块等接口按需查 akshare 文档 https://akshare.akfamily.xyz ，先小样本验证再批量。

## 使用边界

- 仅数据查询与分析参考：不替用户 下单、不接券商账号、不索要交易密码/验证码/cookie。
- 免费数据源有延迟且可能限流；周末/休市只有最近交易日数据，汇报时标注数据日期。
- 分析结论必须带关键数据和风险提示，明确不构成投资建议，买卖决定由用户做。
- 批量请求控制频率，避免触发数据源限流；失败先换数据源，不要高频重试同一接口。

---
Created and maintained by [huercong418-hec](https://github.com/huercong418-hec).
