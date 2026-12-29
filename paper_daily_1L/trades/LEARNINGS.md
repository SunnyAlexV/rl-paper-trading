# Learning ledger: paper_daily_1L

_114 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 42% beat the market; mean return -1.0%, mean excess -0.6% (t -1.4); median holding 4 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 25 | -0.8% | +0.0% | -1.4% |
| momentum faded | 1 | +3.2% | +4.9% | +0.0% |
| stock-specific crash | 1 | -3.8% | -2.7% | -18.4% |
| stock-specific drift | 79 | -1.8% | -1.7% | -2.0% |
| winner | 8 | +6.7% | +8.1% | -1.6% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 70 / -0.5% | 44 / -0.8% | +0.4 pts (0.4) |
| delivery | 73 / +0.2% | 41 / -2.0% | +2.1 pts (2.1) |
| delivery trend | 104 / -0.9% | 8 / +1.6% | -2.5 pts (-1.3) |
| lower wick | 55 / -0.9% | 59 / -0.3% | -0.6 pts (-0.7) |
| volatility | 43 / +0.5% | 71 / -1.3% | +1.8 pts (2.1) |
| size | 38 / -2.7% | 74 / +0.4% | -3.1 pts (-3.4) |
| return 20d | 48 / +0.4% | 66 / -1.3% | +1.7 pts (2.0) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery high** did better by 2.1 points (t 2.1, n = 114).
- Trades entered with **volatility high** did better by 1.8 points (t 2.1, n = 114).
- Trades entered with **size low** did better by 3.1 points (t 3.4, n = 112).
- Trades entered with **return 20d high** did better by 1.7 points (t 2.0, n = 114).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.