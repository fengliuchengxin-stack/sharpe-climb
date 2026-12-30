# Minimal rebalance: faster drift fading, cheaper sync, stronger challenger prior

Third attempt, deliberately minimal after two fuller variants failed to
reproduce on the desk's hidden paths. Only three single-constant changes
from head, each kept because it helped on the public samples without
giving the gain back on independently generated out-of-sample paths:

- `strategy/drift-phases.js`: FADING 0.0005 -> 0.004. Old hours say less
  about today's drift; the drift posterior tracks regime changes sooner
  instead of averaging over stale evidence.
- `strategy/execution.js`: SYNC_GAMMA 22.5 -> 14. The synchronised book
  is less risk-averse, so it holds a fuller gross instead of leaving the
  drift signal half-invested.
- `strategy/challenger.js`: CM_BASE 0.08 -> 0.2. The challenger sleeve
  starts from a stronger common-drift prior.

Public samples (official backtest, 32 paths): Sharpe 6.70 -> 6.92,
delta +0.224 (SE 0.122), delta at double costs +0.256, mean gross 0.521,
peek ic 0.0045. On self-generated out-of-sample paths the delta stays
positive (+0.016), unlike the fuller variants.
