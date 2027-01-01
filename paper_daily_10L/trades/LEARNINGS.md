# Learning ledger: paper_daily_10L

_393 closed trades. Analysis only: patterns here are hypotheses, never changes to this account._

Overall: 52% beat the market; mean return +0.2%, mean excess +0.5% (t 2.4); median holding 4 days.

## By diagnosis

| Diagnosis | Trades | Mean return | Mean excess | Mean worst point |
|---|---|---|---|---|
| market-driven | 85 | -0.5% | -0.0% | -1.3% |
| stock-specific crash | 2 | -5.0% | -3.9% | -21.4% |
| stock-specific drift | 263 | -0.8% | -0.6% | -1.6% |
| winner | 43 | +8.0% | +8.6% | -0.9% |

## By symptom at entry (top vs bottom half of the universe)

| Symptom at entry | High: n / mean excess | Low: n / mean excess | Difference (t) |
|---|---|---|---|
| momentum | 259 / +0.8% | 132 / -0.1% | +0.9 pts (2.2) |
| delivery | 245 / +0.9% | 146 / -0.2% | +1.1 pts (2.4) |
| delivery trend | 343 / +0.3% | 44 / +2.4% | -2.1 pts (-2.3) |
| lower wick | 178 / +0.7% | 213 / +0.3% | +0.4 pts (1.0) |
| volatility | 169 / +0.9% | 222 / +0.2% | +0.6 pts (1.4) |
| size | 117 / -0.3% | 270 / +0.8% | -1.1 pts (-2.7) |
| return 20d | 164 / +1.0% | 227 / +0.2% | +0.8 pts (1.8) |

## Candidate hypotheses (n >= 30 and |t| >= 2)

- Trades entered with **momentum high** did better by 0.9 points (t 2.2, n = 391).
- Trades entered with **delivery high** did better by 1.1 points (t 2.4, n = 391).
- Trades entered with **delivery trend low** did better by 2.1 points (t 2.3, n = 387).
- Trades entered with **size low** did better by 1.1 points (t 2.7, n = 387).

A candidate becomes a test only through a dated, pre-registered new paper account (27 Nov 2026 safeguards), counted in research/TRIALS.md; the running accounts never change. Several symptoms are checked at once, so about 1 in 3 accounts would show a |t| >= 2 pattern by chance alone.