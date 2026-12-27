# Anchor-heavy calibration: wider execution band, stronger anchor sleeve

The head blends its anchor sleeve at 35% against the primary drift sleeve,
reprices hourly inside a 1.4-cost execution band, and anchors the executed
book 20% to the raw reference. This change recalibrates that stack:

- ANCHOR_W 0.35 -> 0.65 and ANCHOR_GAMMA 12.2 -> 18: the anchor sleeve
  carries more of the baseline book, sized more conservatively.
- Execution BAND 1.4 -> 4 and HEAD_ANCHOR 0.2 -> 0: fewer, larger
  repricing trades; no stale-reference drag on the executed book.
- Joint-book AVERSION 38 -> 48: a smaller, cheaper joint book.
- Challenger CHAL_GAMMA 3.5 -> 1.5, ANC_LAMBDA 2.0 -> 3.0,
  MKT_DRIFT_GAIN 0.75 -> 0.4, B_RES_W 0.85 -> 1.0: a more anchored
  challenger that leans less on the market-drift tracker.

Public-sample backtest (tools/backtest.mjs, 32 paths): Sharpe 6.88 vs head
6.70, mean gross 0.52, turnover 0.94x the head's, gain survives doubled
costs. Mirrored and time-shifted variants of the samples show gains of
0.18-0.28. The markets are simulated; this is a claim about the
generator's process, nothing more.
