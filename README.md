# The Dynasty Awakens

League site for the Star Wars themed dynasty salary cap fantasy football league: https://starwarsdynasty.github.io.

The site is static. It reads the files in `data/` and computes every salary, budget, and dead-money figure in the browser. A nightly GitHub Action pulls rosters from ESPN.

## Files you edit

All in `data/`. Edit them in the GitHub web editor (open the file, click the pencil) or locally.

| File | What it holds | When you edit it |
|---|---|---|
| `contracts.csv` | One row per drafted player | Extensions, fixes |
| `cap_trades.csv` | Cap money traded between teams | When a cap trade is reported |
| `seasons.csv` | Final place and record for each franchise each season | Filled in by the sync after the championship; edit only to fix |
| `franchises.csv` | Owners (team names come from ESPN nightly) | Owner changes |
| `config.json` | Current season, cap, extension step | Once a year |
| `crawl.txt` | Yellow opening text on the landing page. First line is the title, blank lines separate paragraphs. | Once a year, for fun |

### contracts.csv

| Column | Meaning |
|---|---|
| `player` | Name. Matching uses `espn_id` once it is filled. |
| `franchise` | Franchise id (see `franchises.csv`). The sync updates this after trades. |
| `draft_year` | Season the player was drafted. |
| `price` | Winning auction bid. |
| `years` | Extension length. Blank while on the rookie deal. |
| `status` | `active`, `released`, or `expired`. |
| `dead_from` | Season of the cut, when dead money starts. Set by the sync on release. |
| `espn_id` | Filled by the sync. |

**Extending a player:** set `years`. Example: Bhayshul Tuten, price 9, extended 3 years, gives a cost of 9 + 5 × 2 = $19 through 2029.

**Releasing a player by hand:** set `status` to `released`. If he had an extension, set `dead_from` to the season he was cut.

### cap_trades.csv

```
draft_year,from,to,amount,note
2027,renbarger,b_mcmillan,35,Renbarger trades B. McMillan $35 in 2027
```

`from` pays, `to` receives. Use franchise ids.

### seasons.csv

Add 12 rows after each season. `place` is a number. `mark` is `*` or `**` for the footnotes in `config.json`, otherwise blank.

## What the nightly sync does

`scripts/fetch_espn.py`, run by `.github/workflows/espn-sync.yml` daily and on demand (Actions tab → ESPN sync → Run workflow).

- Saves current rosters and records to `data/espn/rosters.json`.
- Fills `espn_id` and `espn_team_id`.
- Trade (ESPN acquisition type TRADE): moves the contract to the new team.
- Drop: marks the contract `released`. Extended players owe dead money from the season of the cut through the contract's last year.
- After the auction: adds a contract row for every non-keeper pick, at the winning bid.
- Writes problems to `data/espn/report.json` and every change to `data/events.csv`.
- After the championship: once ESPN gives every team a final rank, adds that season's 12 rows to `seasons.csv` (place from ESPN, regular-season record, current team names and owners). It writes a season only once. `report.json` shows ESPN's final ranks each night under `final_standings`.

Releases are only detected by comparing to the previous ESPN snapshot, so the first run never releases anyone.

## League spreadsheet

`scripts/build_workbook.py` writes `downloads/StarWars_DynastyFF.xlsx`: a LeagueInfo summary plus one sheet per team, with live formulas owners can play with. The "Download spreadsheet" buttons on the salary cap and team pages save it as `StarWars_DynastyFF_YYYYMMDD.xlsx`, dated from `downloads/workbook.json`.

The nightly sync runs it after the ESPN pull. It only rebuilds when rosters, contracts, cap trades, or config change. To rebuild by hand: `python scripts/build_workbook.py --force` (needs `openpyxl`).

The cap formulas in the workbook repeat the rules in `assets/app.js`. If a rule changes, change both.

## Secrets

Settings → Secrets and variables → Actions:

- `ESPN_S2`
- `ESPN_SWID` (include the braces)

If the sync fails with a 401 or 403, the cookies expired. Copy fresh ones from Firefox (Web Developer Tools → Storage → Cookies → espn.com) and update both secrets.

## New season checklist

In order:

1. **After the season (spring):** check the final standings in `seasons.csv` (the sync adds them automatically once ESPN finalizes the season; fix any row by hand and the sync leaves it alone), update owners in `franchises.csv` if anyone changed, and set `current_season` in `config.json` to the new season. The site switches to the upcoming draft: expiring contracts show as ended, Year B players show as "Extend or release," and budgets are for the new draft. Until ESPN renews the league, the nightly sync skips and `report.json` says so.
2. **ESPN renews the league:** nothing to do. The next nightly sync picks it up and records every roster. Before anyone drops players, check that one sync has run since the renewal (`report.json` no longer says "has not renewed"), or run it by hand from the Actions tab.
3. **Keepers submitted, non-keepers dropped in ESPN:** the next sync releases them. Rookie deals and expired contracts cost nothing. A contract with years left owes dead money starting this season.
4. **Enter extensions:** set `years` in `contracts.csv` for each Year B player who was kept. Until then they show as "Extend or release" and don't count against the budget.
5. **Before the draft:** use the Salary cap page for each team's ESPN keeper values and budget.
6. **After the draft:** the next sync adds every drafted player at his winning bid as Year A. Check `data/espn/report.json`. "Kept but has no contract length" means step 4 was missed for that player.

## Planning mode

Each team page has a **Plan moves** button. Owners can try extensions, cuts, and releases and see the effect on every future draft. Nothing is saved. The scenario lives in the URL (`#/team/turner/plan/...`), so **Copy link to this plan** gives a link to share in Discord.
