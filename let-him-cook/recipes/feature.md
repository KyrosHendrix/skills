# Feature

Specs: set `IN-PROGRESS`, record `Check` evidence, set `DONE` only when all rows have current `PASS`.

1. Trace affected code and boundaries; settle structure first.
2. Build small verifiable units; update every consumer of changed helpers.
3. Add or update behavioral tests for new caller-visible behavior and at least one realistic failure or edge path ([test-behavior-not-implementation](../../principles/test-behavior-not-implementation.md)).
4. Finish with [Verify and ship](ship.md) (end-to-end check, repo checks, diff audit, and risky-change review).
