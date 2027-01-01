# Learning ledger: paper_daily_10L

_378 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 52% beat the market; mean return +0.2%, mean excess +0.5% (t 2.3); median holding 4 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 81 | -0.5% | +0.0% | -1.3% |
| stock-specific crash | 2 | -5.0% | -3.9% | -21.4% |
| stock-specific drift | 255 | -0.8% | -0.6% | -1.6% |
| winner | 40 | +8.1% | +8.6% | -1.0% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 252 / +0.7% | 124 / +0.0% | +0.7 pts (1.7) |
| delivery | 238 / +0.9% | 138 / -0.1% | +1.0 pts (2.2) |
| delivery trend | 332 / +0.3% | 40 / +2.2% | -2.0 pts (-2.1) |
| lower wick | 175 / +0.7% | 201 / +0.3% | +0.4 pts (1.0) |
| volatility | 160 / +0.7% | 216 / +0.3% | +0.4 pts (1.0) |
| size | 112 / -0.4% | 260 / +0.8% | -1.2 pts (-3.0) |
| return 20d | 158 / +0.9% | 218 / +0.2% | +0.8 pts (1.7) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **delivery high** did better by 1.0 points (t 2.2, n = 376).
- Trades entered with **delivery trend low** did better by 2.0 points (t 2.1, n = 372).
- Trades entered with **size low** did better by 1.2 points (t 3.0, n = 372).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.