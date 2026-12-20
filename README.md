# agent-skills

Open-source agent skills for personal AI assistants, **created and maintained by [huercong418-hec](https://github.com/huercong418-hec)** from daily real-world use. Every skill here is iterated against live feedback, versioned, and validated before its rules change.

## Skills

| Skill | What it does |
|---|---|
| [a-share-intraday-alert-reporting](skills/a-share-intraday-alert-reporting/SKILL.md) | Screen and report A-share watchlists on separate main and sentiment tracks, with early alerts that follow candidates to confirmation or cancellation, readable stage and permission labels, and post-close workbook updates with verified numbers. |
| [akshare-stock](skills/akshare-stock/SKILL.md) | Free A-share market data and analysis (quotes, K-lines, indices, financials, fund flow, sector screening) via AKShare. Data and analysis only, no order placement. |
| [technical-analysis](skills/technical-analysis/SKILL.md) | A-share technical analysis (MA, MACD, RSI, Bollinger Bands, volume, support/resistance) computed locally with pandas. |
| [news-sentiment](skills/news-sentiment/SKILL.md) | A-share news and announcement sentiment analysis via AKShare announcement/news interfaces plus web search. |
| [quant-backtest](skills/quant-backtest/SKILL.md) | Lightweight pandas backtesting for A-share strategies (moving average, momentum, grid), reporting return, drawdown, and win rate. Research only. |
| [verify-built-surfaces](skills/verify-built-surfaces/SKILL.md) | Verify a built Space, widget, phone home-screen card, workbook, or document on the real surface the user will open, rendering its first page at reading width, before claiming it is done. |

## Principles

- **Evidence before completion claims.** No result is reported done without verification in the current round: tool receipt, file read-back, or page confirmation. Unverifiable items are marked unverified.
- **Stage describes, permission decides.** Descriptive labels never imply trading permission; the two are kept separate.
- **Rules are versioned and paper-validated.** New rules run as observation-level paper trials (20–30 cases) with failures kept in the denominator before they affect live decisions. No win-rate claims on small samples.
- **Drawdown control and opportunity capture together.** Hard filters and position caps are never relaxed to chase a move; early-warning paths are added so opportunity is not screened out either.
- **No impersonation, no credential handling.** Skills never place trades, move money, or ask for passwords, codes, or cookies.

## How these skills are maintained

Skills are reviewed against real session outcomes: misses are attributed (not in pool / signal late / gate mis-kill / not fillable), each attribution becomes one executable rule change, and the change is recorded with its date and validation status. Third-party skills are reviewed for license and permissions before adoption and are never republished here as original work; where a skill was inspired by an existing one, its SKILL.md says so.

## Author

Created and maintained by **huercong418-hec**. The skills in this repository are my own work, built and iterated through daily use; where a skill was inspired by existing work, its SKILL.md credits the source.

## License

MIT
