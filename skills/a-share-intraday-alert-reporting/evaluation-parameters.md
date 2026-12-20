# Adopted Evaluation Parameters, 2026-12-17

These are the exact parameters adopted on 2026-12-17 for the v4.2 main track, the R1 exploration module and the sentiment channel. Standing rules and memory carry the current version and supersede this file where they differ, so check them first and treat any value here that conflicts as out of date.

## Pool and data

- At adoption the pool held 221 names in 9 macro sectors, with 22 oversold-watch names outside the count. Three names added later on 2026-12-17 took the main pool to 224, with that day's breadth still on the 221 denominator and the new count applying from the next session.
- The sole master workbook is synced over the same cloud copy. Archive and snapshot files stay read-only.
- Clean data before scoring. Align prices to forward-adjusted series, check the trading date, never treat a missing value as zero, and flag suspended, ST, delisting-risk and unreported names out of the normal ranking.

## Main track scoring

- Composite score v2 is price-volume plus sentiment times the regime weight plus relative sector strength plus fundamentals. The sentiment weight is 0.8 in a weak rotation market, and relative sector strength is capped at plus or minus 0.5.
- Price-volume deducts short-term overheating and high deviation from MA20, never the absolute price level. Overheat means deviation from MA20 above 25 percent or a 5-day rise above 22 percent, and those names are watch-only.
- Name-theme effects carry a small weight, tuition tier only, and never stand as a buy reason alone.
- Fundamentals flag deducted profit whenever large non-recurring items are present.

## Hard filter and candidate levels

- A close below MA5 or a day down 5 percent or more is never labelled pullback review.
- Parent-company loss, parent profit with negative deducted profit, or a day down 5 percent or more caps sentiment at 0.5 and excludes the name from sector top-three display on the main track.
- First-watch holds up to 8 names. A name within 1.5 percent of MA5 with a high composite score in an uncrowded sector may be a next-day acceptance candidate, still subject to intraday hold confirmation.
- The pullback buffer, buy level minus invalidation level divided by buy level, must sit between 3 and 8 percent. Low-volatility large caps may go to 2.5 percent and high-volatility small caps to 10 percent.
- Near-touching or inverted levels are rebuilt from a confluence zone or prior low, or the name is downgraded.
- Every alert states why now, what confirms it, and what cancels it. Confirmation is a hold after midday or at the 14:30 Beijing tail. An intraday break of invalidation warns, and a close below it cancels.

## R1 exploration, tuition tier only

- All four conditions must hold together. Sub-theme breadth is at least 50 percent of names up, or the sub-theme already has a limit-up leader.
- Position is low and stabilizing. The 20-day move sits between minus 15 and plus 5 percent, the 5-day move between minus 2 and plus 6 percent, and the close is at or above MA5 or within 2 percent of MA5 or MA10.
- Volume expands gently. The name is not limit-up, meaning under 9.5 percent on the day, relative volume is at least 1.3 times the prior 5-day mean, and the close sits in the upper half of the day range.
- The hard filter still applies. A day down 5 percent or more, suspension, ST, parent loss or negative deducted profit excludes the name.
- Output gives a trigger line and an invalidation line with a 3 to 8 percent buffer, states that touching a level is review only, and makes no win-rate claim. The homepage block holds at most 5 names a day or states none.
- Record T+3 and T+5 performance, first limit-up and maximum drawdown for each selection from 2026-12-17, including the 2026-12-15 samples.

## Sentiment channel, tuition tier only

- Fundamentals do not cap this channel, and parent or deducted losses do not exclude a name. ST and delisting risk still exclude.
- Selection rests on prior big rise or limit-up memory, meaning a stage gain of at least 40 percent or a limit-up within the past month, plus name-theme or topic heat and enough turnover capacity.
- Entry review follows a drop of 5 to 10 percent or a pullback to MA10 or MA20 that stabilizes, meaning no new low the next day and an intraday reclaim of the key level.
- The hard stop is minus 5 percent, with no averaging down and no promotion to a main position. The channel has its own sheet in the master workbook, updated daily.

## First-board mining, same channel

- Screen the day's limit-up pool on four signs. Seal before 10:00 Beijing, at most one failed seal, low position with a small 20-day gain, and theme diffusion with several same-industry limit-ups. At least three of the four must hold.
- Second boards count only as one-word or early-seal leaders.
- Next day, follow through one of three tuition paths (v4.3, 2026-12-18): a 3 to 7 percent auction gap-up with sufficient volume that holds the open; an intraday second start (reclaim of open/key level/MA5 with velocity and turnover expanding, day gain 2 to 6.5 percent, price in the upper part of the range); or an MA5 pullback acceptance. A low open with no reclaim, a gap-up fade or a broken board means no entry.

## Delivery self-check

- Sector counts add to the current pool total, with the oversold-watch count stated separately.
- Dates and forward adjustment align, and suspended, ST and missing values are zero or listed.
- Broken names labelled pullback review number zero, and loss, deducted-negative or big-drop names in a sector top three number zero.
- No buy level is inverted or near-touching its invalidation.
- Only the master workbook is updated, with the cloud sync receipt stated.
- The delivery lists what changed, what was kept and what remains unverified.

## Intraday momentum mode v4.3 (the user approved 2026-12-18, supersedes binary gates and slow confirmation for the tuition tier)

- Triggered by the 2026-12-18 morning misses: 西安饮食 (waited for tail-session hold), 三星新材 (auction +3.81% rejected by the 5% gate, no second-start path), 冰山冷热/电科数字 (pullback-only in a strong repair session).
- Market switch: when pool breadth is at least 55 percent up, or the sub-theme shows diffusion (at least 50 percent up or a limit-up leader), tuition confirmation shortens to 5–15 minutes holding the key level with velocity/turnover not fading. Weak markets keep pullback plus midday/14:30 confirmation. The main position always uses pullback confirmation and never chases momentum.
- Early warning at a 2–3 percent gain with expanding velocity, not after 5–7 percent. Monster names reclaiming a key level on volume get immediate tuition review, not a tail-session wait.
- Risk floor unchanged: tuition one name only, RMB 6,000–8,000, hard stop -5 percent with T+1 gap warning, no chasing sealed limit-ups, no taking broken boards, no averaging down, no promotion to main position. Main-track hard filter, deducted-profit cap and 3–8 percent buffers unchanged.
- Post-close, review missed names daily and attribute the cause (not in pool / late signal / gate false-negative / not tradable); no winner back-inference.
