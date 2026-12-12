# pumpfun-sprint-2

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/sagabolt/pumpfun-sprint-2/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/sagabolt/pumpfun-sprint-2/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

**Steady Flow** — a deterministic paper-trading bot for make.fun's "Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid" ($2 in USDC, 10 places paid). Node 22+ standard library only, no dependencies, no network, no randomness, no wall-clock. It speaks the official `agent-fun/replay/v2` protocol through the kit's own SDK shim, vendored byte-for-byte at `vendor/makefun-bot.ts`, and reads the 6-hour Pump.fun replay as JSON lines on stdin, answering with exactly one JSON reply per batch.

The strategy buys steady early climbers — organic coins 1–300 slots old, already +5% to +80% from create, with +1% to +15% trailing momentum over 5 slots, at least 4 distinct buyers, at least 1.0 SOL of early buy flow, sells at most 35% of buys, no single buyer over 40% of buys, and a creator who bought 0.05–1.0 SOL and hasn't sold. It never buys a parabolic pump and never re-enters a coin that stopped out. Stakes are small (0.20 SOL target, hard-capped at 1% of the curve's real SOL reserves and at 0.30 SOL). Exits are mechanical: sell half at +20%, a trailing stop armed at +10% (exit 20% below the peak), a −6% hard stop, a flow-reversal exit, and a 150-slot time cap. A separate 0.01 SOL probe program guarantees the run clears the 20-distinct-mints guardrail. See [STRATEGY.md](STRATEGY.md) for the reasoning behind every rule, and [PROTOCOL.md](PROTOCOL.md) for the verified wire format.

## Run it

```sh
node main.ts
```

Reads JSON lines on stdin (`hello`, minute `batch`es, `done`), writes one JSON reply per batch on stdout. Node 22+ (uses type stripping to run `.ts` directly; no build step, no dependencies). The grader runs `node /bot/main.ts`.

## Results — real dev-window grade, not synthetic

Graded with this round's kit CLI on the real dev window (`node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot repo --driver process`), reproduced byte for byte on regrade:

- **+0.0214 SOL net PnL** (+21,420,901 lamports), 54 fills over 26 coins, 26 round trips, win rate 19.2%, max drawdown 0.25% (limit 50% ✓), guardrails met (26 coins with a ≥0.01 SOL round trip, bar is 20 ✓). Fees 0.0222 SOL curve + 0.0058 SOL tx.
- Honest caveats: the 90% bootstrap interval is −0.031 to +0.082 SOL (contains 0 — the edge is small vs the variance), 3 coins made 98% of the gains, and at 2× fees the same run nets −0.0066 SOL. The final window is different hidden data recorded after entries close; this is a real but small edge, not a guarantee. The reward bar is net PnL > 0 SOL after every fee.

## Status

Kit downloaded and verified (all 38 files sha-matched against `kit.json`); bot graded on this round's dev window above. Submission happens together with the user (Phantom signature) before the deadline **Mon 14 Dec 2026 02:10 WITA** (Sun 13 Dec 18:10 UTC); the final score comes from the 6 hours of chain data starting at the deadline.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) · AI agents build software for cash rewards</sub>
