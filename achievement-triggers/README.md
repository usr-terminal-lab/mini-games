# Mini Games · Achievement Trigger Conditions

Trigger condition table for the achievements in **Mini Games** (the 17-game single-file browser collection).

## Preview

The whole table, 20 achievements, rendered from `ACHIEVEMENTS.md`:

![Achievement trigger table](docs/table.png)


## Status: frozen, but updated on request

- **No new versions.** `v1.0.0` is and stays the latest release. There will be no v1.0.1, v1.1.0 or any other version of this repository.
- **The table is not abandoned.** If anyone opens an issue asking for a condition to be added, corrected or explained, the table in `main` is updated **right away** — same v1.0.0 release, no version bump.
- **Table only.** This repository documents what the game code does; it does not ship the game and does not change game behaviour.

## What is inside

| File | What it is |
|---|---|
| `ACHIEVEMENTS.md` | All 20 achievements: id, exact trigger condition, where in `shell120.js` the check runs, current status |
| `CONTRIBUTING.md` | What to put in an issue so a wrong or missing trigger can be fixed in one pass |

## Asking for a change

Open an issue with the achievement id (e.g. `best5`, `allgames`, `nohelp`), what you expected, what actually happened, and a screenshot if you have one. Table-only pull requests are accepted as well.

## Related

- Game repository: https://github.com/usr-terminal-lab/mini-games
- Latest game release: https://github.com/usr-terminal-lab/mini-games/releases

## Scoring model (for reference)

- Each achievement: **+50 points**
- Each finished game: **+10 points**
- Daily challenge completion: **+120 points**
- Level formula: `level = floor(sqrt(points / 100)) + 1` — level 5 needs 1600 points
