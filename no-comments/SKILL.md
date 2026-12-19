---
name: no-comments
description: "Run a Comment Sicko pass, fix accepted findings, and offer encodings for claimed constraints."
---

# No comments

Work inline per [HARNESSES.md](../HARNESSES.md). Scope is the caller's files or diff, or the working diff against the base branch (default `main`).

1. Read [references/comment-sicko.md](references/comment-sicko.md) and run its pass over the scope in its voice and rules. Finish the full report before judging it. **Dispatch** (only when the user asks): spawn a subagent with that brief verbatim and the scope; do not restate its rules.
2. Audit the report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags treating kept intentional code as guilty. Reshape flags on our-code surprises stay actionable; do not restore those comments. Audit missed scoped lint and TypeScript suppressions; correctness or safety suppressions stay actionable `MUST KILL`s. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace the symbol or run [why](../why/SKILL.md). Keep or restore only with exact exceptions and scoped proof. Never restore an ambiguous kill; delete any refuted or ambiguous keep. Revert a rejected pass and retry once naming the failure; reject a second, report it open, and fail `/no-comments`.
3. Fix trivial accepted flags directly (delete a dead path, drop a parameter, or use the real API). If any fix needs a reshape, sketch types, signatures, and module boundaries once for the accepted set and surrounding code before editing.
4. Remove every named workaround and land the smallest in-scope fix per [fix-root-causes](../principles/fix-root-causes.md). That principle guides intent only and never authorizes widening scope or fixing outside instances. Never bolt on symptom guards. Report out-of-scope root causes open.
5. Preserve all proven exceptions, including Rust safety explanations. For other constraint comments (`do not remove`, `do not change wording`, `talk to X before changing`), offer the cheapest in-scope type, runtime check, test, or CI lint and wait for approval (unattended runs and evals require caller pre-approval). Encode if approved, then delete the comment either way; if not approved, report the constraint open and sketch out-of-scope work.
6. Report deletion count, restored comments, retries, shape sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.
