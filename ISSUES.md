# Known issues

## 1. Weekend special sessions are treated as corporate actions (found 27 Nov 2026; FIXED 27 Nov 2026)

**Fixed** in `alpha/bhav_panel.py` (fix (b), market-wide rule), see the "Fix, 27 Nov 2026 (data)" entry in PREREGISTRATION.md.

`data_download_bhav.py` downloads weekdays only, so special weekend sessions (Budget days on a weekend, Diwali Muhurat
trading, exchange test sessions) are missing. The next weekday's bhavcopy carries that session's close as PREVCLOSE, so
`alpha/bhav_panel.py` sees PREVCLOSE / last close != 1 for most stocks and records a "corporate-action factor"
(any mismatch of 0.5% or more).

Effects:
- **Research panel:** that session's price move is removed from back-adjusted prices (a handful of days since 2011,
  e.g. 2 Mar 2015, 3 Feb 2020, 29 Oct 2019, 21 May 2024, 2 Feb 2026). Small effect on backtests.
- **Live paper trader (`alpha/paper_trade.py`, step 1b):** share counts of holdings are divided by that factor. On
  9 Nov 2026 (after Muhurat trading on Sunday 8 Nov) 77% of stocks showed a mismatch of 0.5% or more; the primary's
  holdings were small enough that rounding left every count unchanged (checked against its state on 6 and 9 Nov),
  and the Rs 10L accounts started on 16 Nov. **No live damage so far**, but a future weekend session would wrongly
  change share counts in the larger accounts.

Possible fixes (Sunny to decide; a fix to trading code is a separate dated commit, per PREREGISTRATION.md):
(a) download every calendar day (non-trading days return 404 and are skipped), so weekend sessions are ordinary
trading days; or (b) only accept a factor that is confirmed by an NSE corporate-action record or is a large split-like
jump. Next known risk date: any weekend special session announced by NSE.

## 2. Missed daily runs, 7–24 Dec 2026 (found 28 Dec 2026; REPLAYED 1 Jan 2027)

The daily run did not run for 14 sessions, and the 28 Dec run stepped each account once across the gap (late fills, no
NAV rows, skipped corporate actions, e.g. the SBCL 2:1 bonus in the primary). Replaced by a day-by-day replay with no
lookahead: see "Fix, 1 Jan 2027 (operations)" in PREREGISTRATION.md. Still open: why the job did not run, and there is
no alert when it does not (monthly review 2026-12, proposal 3); `paper_trade.py` still applies corporate actions only on
the day it processes, so any future multi-day step would skip them again (proposal 1).

## 3. Renamed stocks lose their price 500 trading days after the rename (found 1 Jan 2027; OPEN)

`alpha/bhav_panel.stitch_renames` keys a renamed stock by its OLD symbol while the 500-day window
(`roll_window.py`) still contains a day under that name. When the window rolls past the last old-name file, the same
stock reappears under its NEW symbol. A holding recorded under the old symbol then has no price: it is valued at zero
(`p_close` falls back to 0), it is not counted as held by the band rules (so a replacement can be bought next to it),
and orders for it cannot fill. It hit in December 2026 because two renames from December 2024 rolled out:
IIFLSEC → IIFLCAPS (ISIN INE489L01022, last old-name file 2 Dec 2024), held by `paper_daily_10L` (150 shares),
`paper_daily_1L` (14) and `paper_hi_10L` (117); and GMRINFRA → GMRAIRPORT (INE776C01039, last old-name file
10 Dec 2024), bought by `paper_null_10L` (489 shares on 11 Dec 2026, zero from 18 Dec). This is what fails
`check_integrity.py` and `tests/test_integrity.py` since 28 Dec. Possible fixes (Sunny to decide; a dated fix entry):
key stocks by ISIN, or map held old symbols to the current symbol for the same ISIN before each run.

## Engine tests (added 27 Nov 2026)

`tests/` (run: `python3 -m pytest -q tests`): costs (STT rounding, DP, stamp, ETF fees), tax (rates, exemption, set-off,
carry-forward and expiry, FIFO and holding period), corporate-action factors on synthetic bhavcopies (recorded split,
unrecorded split, weekend special session, ordinary fall; the weekend test fails on the pre-fix code), ETF price parsing,
and `check_integrity.py` (ledger hashes, dates, lots vs shares, NAV = cash + holdings), including tampered, wrong-NAV
and mismatched-lots synthetic accounts. Not yet covered: delistings, circuit-locked fills, dividends.
