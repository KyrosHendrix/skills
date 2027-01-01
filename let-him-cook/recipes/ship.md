# Verify and ship

Mandatory before every commit, push, PR, and non-trivial code completion (commit, push, or open a PR only when asked). Follow [prove-it-works](../../principles/prove-it-works.md).

1. **Audit:** inspect `git status --short`, full diff against base/`HEAD`, and scoped untracked contents. Drop only your debug leftovers; exclude unrelated user work (ask on overlap); check secrets and updated callers.
2. **Match shipped state:** commit—staged snapshot equals checked tree (or audit and check the staged tree directly) and reconfirm before committing; push—outgoing range matches checked tree; PR—head/base refs match verified pushed candidate and reviewed range.
3. **Verify:** run applicable repo checks (types, lint, build, tests from scripts/CI) without weakening/suppressing them, plus an end-to-end and failure/edge check on the real surface ([test-behavior-not-implementation](../../principles/test-behavior-not-implementation.md)).
4. **Risky diffs:** for cross-module, auth/state/concurrency, or contract changes, run [interrogate](../../interrogate/SKILL.md) inline and offer [dormammu](../../dormammu/SKILL.md) (or run when asked). Reuse valid approval for the unchanged candidate; any edit restarts steps 1–3 and invalidates review on changed behavior.
5. **Hard stop:** fix minimally; two failed fixes on one gate -> [attack-the-premise](../../principles/attack-the-premise.md); escalate stalls/oscillation. **Block shipping** unless every applicable check passes (no `FAIL`/`BLOCKED`/`SKIPPED`; note missing checks) and no verified intent-breaking, `blocker`, or `should` finding is open, unless the user explicitly overrides.
