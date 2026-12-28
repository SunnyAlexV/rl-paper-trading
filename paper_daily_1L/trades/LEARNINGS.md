# Learning ledger: paper_daily_1L

_100 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 40% beat the market; mean return -1.1%, mean excess -0.9% (t -1.8); median holding 3 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 20 | -0.2% | +0.2% | -1.0% |
| stock-specific crash | 1 | -3.8% | -2.7% | -18.4% |
| stock-specific drift | 73 | -1.9% | -1.9% | -2.0% |
| winner | 6 | +7.2% | +8.2% | -1.5% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 61 / -0.6% | 39 / -1.3% | +0.7 pts (0.7) |
| delivery | 62 / -0.0% | 38 / -2.2% | +2.2 pts (2.0) |
| delivery trend | 94 / -1.1% | 4 / +2.6% | -3.7 pts (-1.4) |
| lower wick | 48 / -1.4% | 52 / -0.4% | -1.1 pts (-1.1) |
| volatility | 35 / +0.1% | 65 / -1.4% | +1.5 pts (1.6) |
| size | 36 / -2.7% | 62 / +0.1% | -2.8 pts (-2.8) |
| return 20d | 42 / +0.2% | 58 / -1.7% | +1.9 pts (2.0) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery high** did better by 2.2 points (t 2.0, n = 100).
- Trades entered with **size low** did better by 2.8 points (t 2.8, n = 98).
- Trades entered with **return 20d high** did better by 1.9 points (t 2.0, n = 100).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.