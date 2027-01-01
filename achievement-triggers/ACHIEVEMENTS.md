# Mini Games · Achievement Trigger Table

Reference table for **Mini Games v1.1.7** (17 games). Each achievement grants **+50 points**.
Column `Trigger point` names where the check actually runs in the shell script (`shell120.js`), so the table can be used to audit behaviour.

| # | id | Achievement | Exact trigger condition | Trigger point | Status |
|---|----|-------------|-------------------------|---------------|--------|
| 1 | `first` | 第一次开局 / First game | Fires once at boot, no play needed | `boot()` → `unlock('first')` | works |
| 2 | `ten` | 玩满 10 局 / 10 games | 10 finished games with a score (`hist` length ≥ 10) | `mg:score` listener | works |
| 3 | `hundred` | 玩满 100 局 / 100 games | 100 finished games with a score | `mg:score` listener | works |
| 4 | `best1` | 刷新一次最佳 / Beat a best once | One personal best in any game (direction per game: lower is better for `g1`, `g10`) | `mg:score`, `X.bests ≥ 1` | works |
| 5 | `best5` | 刷新五次最佳 / Beat a best 5× | 5 personal-best shots, accumulated across games | `mg:score`, `X.bests ≥ 5` | works |
| 6 | `three` | 一天玩 3 款 / 3 games a day | 3 different games in one day (reset at midnight) | `mg:score`, `X.dayK` | works |
| 7 | `week` | 连续打卡 7 天 / 7-day streak | 7 consecutive days with the daily challenge done | `mg:score`, `streak() ≥ 7` | works |
| 8 | `night` | 夜间游玩 / Night play | Finish a game between 22:00 and 05:00 local time | `mg:score`, hour check | works |
| 9 | `early` | 清晨游玩 / Early play | Finish a game between 05:00 and 08:00 local time | `mg:score`, hour check | works |
| 10 | `allgames` | 每款都试过 / Tried every game | Every game in the menu has at least one finished game (`X.ks[k] > 0` for all 17) | `mg:score`, plus rescan when the Achievement tab opens | works (rescan added in 1.1.7 patch) |
| 11 | `lv5` | 等级到 5 / Level 5 | 1600 points (`level = floor(sqrt(pts/100)) + 1`) | `addPts()` | works |
| 12 | `pts1000` | 累计 1000 分 / 1000 points | 1000 points | `addPts()` | works |
| 13 | `daily3` | 完成每日挑战 / Daily challenge | 3 steps: any game → beat a best → 3 games that day | `chalStep(1)` / `chalStep(2)` | works |
| 14 | `share1` | 分享一次战绩 / Share once | Copy or save the share card | share card handlers | works |
| 15 | `export1` | 导出一次存档 / Export once | Export stats JSON or "backup to txt" | export / backup handlers | works |
| 16 | `theme4` | 试过 4 套主题 / 4 themes | dark, light, ocean, forest each used once (settings or top-bar cycle) | `hookNative()` + theme setter | works |
| 17 | `full` | 全屏玩过 / Played fullscreen | Top-bar fullscreen button or `F` key | `hookNative()` | works |
| 18 | `lang2` | 切换过语言 / Switched language | Toggle EN/中文 from top bar or the settings dropdown | `hookNative()` | works |
| 19 | `top1` | 登顶本机榜 / Local board #1 | Same game played 5+ times and this run beats its own best | `mg:score`, `X.ks[k] ≥ 5` | works |
| 20 | `nohelp` | 零帮助通关 / No-help clear | Guess the number within 7 tries, help never opened in that run | `mg:score` + help click hook | works |

## Known history

- `mg:score` used to be wired twice, so every game counted as two plays ("100 games" lit at 50). Fixed.
- Local-board sort was always descending, which broke "lower is better" games (`g1`, `g10`). Fixed with a per-game direction table.
- `best1` used to fire on any second play. Changed to a real personal-best comparison.
- `daily3` steps 2 and 3 fired on any game. Now step 2 needs a personal best and step 3 needs 3 games that day.
- `lang2` / `theme4` / `full` never fired because the top-bar buttons bypassed the shell. Now hooked.
- `nohelp` had no trigger at all. Now tracked per run, and the auto tutorial popup no longer counts as "using help".
- `allgames` only fired on the next finished game after the last missing game. Now the Achievement tab rescans all games on open.

## Contribution rules

Ids are stable keys — never renumber. Rows that are not verified in the current build should be marked `unverified` rather than guessed. See `CONTRIBUTING.md`.
