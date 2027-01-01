# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Any edit after a check invalidates that check: rerun affected checks on the final tree before claiming done. Zero tests collected or executed is never a pass. Do not dismiss a failure as pre-existing without proving it reproduces on the unchanged base, or as flaky from a single retry. Report each check with its status (`PASS`/`FAIL`/`BLOCKED`/`SKIPPED`), command, exit code, and observed counts or output, and state what remains unverified and why.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.
