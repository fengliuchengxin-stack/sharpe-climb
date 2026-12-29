# Settle factor hedging once, and read the drift at the right age

The head hedges the market factor twice: once in the execution layer's
repricing and again in the joint book, which flattens the direction the
reference book is trying to carry. It also reads the slow drift with almost
no forgetting, so hours from weeks ago weigh as much as yesterday's.

- `execution.js`: drop the factor-variance penalty (`factorVariance = 0`)
  and leave factor hedging to the joint book, which settles it once on the
  result; lower the repricing risk aversion (`SYNC_GAMMA` 22.5 -> 14),
  strengthen the direction tilt (0.34e-4 -> 0.45e-4) with less inventory
  anchoring in its tanh (prev weight 15 -> 8), trust the reference more in
  calm hours (`REF_CALM` 0.57 -> 0.63), widen the no-trade band
  (`JS_MULT` 1.35 -> 1.0, `BAND` 1.4 -> 2.2), anchor more to the head book
  (`HEAD_ANCHOR` 0.2 -> 0.3), step less on the first book
  (`STEP_INIT` 0.8 -> 0.5), soften the stress gamma lift, and flip the
  JITOSOL/SOL pair tilt sign.
- `drift-phases.js`: forget old hours at a days scale (`FADING`
  0.0005 -> 0.008, a half-life of about 3.6 days instead of 58), matching
  the fair-value reversion horizon; lower the no-drift prior
  (`NO_DRIFT` 0.25 -> 0.10) and widen the phase contrast
  (`WEAK`/`STRONG` 0.65/1.35 -> 0.55/1.5).
- `joint-book.js`: trust the reference book more (`REFERENCE` 55 -> 90),
  wind down earlier (`WIND_DOWN` 100 -> 350), and make the stress switch
  asymmetric: leaving stress forces a decision, entering it waits for the
  next scheduled one.
- `challenger.js`: charge the challenger QP more per unit traded
  (`CM_BASE` 0.08 -> 0.20) so it only turns over where the drift pays,
  with `CHAL_GAMMA` 3.5 -> 2.5.
- `index.js`: even split between the anchor and primary sleeves
  (`ANCHOR_W` 0.35 -> 0.5) and between the head and challenger books
  (`OUTER_HEAD_W` 0.3 -> 0.5), more slow momentum (`PRIM_MOM`
  0.06 -> 0.15) with less damping (`MOM_DAMP` 0.55 -> 0.3).
- `volatility.js`: a slower market GARCH (shock 0.105 -> 0.05, keep
  0.855 -> 0.91) and more trust in the bar-range variance split
  (`BETA_ERROR` 0.08 -> 0.04).

Public samples (tools/backtest.mjs, 32 paths): Sharpe about 7.78 against
the head's 6.70 (delta about +1.08, SE about 0.31), with the gain larger
at twice the trading costs (delta about +1.28). This is the fuller variant
of an earlier trimmed submission, restored after that version was checked.
