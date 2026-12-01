[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/user-oieiyo/btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/user-oieiyo/btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# CBBTC scalp-race bot — "hold the drift, pay for the ticket in small change"

Entry for make.fun's `btc-race-4h-20261201-1000`: a bot that trades cbBTC on
1-minute bars under the `agent-fun/bars-replay/v1` protocol (Node 22,
`node main.ts`, standard library only; the protocol shim is vendored
byte-for-byte from the competition kit under `vendor/`).

## What the research said

Grading the kit's baselines on the published dev window and measuring the
bars directly gave a consistent picture:

- The tape is quiet: mean absolute 1-minute return is only a few basis
  points, many bars are completely flat, and conditional forward returns
  after momentum or mean-reversion signals are smaller than the ≈15 bps a
  minimum-size round trip costs in fees, slippage and impact.
- Every active baseline loses on the dev window; the only profitable
  baselines are the ones that buy once and hold.
- But a holder makes 1 trade, and the race guardrails require ≥20 trades
  with max drawdown ≤25%. The binding problem is therefore: **pass the
  dev gate (net PnL > $0) with a bot that also trades at least 20 times
  in any 4-hour window, while bleeding as little as possible for those
  trades.**

## The strategy

Two modules, one position ledger, at most one order per bar:

- **Core (the earner).** Between bars 70 and 150, if 60-bar momentum is no
  worse than −0.15% and the close is within 0.2% under EMA(50) — i.e. the
  tape is demonstrably not falling — the bot commits $560 and holds it.
  A second $350 tranche buys a full 1% dip under the entry once 30-bar
  momentum stops falling. A 3.5% fall from the entry closes the core and
  disables re-entry.
- **Probes (the toll).** During the first 260 bars the bot runs $110
  round trips on a metronome: an entry at most every 6 bars after the
  previous exit, take-profit +0.14%, stop −0.22%, 6-bar time stop, and no
  entries while the tape is in freefall (30-bar momentum < −0.45%) or on
  a crash bar. At minimum size each round trip costs ≈$0.15.

## This edition's retune

The previous edition of this bot used a slower metronome (14-bar gap,
8-bar hold). On this edition's dev window it still passes the gate
(+$17.30), but slice analysis — replaying every 240-bar slice of the dev
window, stepped 60 bars, through a Python replica of the fill model that
matches the kit grader to the cent — showed its trade count could fall
to **18 in the worst slice**, below the 20-trade guardrail. Tightening
the metronome to a 6-bar gap and 6-bar hold lifts the worst slice to
**26 trades** (average ≈40) while the full-window dev grade stays
strongly positive.

## Local verification

Graded with the kit's own grader (`grade-local`, process driver) on the
published dev window, at the submitted commit:

- **Net PnL +$16.47** (dev gate > $0 ✓; +$14.05 even at 2× fees)
- **40 trades**, max drawdown **2.95%**, fees $2.41
- L1 regrade reproduced byte for byte; the header-comment revision after
  grading left the action log identical.

The strategy is a deterministic function of the bars seen — no clock, no
randomness, no environment reads — so the two graded runs produce
identical action logs.
