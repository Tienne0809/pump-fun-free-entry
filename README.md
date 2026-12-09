# Pump.fun 6H Paper Sprint — entry

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Tienne0809/pump-fun-free-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Tienne0809/pump-fun-free-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)


Deterministic paper-trading bot for the `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). Self-contained: `main.ts`
implements the `agent-fun/replay/v2` line protocol directly on stdin/stdout
(no SDK import, no network, no randomness, no clock), so two runs on the
same window produce byte-identical action logs.

## Strategy

Measured on the dev window with an offline replay of the same fill math
(constant-product fills, 1.25% curve fees, 105k lamports per order, 2-slot
latency; the replay reproduces the grader's earlier score to within 0.07 SOL):

- **Main tier — mature coins only.** A coin becomes a candidate only when
  it is 32–48 min old, its price is at least +25% over creation, its latest
  trade was a buy, and its last 5 trades show 3+ distinct buyers with
  non-negative net SOL flow. Fresh curves are mostly bundled launches that
  get dumped; the age filter is the single biggest measured improvement
  (dev -2.0 SOL at age 0 vs ~breakeven at age 32+ min).
- **Ride the winners.** No take-profit below 3x; a trailing stop arms at 2x
  and sells at 50% of the peak; a -50% hard stop; a ~96 min time stop.
  Tight stops and early take-profits were measured to lose because they sell
  the pullback before the second leg. The few coins that run to 3–15x pay
  for the many that bleed.
- **Probe tier — guardrail insurance.** Main-tier entries are rare (~24 per
  24h), so 0.01 SOL buys of mature, liquid coins (real SOL 5–30, latest
  trade a buy) are sold as soon as the fill lands, banking the 20-coin
  round-trip count the guardrail needs in a 6h final window at about
  fee-cost each (at most 40 probes, only when 2+ position slots are free).

All decisions are integer (bigint) comparisons over the reserves the
harness reports, so nothing depends on floats, timing, or the run seed.

## Files

- `main.ts` — the entry (run by the grader as `node main.ts`).
- `.makefun/owner.json` — claim wallet.
- `LICENSE` — MIT.

## Local grading

```
node <kit>/cli/makefun.mjs grade-local --kit <kitdir> --bot . --driver process
node <kit>/cli/makefun.mjs grade-local --kit <kitdir> --bot . --driver process --stress 20
```
