# Performance

1. Measure repeatable baseline ([explain-the-number](../../principles/explain-the-number.md)).
2. Profile first.
3. Try cheapest first until target: skip, cache, do less, defer, move off critical path, parallelize, optimize.
4. Measure one change at a time, revert any behavior break, and finish with [Verify and ship](ship.md).
