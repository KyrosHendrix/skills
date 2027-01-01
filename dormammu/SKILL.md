---
name: dormammu
description: "Use /dormammu or say dormammu for a multi-round review loop before committing, pushing, or opening a PR. Fresh reviewer subagents on request."
---

# Dormammu

Work inline by default per [HARNESSES.md](../HARNESSES.md): re-read the candidate diff fresh from disk, write the full review before answering as the author, and offer a fresh reviewer subagent in one line. Never commit, push, or open a PR during the loop; approval grants no permission to ship.

**Dispatch** (only when the user asks): follow [HARNESSES.md](../HARNESSES.md). Start one fresh read-only subagent per round, never in parallel, with no nested subagents. Honor any user-named model and effort (stop and ask if unavailable; never switch silently); otherwise pick **another model family**, or a fresh session-model subagent marked "single-family" if unavailable. Keep the same reviewer model across rounds; if subagents are unavailable, say so and review inline.

## Scope

- Budget 3 rounds (5 for security, auth, permissions, data loss, concurrency, or on request).
- Run `git status --short`; exclude unrelated work and ask if it overlaps. Pin base SHA (`git merge-base HEAD <base-ref>`, or `HEAD` for uncommitted work only).
- Inspect the full candidate snapshot: working-tree diff, staged diff (`git diff --cached`) when they diverge, and scoped untracked files. Record `git diff --shortstat <base> -- <paths>` and any staged/unstaged mismatch.
- Run applicable repo checks before round 1; record missing checks and baseline proof for any pre-existing failures.

## Review brief

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <path>. Base: <sha>. Scope: <paths>. Exclude: <unrelated work>.
Inspect the candidate snapshot: git diff <base> -- <paths>, git diff --cached -- <paths> if staged differs, and untracked files: <list>.
Intent: <1-2 sentences>. Checks: <results and gaps>.

Read surrounding code and callers. Prove bugs or intent mismatches.
Skip style. Flag unnecessary code, guards, or tests to delete, trim, or fold.
Request a test only for a realistic regression existing checks miss, and say why.
Blocker breaks intent; should is a bug callers will hit; everything else is a nit.
Reply with:
VERDICT: APPROVE|CHANGES
S<n> [blocker|should|nit] <file>:<line> <issue and evidence>. Fix: <smallest change>
```

## Resolve and converge

Verify every finding and severity per [prove-it-works](../principles/prove-it-works.md). Keep IDs stable:

- **Agree:** fix root cause minimally (prefer deleting or narrowing code over adding helpers/guards); keep tests only if they clear the repo's bar.
- **Dispute:** reply with a quoted line, repro, or check output; keep disputed blockers/shoulds open pending review.
- **Nit / out of scope:** decline in one line and note follow-up (bare test requests are nits).

After edits, rerun affected checks on the final candidate and recheck `git status --short` and scoped diff stats; stop and ask if review edits grew the diff materially. After two failed fixes on one gate, apply [attack-the-premise](../principles/attack-the-premise.md); stop on stalls or oscillation.

Repeat a round if any `blocker`/`should` stays open or if behavior changed since the last review (classify by effect—include operational instructions, prompts, and config). Stop early only when no `blocker`/`should` is open and any post-review edits were strictly non-behavior (pure prose, comments, formatting, or deleting redundant tests); before approving, verify those edits' diff is strictly non-behavior and rerun affected checks.

For follow-up rounds, send the original brief, fixes/disputes with evidence, and the diff since the last pass; check only open findings and changed code, marking prior IDs `resolved` or `still open: <reason>`.

**Approve** only when no `blocker`/`should` is open, no unreviewed behavior changes remain, applicable checks pass on the final candidate, current candidate contents (including untracked files) match the reviewed snapshot (or verified non-behavior post-edit snapshot), and the latest round returned `APPROVE` (or `CHANGES` with only declined nits or verified non-behavior edits). Any unreviewed edit to the candidate invalidates approval. Reaching the round limit is not approval—summarize both sides and let the user decide.

Report rounds, model/review mode, diff size before/after, fixes, declined/open findings, checks, verdict, and whether you pushed. If asked to commit, push, or open a PR after approval, run [Verify and ship](../let-him-cook/recipes/ship.md). Optionally add to an approved PR above the model blurb:

`Reviewed: <N> rounds with <model display name> (<review mode>). Verdict: approved.`
