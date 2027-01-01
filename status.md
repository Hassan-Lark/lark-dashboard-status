# Lark Dashboard - Nightly Sync Report

- **Run (local / ET):** 2026-12-31 20:00
- **Run (New York):** 2026-12-31 20:00 EST
- **Outcome:** SUCCESS - refreshed and deployed

## Summary

| Step | Result |
|---|---|
| Ticker universe | 18 symbols |
| Historical prices | 17 rows added - latest 2026-12-31 - 1 ticker(s) with no data: GC=F |
| Live prices | 18 symbols refreshed |
| FX (CAD/USD) | 1 CAD = 0.6928 USD (2026-12-31) |
| Cache stamp | PRELOAD_TS = Dec 31, 2026 8:00 PM |
| Deploy | (dashboard deployed) |

_Note: fund NAVs and new transactions are entered manually and are not part of this automated nightly sync - it refreshes market prices, FX, and redeploys the current dashboard._

## Errors / notes

- GC=F: Yahoo reports no price data (possibly delisted / symbol change) - non-fatal, last known price kept
