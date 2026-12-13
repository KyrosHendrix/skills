---
name: no-comments
description: "Run Comment Sicko and fix accepted findings."
---

# No comments

Use caller scope or the working diff against base (default `main`).

1. Run [Comment Sicko](references/comment-sicko.md) inline per [HARNESSES.md](../HARNESSES.md). Finish its report before judging.

   **Dispatch** (only when the user asks): give a subagent the scope and verbatim brief.

2. Reject code edits, scope violations, protected deletions and false `MUST KILL` flags, including intentional keeps. Audit missed lint and TypeScript suppressions. Mark safety or correctness suppressions and our own code surprises `MUST KILL`. Check vague warnings with [why](../why/SKILL.md). Keep or restore only proven exceptions. Delete doubtful keeps. Revert rejected edits. Retry once with the reason, then report and fail if rejected again.
3. Fix trivial flags directly. Otherwise sketch types, signatures and module boundaries first.
4. Remove named workarounds. Apply the smallest [root fix](../principles/fix-root-causes.md) within scope. Never add symptom guards. Outline remaining work.
5. Preserve proven external exceptions. For "do not remove" or similar constraints, offer the cheapest scoped type, runtime check, test or lint. Await approval. Unattended runs and evals require preapproval. Encode if approved, then delete the comment either way.
6. Report deletion count, restorations, retries, design, fixes, offers, encodings, unenforced constraints and outstanding work.
