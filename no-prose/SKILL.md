---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /no-prose."
---

# No prose

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that proves its value.

This skill runs inline, so you do Steps 1, 2, and 4 yourself. Step 3 needs fresh, isolated agent runs, so it runs only under **Dispatch**, per the Delegation section of [HARNESSES.md](../HARNESSES.md).

Scope defaults to the repository root, or to the directories and files the caller names.

## 1. Inventory and classify

List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, editor or agent rule files, skill folders, and architecture or spec docs. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

## 2. Enforce first and delete dead prose

A rule that a check enforces holds on every run. A rule in prose holds only when an agent reads it and obeys. Move each lesson into structure before you judge what prose remains.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

If zero prose survives Step 2, or if you are reviewing a single short file whose only survivors are concise unencodable operational or policy guardrails, stop here and reply concisely without adding an ablation section or byte-count ceremony. Otherwise go to Step 4, and offer Step 3 for the surviving prose in one line instead of padding the reply with an unrun plan.

## 3. Run a blinded ablation eval on surviving prose

**Dispatch** (only when the user asks): run this step with subagents. Without that request, skip it.

1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.
2. Pre-register the prune rule before running any arm, per [explain-the-number](../principles/explain-the-number.md). For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.
3. Run 3 fresh isolated replicates per condition, one subagent each, on clean commits that differ only in the text under test:
   - Condition A has the full current instructions and skills.
   - Condition B has domain-only instructions.
   - Condition C has minimal root instructions only, with zero skills and zero extra docs.
4. Audit every run's raw transcript for actual file opens and leaks. Distinguish files the agent actually opened from files merely sitting in the system prompt, and flag any cross-condition read of git history, sibling branches, or other runs.
5. Grade blinded diffs and built artifacts only. Strip branch names, commit SHAs, and agent notes before grading. Score with automated probe tests plus a separate judge subagent that saw none of the runs, counterbalancing order for pairwise comparisons.

## 4. Report, prune, and encode failures

1. Report byte sizes before and after, each deleted claim, each check that replaced a rule, and the prose that survived and why.
2. After a Step 3 run, also report the scorecard across Conditions A, B, and C with medians, replicate spreads, and probe pass rates. List every doc and skill that was never opened, every leak or blinding defect found in transcripts or artifacts, and every case where extra text helped or hurt.
3. Delete every doc, rule, or skill that fails the pre-registered prune rule. Never rationalize keeping prose that missed the bar.
4. Convert every recurring failure mode seen across replicates into a test, type, or lint instead of adding new prose.
