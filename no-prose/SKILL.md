---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, or tests, and prune surviving text via blinded ablation. Use for /no-prose."
---

# No prose

Work inline per [HARNESSES.md](../HARNESSES.md) for Steps 1, 2, and 4. Step 3 needs fresh isolated subagents and runs only under **Dispatch**. Scope is the caller's paths or the repository root.

## 1. Inventory and classify

List every unstructured agent-facing file in scope (`AGENTS.md`, `CLAUDE.md`, editor or agent rules, skills, architecture docs, specs). For multi-file audits, record each file's bytes and total bytes before and after edits. Classify each individual claim, not just whole files, as: restates code or types, mechanically enforceable, or irreducible judgment.

## 2. Enforce first and delete dead prose

1. Delete claims that restate code, types, package scripts, or existing lint and compiler checks.
2. Convert mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-loaded files (`AGENTS.md`, `CLAUDE.md`) to concise survivors checks cannot catch. Move task-specific judgment into on-demand skills or path-scoped rules.

If zero prose survives, or a single short file retains only concise unencodable operational or policy guardrails, stop and reply concisely without adding an ablation section or byte-count ceremony. Otherwise offer Step 3 in one line and continue to Step 4 unless the user asks to run Step 3.

## 3. Blinded ablation eval

**Dispatch** (only when the user asks):

1. Pick 1 or 2 real repo tasks with objective rubrics and automated stress or probe tests.
2. Pre-register the prune rule before running any arm, per [explain-the-number](../principles/explain-the-number.md) (for example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions).
3. Run 3 fresh isolated subagents per condition on clean commits differing only in the text under test:
   - Condition A: full current instructions and skills.
   - Condition B: domain-only instructions.
   - Condition C: minimal root instructions only, zero skills, zero extra docs.
4. Audit raw transcripts for actual file opens versus prompt text, and flag any cross-condition read of git history, sibling branches, or other runs.
5. Strip branch names, commit SHAs, and agent notes before grading. Grade blinded diffs and built artifacts with automated probes plus a separate judge subagent blind to all runs, counterbalancing pairwise order.

## 4. Report, prune, and encode failures

1. Report bytes before and after, deleted claims, checks that replaced rules, and surviving prose with rationale.
2. After Step 3, report medians, replicate spreads, and probe pass rates across Conditions A, B, and C, unopened docs and skills, leaks or blinding defects, and where extra text helped or hurt.
3. Delete every doc, rule, or skill that misses the pre-registered bar. Never rationalize keeping prose that failed.
4. Convert recurring failure modes across replicates into tests, types, or lints instead of new prose.
