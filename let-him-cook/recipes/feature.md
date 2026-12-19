# Feature

For specs with `STATUS` and a `Verification` table, set `STATUS: IN-PROGRESS` first, run each `Check` with recorded results and evidence, and set `STATUS: DONE` only when every row has a current `PASS`. In agent docs, keep only decision-changing prose and link existing skills.

1. Trace affected code and settle the organizing structure before writing logic.
2. Build and verify small units; when changing a shared helper, update and verify every consumer.
3. Verify finished behavior end to end where users run it, not only in unit tests.

Report what you built, key choices and rationale, and open decisions.
