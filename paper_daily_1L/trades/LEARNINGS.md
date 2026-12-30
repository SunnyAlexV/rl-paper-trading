# Learning ledger: paper_daily_1L

_120 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 44% beat the market; mean return -1.0%, mean excess -0.5% (t -1.2); median holding 4 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 28 | -0.9% | +0.0% | -1.5% |
| momentum faded | 1 | +3.2% | +4.9% | +0.0% |
| stock-specific crash | 1 | -3.8% | -2.7% | -18.4% |
| stock-specific drift | 82 | -1.8% | -1.6% | -2.0% |
| winner | 8 | +6.7% | +8.1% | -1.6% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 74 / -0.4% | 46 / -0.8% | +0.4 pts (0.5) |
| delivery | 76 / +0.2% | 44 / -1.8% | +2.0 pts (2.0) |
| delivery trend | 108 / -0.7% | 10 / +1.2% | -2.0 pts (-1.2) |
| lower wick | 56 / -0.9% | 64 / -0.2% | -0.7 pts (-0.8) |
| volatility | 46 / +0.5% | 74 / -1.2% | +1.7 pts (2.1) |
| size | 40 / -2.5% | 78 / +0.4% | -3.0 pts (-3.3) |
| return 20d | 49 / +0.4% | 71 / -1.1% | +1.6 pts (1.9) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery high** did better by 2.0 points (t 2.0, n = 120).
- Trades entered with **volatility high** did better by 1.7 points (t 2.1, n = 120).
- Trades entered with **size low** did better by 3.0 points (t 3.3, n = 118).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.