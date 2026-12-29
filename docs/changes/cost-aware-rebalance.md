# Let the reference book carry its direction, and read the drift at the right age

The head hedges the market factor twice: once in the execution layer's
repricing and again in the joint book, which flattens the direction the
reference book is trying to carry. It also reads the slow drift with almost
no forgetting, so hours from weeks ago weigh as much as yesterday's.

- `execution.js`: drop the factor-variance penalty (`factorVariance = 0`)
  and leave factor hedging to the joint book, which settles it once on the
  result; lower the repricing risk aversion (`SYNC_GAMMA` 22.5 -> 14),
  strengthen the direction tilt (0.34e-4 -> 0.42e-4) with less inventory
  anchoring in its tanh (prev weight 15 -> 8), trust the reference more in
  calm hours (`REF_CALM` 0.57 -> 0.62), and widen the no-trade band
  (`JS_MULT` 1.35 -> 0.85, `BAND` 1.4 -> 1.7).
- `drift-phases.js`: forget old hours at a days scale (`FADING`
  0.0005 -> 0.008, a half-life of about 3.6 days instead of 58), matching
  the fair-value reversion horizon.
- `challenger.js`: charge the challenger QP more per unit traded
  (`CM_BASE` 0.08 -> 0.20) so it only turns over where the drift pays,
  with `CHAL_GAMMA` 3.5 -> 3.0.
- `index.js`: even split between the anchor and primary sleeves
  (`ANCHOR_W` 0.35 -> 0.5) and between the head and challenger books
  (`OUTER_HEAD_W` 0.3 -> 0.5).
- `volatility.js`: a smoother market GARCH (shock 0.105 -> 0.03, keep
  0.855 -> 0.94) and more trust in the bar-range variance split
  (`BETA_ERROR` 0.08 -> 0.04).

Public samples (tools/backtest.mjs, 32 paths): Sharpe about 7.69 against
the head's 6.70, positive on both 16-path halves and on sign-mirrored
samples, with the gain larger at twice the trading costs. An earlier,
larger variant of this change was trimmed back to the parts that also held
up best on independently generated synthetic paths.
