---
name: no-comments
description: "Audit and remove unnecessary comments, fix accepted findings, and propose encodings for claimed constraints."
---

# No comments

Work inline per [HARNESSES.md](../HARNESSES.md). Scope: caller's files/diff, else working diff against `main`.

1. Read [references/comment-sicko.md](references/comment-sicko.md) and finish its pass before judging. **Dispatch** (only when asked): spawn a subagent with that brief verbatim and the scope.
2. Audit report and diff. Reject app-code edits, scope escapes, and exception deletions. Check missed lint/TS suppressions (correctness/safety suppressions stay `MUST KILL`). Trace symbols and git history before judging `IMPORTANT`/`do not remove` notes. Restore proven exceptions and unencoded constraints; leave other kills deleted. Revert a bad pass and retry once; on a second, reject, revert, report, and stop.
3. Fix trivial accepted flags directly; sketch types/boundaries once if reshaping is needed.
4. Remove named workarounds with the smallest in-scope fix per [fix-root-causes](../principles/fix-root-causes.md). Report out-of-scope causes open.
5. Keep proven exceptions, including Rust safety notes. For other constraint comments, propose the cheapest check/type/test/lint and wait for approval; delete only after the encoding passes; otherwise keep it and report it.
6. Report deletions, restores, retries, fixes, encoding offers/results, and open constraints.
