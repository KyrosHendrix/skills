---
name: let-him-cook
description: "Start every task here. Pick an inline recipe, apply relevant skills and verify the result. Use /let-him-cook when unsure."
---

# Let him cook

Always-loaded instructions win. Read `GLOSSARY.md` first if present and use its terms. Read a skill before describing or recommending it. Work inline per [HARNESSES.md](../HARNESSES.md).

**Dispatch** (only when the user asks): give each independent slice one subagent, a goal and exclusive file ownership. Review every diff and summarize it yourself.

## Every task

1. [Restate](../in-your-own-words/SKILL.md) the goal and smallest solution. Proceed without waiting. [Sharpen](../sharpen/SKILL.md) vague tasks when depth matters. [Interview](../grill-me/SKILL.md) for unresolved user decisions. For spec requests use [sdd](../sdd/SKILL.md) and stop before implementation.
2. Name one [recipe](#recipes) and why. List its steps as todos. Append steps 3 through 5 for changes. Mark skips `skip: <reason>`. For one-step tasks explain briefly and skip the list.
3. [Try to break the result](../principles/prove-it-works.md). Check the actual artifact. Run applicable verification skills and project checks.
4. Run [no-comments](../no-comments/SKILL.md) on commented code. Use [pr](../pr/SKILL.md) for requested PRs.
5. Apply [domain-modeling](../domain-modeling/SKILL.md) for settled or conflicting terms and hard-to-reverse tradeoffs.

## Triggers and principles

Delete before adding. Prefer small changes and scripted checks. Read each applicable principle fully. Report which choice it changed. Cite only those read this session.

- Before coding, [model the domain](../principles/model-the-domain.md). Sketch types, signatures and module boundaries before crossing functions.
- [Constrain types](../principles/type-system-discipline.md) and [validate external inputs](../principles/boundary-discipline.md). When reading or editing, load [TypeScript](../typescript-best-practices/SKILL.md) for .ts/.tsx, [Python](../python-best-practices/SKILL.md) for .py/.pyi and [Rust](../rust-best-practices/SKILL.md) for .rs.
- [Make retries safe](../principles/make-operations-idempotent.md). [Separate concurrent writes](../principles/separate-before-serializing-shared-state.md) before serializing.
- [Test behavior](../principles/test-behavior-not-implementation.md), not implementation. [Explain numbers](../principles/explain-the-number.md) before measuring, trusting or reporting them.
- Use [interrogate](../interrogate/SKILL.md) for contested designs or risky changes. Judge review comments individually.
- Apply [unslop](../unslop/SKILL.md) to all prose. Audit bloated agent instructions with [no-prose](../no-prose/SKILL.md). If misunderstood, [rephrase](../wait-what/SKILL.md) then resume.

## Autonomy and replies

Act on reversible work. Switch to [Autonomous run](#autonomous-run) for "keep going" or "don't stop". Settle factual questions with the smallest experiment. Ask only for remaining product or preference decisions, recommending one option. Pause before irreversible or outward-facing actions. Never commit, push, force-push a shared branch, open PRs, deploy, delete data or contact outsiders unless asked.

Lead with user impact. Be direct, including disagreement. Support claims with evidence or label uncertainty. Report unchecked work. Never delegate runnable checks to the user.

## Recipes

### Investigation

Read only. Trace [how](../how/SKILL.md) things work or [why](../why/SKILL.md) they changed. Explain concepts, flow, locations and pitfalls. For choices recommend one option with a tradeoffs table. Offer edits and await approval.

### Bug fix

1. Reproduce where reported. Synthesize triggers or add logging if needed. Ask the user to reproduce only if blocked. Explain why.
2. List possible causes. Run the check that rules out the most possibilities first. Use [why](../why/SKILL.md) for regression history. After two failures on one premise, [test it](../principles/attack-the-premise.md). Revert unsupported edits.
3. Use [tdd](../tdd/SKILL.md) for cheap local tests or explicit requests. Otherwise retain the repro.
4. [Fix the root cause](../principles/fix-root-causes.md) minimally. Rerun the original repro in the same environment. Unit tests alone, different environments and inconclusive runs cannot establish success.

Report symptom, cause, fix and before/after output.

### Feature

For specs with a `STATUS` line and Verification table, set `STATUS: IN-PROGRESS` first. Run each Check and record the result and evidence. Set `STATUS: DONE` only when every requirement has a current `PASS`.

Trace affected code and choose structure first. Build and verify small units. Update and verify all consumers. In agent docs keep only decision-changing prose and link existing skills. Verify end to end where users run it. Report behavior, rationale and open choices.

### Refactoring

Pin behavior with a characterization test or snapshot, not lint or types. Separate unrelated fixes. Remove dead code and forwarding wrappers. Name a simpler shape eliminating branches or invalid states.

Keep the pin green throughout. Migrate every caller and remove old APIs together without shims. Check every rename in code, strings, comments and docs. Prove unchanged behavior. Revert unless [reader load](../principles/minimize-reader-load.md) falls. Prefer fewer layers and less mutable state. Report structure, proof and what became easier.

### Perf issue

Measure a repeatable error-free baseline on a working workload. Profile before claiming limits. Try skipping work, caching, reducing, deferring, moving off the critical path, parallelizing, then lowering cost. Stop at target.

Measure and log one change at a time. Revert regressions. Keep equally fast simplifications. Change approach on plateaus. Report baseline, result, delta and measurement location.

### Review

Read only unless fixes were requested. Read the full target, callers and linked skills and principles. Check behavior, contradictions, edge cases, repetition and dead text. Attack code from two angles with [interrogate](../interrogate/SKILL.md).

Prove findings with runs, searches or file:line quotes. Search globally before claiming absence. Drop unsupported claims. Give the verdict, findings with proof ordered by severity, and one recommended fix set. Wait for approval before applying.

### Autonomous run

State a checkable finish condition before the first iteration. Make the smallest change the evidence supports. Revert it unless it brings the goal closer. Resolve blockers and return to the goal. Switch tactics on plateaus. Never weaken the condition. Stop only on success, dead ends or required user decisions. Report condition, iterations, retained and reverted changes and final state.

### Session pickup

Read prior transcripts, resume notes or branch history. Trust the record over memory. Do not repeat completed work. Reconstruct state from logs, base diff, todos and decisions. Verify inherited claims directly. Identify completed work and resume point. Continue pending work under the matching recipe. Report handoff and outcome.

### Pause safely

Only on explicit pause. Finish or undo the current atomic step. Start nothing new or irreversible. Write a temporary note with goal, verified state, files, next steps and pitfalls. Report stopping point, uncommitted work, note path and first action on return.
