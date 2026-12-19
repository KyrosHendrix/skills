# Performance

1. Use [explain-the-number](../../principles/explain-the-number.md) to rule out confounders when measuring a repeatable, error-free baseline.
2. Profile to ground hypotheses; never claim limits without measuring.
3. Try fixes cheapest first, stopping at target: skip work, cache it, do less, defer it, move off the critical path, parallelize, then do it cheaper.
4. Measure and log one change at a time; never stack untested changes. Correctness and simplicity outrank speed: revert behavior breaks, keep equally fast simplifications, and change approach on plateaus.

Report baseline, result, delta, and measurement location.
