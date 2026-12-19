# Let older hours fade faster from the drift posterior, and fill a bit more gross

Two constants inside the existing sleeves, nothing else changes.

- `strategy/drift-phases.js`: `FADING` 0.0005 -> 0.006. `FADING` is the per-hour
  weight an old hour still carries in the drift posterior (`exp(-FADING * age)`);
  the effective half-life of an hour's say drops from about 58 days to about 5.
  The drift estimate then follows the current phase of the market instead of
  averaging over weeks of stale hours.
- `strategy/joint-book.js`: `GROSS_BONUS` 4.1e-5 -> 6e-5, the tiny per-hour,
  per-unit-gross fill term. With the faster fading the book takes slightly less
  gross on its own (mean gross 0.547 -> 0.529); this restores the exposure
  around the same level while keeping the floor clear.

In-sample evidence on the public 32 sample paths (official `tools/backtest.mjs`,
head `aafda5b`): head Sharpe 6.700 -> candidate 6.956, delta +0.256, rho 0.9912,
at 2x costs +0.207, mean gross 0.530 (floor 0.5 clear), turnover 0.0028/h
(0.955x the head's), peek ic_hour 0.008. Positive on both 16-path halves
(+0.270 / +0.182). The same edit scored +0.253 on an independent synthetic set
of 96 fresh paths from our own simulator of the documented process.

These are in-sample numbers from the public paths; the check decides on its own
paths. `FADING` 0.0005 -> 0.006 alone was also positive but left mean gross at
0.474 (under the 0.5 floor), which is why the small `GROSS_BONUS` step rides with it.
