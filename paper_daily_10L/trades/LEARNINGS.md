# Learning ledger: paper_daily_10L

_201 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 51% beat the market; mean return +0.1%, mean excess +0.6% (t 1.9); median holding 5 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 49 | -0.8% | -0.1% | -1.6% |
| stock-specific crash | 2 | -5.0% | -3.9% | -21.4% |
| stock-specific drift | 128 | -0.9% | -0.6% | -1.8% |
| winner | 22 | +8.3% | +9.4% | -1.3% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 135 / +0.7% | 65 / +0.5% | +0.1 pts (0.2) |
| delivery | 125 / +0.9% | 75 / +0.1% | +0.8 pts (1.3) |
| delivery trend | 175 / +0.3% | 21 / +3.1% | -2.9 pts (-2.2) |
| lower wick | 81 / +1.1% | 119 / +0.3% | +0.7 pts (1.1) |
| volatility | 87 / +1.2% | 113 / +0.2% | +0.9 pts (1.5) |
| size | 56 / -0.3% | 140 / +1.0% | -1.3 pts (-2.2) |
| return 20d | 88 / +1.2% | 112 / +0.1% | +1.1 pts (1.7) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery trend low** did better by 2.9 points (t 2.2, n = 196).
- Trades entered with **size low** did better by 1.3 points (t 2.2, n = 196).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.