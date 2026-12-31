# Learning ledger: paper_daily_1L

_127 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 46% beat the market; mean return -0.9%, mean excess -0.4% (t -0.8); median holding 4 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 32 | -0.9% | +0.1% | -1.6% |
| momentum faded | 1 | +3.2% | +4.9% | +0.0% |
| stock-specific crash | 1 | -3.8% | -2.7% | -18.4% |
| stock-specific drift | 83 | -1.9% | -1.7% | -2.0% |
| winner | 10 | +7.7% | +9.4% | -1.4% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 79 / +0.1% | 48 / -1.0% | +1.1 pts (1.2) |
| delivery | 81 / +0.2% | 46 / -1.4% | +1.6 pts (1.6) |
| delivery trend | 114 / -0.7% | 11 / +2.5% | -3.2 pts (-1.6) |
| lower wick | 58 / -0.6% | 69 / -0.1% | -0.5 pts (-0.5) |
| volatility | 48 / +0.8% | 79 / -1.1% | +1.9 pts (2.2) |
| size | 40 / -2.5% | 85 / +0.6% | -3.1 pts (-3.4) |
| return 20d | 54 / +1.0% | 73 / -1.3% | +2.3 pts (2.6) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **volatility high** did better by 1.9 points (t 2.2, n = 127).
- Trades entered with **size low** did better by 3.1 points (t 3.4, n = 125).
- Trades entered with **return 20d high** did better by 2.3 points (t 2.6, n = 127).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.