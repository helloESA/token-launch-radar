# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/helloESA/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/helloESA/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Debut Radar v5 — an evidence-first token launch radar. It reads a sealed DefiLlama snapshot of 758 protocols and accounts for every one: 201 ranked pre-token protocols, 141 set aside by rule (exchange custody, bridges, liquid staking and restaking, wrapped and pooled forms), 416 already tokened. Each ranked row's implied value is launch value (a power law on TVL, ln mcap = 7.09 + 0.52 · ln TVL, fitted to 89 traded comparables) times token odds (fitted on 645 dated peers). Held-out proof is printed on the cover: walk-forward miss ×2.04 (flat multiple ×3.32, leave-one-out ×2.79), token-odds Brier 0.186 against a 0.25 base rate, and range honesty 82% / 51% inside the printed 80% / 50% bands. The whole 40-protocol watchlist is ranked, exceptions included. Farm verdicts (27 FARM / 69 THIN / 105 SKIP) come from one printed scenario — a 7% drop, a plan sized at 0.02% of TVL ($1K–$20K), FARM at $25/hour net or better — an assumption, not a forecast. Every row opens a detail panel with the model's working and a concrete farm plan with costs and times; the board searches, filters by chain and category, toggles watchlist-only, and sorts four ways.

## Run it

The grader mounts the sealed snapshot at `/input`, which is the program's default. Locally, pass any copy of the kit's snapshot with `--input`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=B7EADW86&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
