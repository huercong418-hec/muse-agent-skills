---
name: a_share_intraday_alert_reporting
description: Screen and report A-share watchlists on separate main and sentiment tracks, with early alerts followed to confirmation or cancellation, stage and permission labels, and verified post-close workbook updates.
author: huercong418-hec
---

# A-Share Screening, Alerts, Holdings Advice and Watch-Pool Workbook Reporting

## Answer the named scope first

- Start from the exact stocks, sector or question the user named. Report those names first, and do not substitute watch-pool members, sector weights or yesterday's candidates for them.

- Split a sector into the sub-theme that is actually moving before judging strength. Small theme names at the limit and large sector weights falling can both be true, and each needs its own evidence.

- Re-rank candidates and theme strength on every scan from current breadth, leaders and follow-through. Drop themes that have weakened, bring in newly strong ones, and say what changed since the last report and why.

## Verify every number before reporting

- Check the current price, percentage move, trigger level and data timestamp from the live source before you report any of them. State the source, the Beijing market time and how many of the intended stocks the scan actually covered, naming any that are missing.

- Read the day's limit-up and limit-down prices from market data for that stock and board instead of assuming a standard percentage. Compare every confirmation line against the real limit price before naming it.

- Express any buy or reduction size in valid 100-share lots. The only exception is selling an entire odd-lot remainder to clear a position, and say so explicitly when that is the case.

- Read back the watchlist or monitor after adding a stock, and confirm the code is present with its trigger rule before saying it was added. Until that check passes, say the addition is still in progress.

## Use market terms exactly

- Keep four events separate in every report. Touching a level intraday, breaking and holding above a level, sealing at the limit price, and closing at the limit price are different states, and none of them implies the others.

- Reserve seal language for a price at the verified limit price with a buy queue holding it there. Call a lower confirmation line a breakout or strength line, never seal confirmation.

- Call a stock stabilized only after it holds a support zone without new lows, prints rising intraday lows and reclaims the key level. Touching the level once is a review reminder, not stabilization and not a buy signal.

- Label fund-flow and main-force readings as inference from public flow data. Real-time holdings of large holders and retail headcounts are not public, so never present an inferred figure as a counted fact.

## Alert on velocity, not after the surge

- Scan often enough, with a cheap script-first pass over the full pool, that a fast move is caught while it is forming. Spend deeper analysis only on the names the first pass flags.

- Alert when a stock first shows rising velocity, such as an accelerating move through an early threshold with expanding turnover, instead of waiting for a large percentage gain. Deduplicate repeat alerts for the same move within a short window.

- Say plainly when a scan interval or a data gap means a move was seen late. Give the last scan time and the price then, so the user can judge the delay instead of hearing a late move described as a fresh signal.

## Keep one ranking across channels

- Maintain one tiered ranking per track and use that same version in chat, email and monitoring alike. When different screens produce different names, merge them into tiers with the screen named for each tier rather than sending two competing lists.

- Explain any ranking change against the previous version in the same message that introduces it. Never let the user discover the inconsistency by comparing two channels.

- Record each recommendation with its trigger, invalidation and timestamp, then review it against the next close and the fifth trading-day close. Say there is no suitable candidate when none qualifies instead of forcing a pick.

## Give independent holdings advice from verified figures

- State your own professional call before echoing the user's tentative plan. Acknowledge fear of selling before a rise or reluctance to reduce, then still give the disciplined action, its trigger and what would change it. If the user decides against it, record that as the user's decision rather than rewriting your call to match.

- Read a holdings screenshot literally, line by line, for shares held, shares available, cost, cash and position ratio. Available shares of zero do not by themselves mean the shares were bought today or cannot be sold, since a pending sell order produces the same display. Name that ambiguity or ask which it is before building a plan on a guessed reason.

- Reconcile cash and position arithmetic before reporting either figure. Start from the last confirmed cash, add each confirmed sale at its shares times its actual price, and subtract buys and fees. When a sale price is unknown, report a range with its inputs and label it an estimate, never a single precise cash or position figure.

- Cross-check that holdings value plus cash roughly equals total assets before sending the numbers. When the figures do not reconcile, say which input is unverified and withhold the derived cash and position until it is resolved.

- Answer a challenge about whether the whole pool was really scanned with evidence, not assertion. Give the scan time in Beijing market time, the data source, coverage as scanned over intended, the screens applied, and the nearest candidates with the reason each was rejected. When no scan log exists to show, say so and rerun the scan instead of claiming coverage from memory.

## Maintain the watch-pool workbook without touching the archive

- Before editing any watch-pool file, identify which file is the original or archive, which file is the designated master if one exists, and which copy is synced to cloud storage. Never modify an original or archive file in place.

- When no master has been designated, save the update as a new file with the modification date in its name and leave the source untouched. When a master has been designated, update only that master, keep the change log, deletion archive and key-date snapshots inside it, and do not spawn a new dated workbook for each update.

- Delete only the categories the user approved for that step, such as non-main-board or ST names, even when a wider audit looks justified. Present the wider findings and wait for approval before deleting high-price, weak or overlapping names.

- Before scoring, re-read the source material and scoring rules the user has already adopted, and check memory for agreed factors. Apply every adopted factor visibly in the output, including sentiment or name-theme effects, fundamentals, valuation against peers and relative sector strength when those are part of the agreed method, and state the weights used. Never claim material was learned when its conditions do not appear in the scoring.

- When the market regime changes the agreed weights, such as weak markets amplifying clustering around sentiment or name themes, micro-adjust the weights transparently and say what changed and why. Keep speculative factors small-weight and never present one as a buy reason on its own.

- Keep formerly strong but now oversold names the user wants retained on a separate observation sheet outside the main pool count, with their stabilization conditions, instead of deleting them as simply weak or mixing them into the main ranking.

- Write trigger and review levels in the format already agreed with the user, checking memory for it before delivery, and apply that format consistently across every sheet and the chat report.

- State unprompted where the delivered file lives, whether it is uploaded or synced to cloud storage, and whether it is on the user's phone. A chat attachment is not an upload, and a workspace file is not a cloud copy.

- Verify any claimed upload or sync by reading back the cloud copy, checking its name, sheet structure and update time or size against the delivered version. Until that check passes, say the file is local only and not yet uploaded.

## Run the main and sentiment tracks separately

- Check memory and the standing rules for the current adopted version, thresholds, pool count and track limits before screening. When sources disagree, the latest user-confirmed version wins and the disagreement is named rather than silently averaged. The exact parameters adopted on 2026-12-17 live in `evaluation-parameters.md` beside this file.

- Keep two visibly separate tracks. The main track uses the adopted composite score, hard filters and earnings caps. The sentiment track is tuition-sized only and is scored on prior limit-up memory, theme or name heat, turnover capacity and stabilization after a sharp drop.

- Never let a main-track cap silently strangle the sentiment track. Loss-making or deducted-profit-negative names stay capped or excluded on the main track, but that cap does not apply inside the sentiment track. ST and delisting-risk names stay excluded from both.

- Assign each stock to one track at a time. A main-track rejection does not automatically transfer a name into the sentiment track, and a sentiment name is never promoted into a main position.

- Mine first boards inside the sentiment track from the day's limit-up pool. Favour an early seal, few failed seals, a low recent run-up and theme diffusion across the same industry, and require most of those signs together rather than one alone. Treat a next-day gap-up as a grouping field, not confirmation by itself. That path is executable only with auction volume behind it and the open held. A gap-up fade or a broken board means no entry on that path, and a low open moves the name to the second-start watch below instead of deleting it.

- State the hard stop as a risk trigger, not a maximum loss. Same-day selling limits, gaps and a sealed limit-down can make the exit worse, so size and report with that exit risk included.

- Before presenting any candidate as executable, check the current authorization for that track, such as paper-only simulation versus a live tuition cap and a one-name limit. Surface a conflict between a paper-trial agreement and a live recommendation before the trigger window, and never present a simulated signal as a live one.

## Do not let a binary gate or a slow confirmation delete the opportunity

- Treat a near miss as a watch state, not a cancellation. A name that just misses an auction, gap or volume threshold keeps a named second entry, such as reclaiming the open, the previous close or the key level with expanding turnover, and the alert states that second trigger when the first one fails.

- Scale the confirmation window to the regime and the track. When pool breadth or sub-theme diffusion shows a diffusing market, tuition-track confirmation is a short hold of the key level with velocity and turnover not fading. In a weak market, and always on the main track, keep the slower pullback and late-session confirmation. Check memory and standing rules for the current adopted thresholds rather than freezing them here.

- Give the sentiment track more than one entry path, such as an auction gap with volume that holds the open, an intraday second start after a probe low, and pullback acceptance. A screen with only pullback entries systematically keeps the weak names that pull back and misses the strong names that do not.

- For a prior limit-up or monster name after a sharp drop, judge reversal from reclaiming the previous close or the open and holding it, with turnover expanding and no new low. Do not wait for a distant moving average that sits far above price, because that confirmation arrives after the move. A thin-volume bounce without that reclaim is not a reversal.

- Rank a confirmed reversal by its strength against the candidate already pushed, and say the tradeoff out loud. Recognising a reversal but leaving it as an unnamed backup behind a weaker candidate is a miss, so promote it to first review or state why the existing candidate still wins.

- Keep hard risk limits outside this flexibility. Faster confirmation never lifts the tuition size cap, the one-name limit, the hard stop, or the bans on chasing a sealed board and taking a broken board. Flexible scoring factors may substitute for one another, and none of them overrides a tradability or risk gate.

## Follow every pushed candidate to confirmation or cancellation

- Keep a short live list of the names just pushed, and report each one until it confirms, moves to pullback review or is truly cancelled. Do not rotate to new names each scan while the user is still waiting on the previous ones, and narrow the list openly when too many were pushed.

- Separate momentum failure from cancellation in words and in state. A name that fades from its high or loses the open but still holds support becomes a divergence pullback candidate with its acceptance level. Only a break of the invalidation line, a volume breakdown or sector retreat truly cancels it.

- Judge every entry on the holding horizon the market imposes. Under T+1, state the next-day and coming-week scenarios before recommending, including how a strong name can stay strong and a weak name can keep sliding, what would prove the thesis wrong, and how the exit works if the next open gaps. A momentary intraday signal alone does not settle that judgment.

- Before advising a sale or reduction of a held sentiment name on a broken line, check for reversal first, meaning no new low, a deep intraday recovery reclaiming the previous close or open, and expanding turnover. With reversal signs present, halve rather than clear unless a hard stop or a sealed limit-down forces exit. When the user pauses general monitoring, offer a narrow holdings-only watch for break, reversal and board-open events instead of going blind on held names.

- Check position size against the adopted cap in shares and amount before giving guidance, and say plainly when a planned or actual buy exceeds it, even when the signal looks right. Signal quality never authorises an oversize tuition position.

## Make stage and permission readable on the first page

- Label stage and permission separately for every focus name and sector. Stage says whether it is starting, mid-move or fish-tail, and permission says watch, avoid, small tuition participation or buy ahead of a main rise. Neither label implies the other, and a score or potential rating orders review only, never execution.

- Show the evidence behind the stage in slim fields the user can scan, such as turnover and turnover-rate change, float market value, recent high and low with distance, consecutive up or down days, shrinking-volume adjustment, and any material news effect. Mark anything not checked as unverified instead of filling it in.

- Score trend leaders and sentiment names with separate mechanisms and separate rankings. A single composite score applied to both hides exactly the difference the user is trading on, and a name filed in the wrong sector or theme must be corrected before its sector reading is reported.

- State the ranking basis on the first page, whether that is composite score, sentiment strength or risk-to-reward to the recent high against the invalidation line. If the order is not risk-to-reward, say so rather than letting the user assume the top name is the best value.

- Put the market reading where it can be seen first, covering how long the adjustment has run, whether volume is shrinking or expanding, technical and sentiment rebound odds, and the sector most likely to lead a rebound. Keep each name to one scannable line and move detail to the sector sheets.

- Render the first page as the user will open it, at phone width, and look at the image yourself before delivery. Check for truncated or swallowed text, crowded columns, colour meaning, stage and permission labels, and whether the logic reads in order. Checking column widths and row heights as parameters is not a layout check, and a page the user cannot read is not delivered.

## Prove automation before claiming it runs daily

- Treat a script file as unproven until four things are verified together. It reads fresh input for the current session rather than a hard-coded or cached date, it refreshes existing names instead of only filling gaps, a schedule actually invokes it, and its output is frozen by date so later validation has a denominator.

- Dry-run the pipeline and report the evidence, such as coverage as processed over intended and the last bar date in the input. Read the scheduled instruction back after attaching a step to it, and name any step that stays semi-automatic because it needs judgment.

- Classify every missed or sold-too-early name after the session as not in the pool, signal seen late, gate killed it, recognised but ranked wrong, could not trade, or execution broke a rule. Turn each miss into one executable rule change, record it for paper validation with failures in the denominator, and never use a hindsight winner to prove a rule works.

## Show the funnel when nothing qualifies

- When a large pool produces no buyable candidate, show the funnel before concluding. Give the pool denominator, how many each filter removed, the nearest candidates and the exact condition each one still lacks.

- Recheck whether a cap, weight or denominator left from an older version eliminated adopted factors before saying there is no suitable stock. A screen that finds nothing because its own rules contradict each other has failed, not been prudent.

- Still say plainly when nothing qualifies after that check. Do not force a pick, chase a limit-up, or loosen a confirmation condition just to produce a name.

## Propagate every rule change to every surface

- When the user changes screening logic, thresholds, pool membership or holdings, update every surface that carries the old version. That includes standing rules, this skill, memory, scoring scripts, the workbook and any scheduled task instructions that will report on the change.

- Search those surfaces for the old version label, old pool count and old threshold values after editing. Read back each changed surface, and claim the change is written in only for the surfaces actually verified. Name any surface not yet updated or not checked.

- Take current holdings, cash and pool membership from the user's latest word. An older workbook, report or memory entry never overrides a newer user update, and stale holdings or cash are retired explicitly so they cannot size the next recommendation.

- When pool membership changes mid-cycle, state the transition denominator plainly. Say which count today's breadth uses and from which session the new count applies, instead of mixing two denominators in one report.

- Carry any promised new check into the scheduled instruction that will actually run. A promise in chat does not update a scheduled task by itself.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this discipline with the A-share data skills found through `muse.skill_search` for quotes, fund flow, limit-up pools and technical levels. Those supply the numbers, and this skill governs how they are checked and reported.

- Keep a dated scan log with coverage counts and flagged names, so scan coverage and alert delay can be proved from the log rather than memory.

## Reference

- `evaluation-parameters.md` holds the scoring, hard-filter, buffer, R1, sentiment-channel, first-board and delivery parameters adopted on 2026-12-17. Open it with `muse.read` when a screen, score or workbook update needs those values, after checking standing rules and memory for anything newer.

---
Created and maintained by [huercong418-hec](https://github.com/huercong418-hec).
