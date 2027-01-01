# Contributing

This repo is a table of achievement trigger conditions. Corrections and additions are welcome; game code changes are not handled here.

## Reporting a wrong condition

Open an issue and include:

1. **Achievement id** (e.g. `best5`, `allgames`, `nohelp`)
2. **Game** it relates to, or "global" if it is not game specific
3. **What you expected** — the condition as it should be
4. **What actually happened** — steps, and the local time if the condition is time-sensitive (night / early / daily / streak)
5. **Evidence** — screenshot of the achievement panel or the stats page is enough

## Reporting a missing trigger point

Same as above, plus: which action should have fired it (open a tab, click a top-bar button, finish a game, export a backup…).

## Pull requests

- Keep changes to the table only (`ACHIEVEMENTS.md`), one achievement per row
- Do not renumber existing ids — they are stable keys used by the game
- Mark uncertain rows as `unverified` instead of guessing
- English or Chinese are both fine; keep the column order
