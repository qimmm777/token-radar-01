# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/qimmm777/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/qimmm777/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed snapshot of every protocol DefiLlama
tracks, works out which ones still record no token and are not a wrapped or
staked product of one that trades, and ranks them by what their launch would
be worth, with a farm plan for each one.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `out/board.json` (the ranked
board), `out/data.js` (the dashboard’s dataset), copies `dashboard/` and
`screenshots/` into `out/`, and writes `out/dossier.json`.

## The model (radar-2)

```
implied = round(tvl_usd x category multiple x growth x maturity x breadth)
```

- **Category multiple**: the median market-cap-to-TVL ratio of the snapshot’s
  trading protocols in that category (three comparables at least, else the
  global median), clamped to [0.10, 0.80]. The multiples are learned from the
  snapshot at run time, never written in by hand.
- **Growth**: 1 + 0.5 x clamped 7-day TVL change when it rises, 1 + 0.7 x when
  it falls (change clamped to [-60, 120]%).
- **Maturity**: 0.6 + min(age, 1095) / 1095 x 0.4; age is days since first
  listing, unknown age uses 365 days.
- **Breadth**: 1 + 0.05 per extra chain, capped at 1.20.

The board ranks every rankable pre-token protocol: the 40-protocol watchlist
plus every other pre-token protocol that is not a wrapped, staked or bridged
product and not a versioned pool. Protocols whose token already trades are
shown in the live-token view with their market caps; wrapped, staked and
bridged products are set aside with the reason.

## Files

- `main.ts` — the entry program
- `lib/model.ts` — the model, the board, the farm plans, the dashboard data
- `lib/dossier.ts` — the dossier builder (dashboard screenshots + source text)
- `dashboard/` — the static page (no network, no framework)
- `screenshots/` — the board, a detail view, a filtered view

Implied values are model estimates, not prices. A protocol that records no
token may still have one its record does not carry.

---

<sub>Entered on [make.fun](https://make.fun/?ref=3cx2txww&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
