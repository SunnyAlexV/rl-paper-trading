# Learning ledger: paper_daily_1L

_84 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 33% beat the market; mean return -1.5%, mean excess -1.5% (t -3.1); median holding 3 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 17 | +0.1% | +0.1% | -0.6% |
| stock-specific crash | 1 | -3.8% | -2.7% | -18.4% |
| stock-specific drift | 64 | -2.1% | -2.2% | -2.0% |
| winner | 2 | +7.6% | +6.7% | -3.4% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 55 / -1.1% | 29 / -2.4% | +1.3 pts (1.4) |
| delivery | 54 / -0.3% | 30 / -3.8% | +3.5 pts (3.3) |
| delivery trend | 79 / -1.7% | 3 / +0.3% | -2.1 pts (-1.2) |
| lower wick | 43 / -1.9% | 41 / -1.2% | -0.8 pts (-0.8) |
| volatility | 33 / -0.1% | 51 / -2.4% | +2.3 pts (2.4) |
| size | 34 / -2.8% | 48 / -0.9% | -1.9 pts (-1.9) |
| return 20d | 36 / -0.4% | 48 / -2.4% | +2.0 pts (2.2) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery high** did better by 3.5 points (t 3.3, n = 84).
- Trades entered with **volatility high** did better by 2.3 points (t 2.4, n = 84).
- Trades entered with **return 20d high** did better by 2.0 points (t 2.2, n = 84).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.