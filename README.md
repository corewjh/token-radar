# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/corewjh/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/corewjh/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: the pre-token protocols in DefiLlama's sealed snapshot of 2026-11-14,
ranked by implied value, with a farm plan for each. Built for make.fun's
**token-radar-01** ($1,325; deadline 2026-12-14 18:00 CST).

## The model

Every row is scored by one function of the snapshot figures. No protocol name is
special-cased, and no row is hand-picked.

```
implied = round( tvl_usd x multiple x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

- **multiple**: the median market-cap-to-TVL ratio of the live-token protocols in the same
  category (at least 3 live comparables), else the median over all live tokens (0.1689).
  Multiples are read from the snapshot at run time and clamped to 0.05–2.5.
- **age_days**: time since the protocol was first listed, the best record of how long it has
  run with no token; an unlisted age uses 365 days.

## The board

`board.json` holds **226 rows**: all **40 watchlist** protocols, plus all **186** rankable
pre-token protocols below the $50M floor — every one of them, not just the largest.
Above the floor only the watchlist is ranked: a pre-token protocol up there that the
watchlist leaves out is a wrapped, staked or bridged product of a token that already trades,
or a pool of another protocol, so it is not a launch of its own. Total implied value
$2.14B; top row Steakhouse Financial, $367.3M. Each row carries a 7-step farm plan with a
cost and a time, derived from the protocol's own category, chains, TVL and age.

## The dashboard

`dashboard/` is a static page (no network, no framework): search, category and chain
filters, a watchlist-only toggle, a bridge/staking-derivative toggle, sortable columns, a
Multiple column, a methodology panel with the per-category multiples table, a live-token
tab showing each live protocol's market-cap-to-TVL ratio, and a detail dialog per protocol
with the model breakdown, a recompute check against `board.json`, and the farm plan.
Hash state (`#p=<slug>`, `#category=`) addresses the detail and filtered views.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input token-radar-01-kit/input/snapshot.json
```

Node 22.18 or later. The program is deterministic: two runs write identical bytes
(every sort breaks ties by slug, ages come from the snapshot's `as_of`, no clock, no
randomness). It refuses to run without 3 screenshots in `screenshots/`.

## Screenshots

`node shot-tool/shoot.mjs` takes the three required views at 1440x900 (board, detail,
filtered) once a browser is installed; see that file for the two ways to provide one.

## Check it

```sh
node token-radar-01-kit/cli/makefun.mjs check --kit token-radar-01-kit --repo . --worktree
```

## Status (2026-12-10)

Built and verified: 226 rows, watchlist 40/40, every implied value and multiple
independently recomputed from the snapshot (0 mismatches), two runs byte-identical,
`dossier.json` 637,707 bytes (cap 1,572,864), `board.json` 351,433 bytes (cap 8 MiB).
The three screenshots (board, detail, filtered) were taken with a headless browser
and visually verified: the detail dialog opens from `#p=` and the Dexs filter shows
20 rows. `makefun check`: 5 passed (competition_open, snapshot, license_osi,
entrypoint, dossier_size); the only failure is `transcripts_present`, which needs
the transcript bundle at submission.

---

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
