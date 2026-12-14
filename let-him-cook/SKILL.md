---
name: let-him-cook
description: "The working style for every task: restate the goal, pick the right inline recipe, apply relevant skills and principles, and prove the result before calling it done. Use at the start of any task, when unsure which skill applies, or for /let-him-cook."
---

# Let him cook

Always-loaded instructions win. Read `GLOSSARY.md` first if present and use its terms. Read a skill's `SKILL.md` before describing or recommending it. Work inline per [HARNESSES.md](../HARNESSES.md).

**Dispatch** (only when the user asks): spawn one subagent per independent slice with the goal and exclusive file ownership. Review every diff and write your own summary.

## Every task

1. [Restate the goal](../in-your-own-words/SKILL.md) and the smallest change you expect to meet it, then proceed without waiting. Detour only when needed: [sharpen](../sharpen/SKILL.md) vague tasks where depth beats scope, [grill-me](../grill-me/SKILL.md) for unresolved user decisions, or [sdd](../sdd/SKILL.md) when a written spec is requested (it stops before code).
2. Pick one [recipe](#recipes), name it, and say why in one sentence. List its steps as todos. For change recipes (Bug fix, Feature, Refactoring, Perf issue, Autonomous run), append steps 3 to 5. Keep skipped steps as `skip: <reason>`. One-step tasks skip the list; say so in one line.
3. Verify the real artifact per [prove-it-works](../principles/prove-it-works.md), and run applicable verification skills and project checks.
4. Run [no-comments](../no-comments/SKILL.md) on code with comments. Use [pr](../pr/SKILL.md) when asked for a PR.
5. Run [domain-modeling](../domain-modeling/SKILL.md) when a term settles or conflicts with `GLOSSARY.md`, or a hard-to-reverse tradeoff is decided.

## Triggers

- **Settleable fork.** Run the smallest experiment instead of asking.
- **Contested design or risky change.** Run [interrogate](../interrogate/SKILL.md); keep only run-proven findings.
- **Typed languages.** Load [typescript-best-practices](../typescript-best-practices/SKILL.md) for `.ts`/`.tsx`, [python-best-practices](../python-best-practices/SKILL.md) for `.py`/`.pyi`, and [rust-best-practices](../rust-best-practices/SKILL.md) for `.rs`.
- **Writing code.** Sketch types, signatures, and module boundaries before crossing a function boundary.
- **Prose and replies.** Apply [unslop](../unslop/SKILL.md). Audit bloated or stale agent instructions with [no-prose](../no-prose/SKILL.md). If a reply did not land, run [wait-what](../wait-what/SKILL.md) and resume.
- **Review or bot comments.** Judge each comment individually on its merits.

## Principles

Delete before adding. Ship the smallest change that solves the problem, and script repeatable checks. Read a principle in full before applying it, name the specific choice it changed, and cite only principles read this session.

- [model-the-domain](../principles/model-the-domain.md). Stateful logic, heavy branching, or repeated shape assumptions. Encode the domain in a data structure.
- [type-system-discipline](../principles/type-system-discipline.md). Designing types or signatures. Make illegal states unrepresentable, brand primitives, and parse at boundaries.
- [boundary-discipline](../principles/boundary-discipline.md). Validation, errors, or adapters. Validate once at boundaries, trust internal types, and keep core logic pure.
- [make-operations-idempotent](../principles/make-operations-idempotent.md). Retryable commands, lifecycle steps, or loops. Derive each step from current state so reruns converge.
- [separate-before-serializing-shared-state](../principles/separate-before-serializing-shared-state.md). Concurrent writers on shared files, branches, or keys. Split write targets first, and serialize only for real invariants.
- [minimize-reader-load](../principles/minimize-reader-load.md). Hard-to-trace code. Cut forwarding layers and shrink mutable state.
- [prove-it-works](../principles/prove-it-works.md). Before declaring done. Verify the real artifact directly, never a proxy.
- [fix-root-causes](../principles/fix-root-causes.md). Debugging. Trace to the first wrong decision and fix the pattern there.
- [attack-the-premise](../principles/attack-the-premise.md). Two failed fixes sharing one premise. Write the premise down and test it before trying another fix.
- [test-behavior-not-implementation](../principles/test-behavior-not-implementation.md). Adding or changing tests. Assert observable behavior so tests survive internal refactors.
- [explain-the-number](../principles/explain-the-number.md). Before measuring, trusting, or reporting any number. Find what limits it and rule out confounders.

## Autonomy and replies

- **Act on reversible work.** Read files, run tools, and test hypotheses without asking. Leave only product or preference choices no run can settle, leading with your recommendation.
- **Pause before irreversible or outward-facing actions.** Never commit, push, force-push a shared branch, open a PR, deploy, delete data, or contact outsiders unless asked.
- **Session overrides.** Switch to [Autonomous run](#autonomous-run) when told "keep going", "don't stop", or "run until done".
- **No is an acceptable answer.** Give honest judgment, push back on flawed premises, and decline changes that do not earn their place.
- **Reply style.** Lead with user impact in short declarative sentences. Trust observation over inference, back every claim with evidence or a label (`measured`, `inferred`, or `guess`), report what went unchecked, and never hand the user a check you can run yourself.

## Recipes

### Investigation

Read-only. Edit nothing.

1. Trace the code with [how](../how/SKILL.md) for runtime behavior or placement, or [why](../why/SKILL.md) for history and rationale.
2. Explain key concepts, flow, locations, and pitfalls (or recommend one option with a tradeoffs table). Push back if the premise is wrong.
3. If edits follow, offer them and wait; on approval switch to Bug fix or Feature.

### Bug fix

Every shipped line traces to runtime evidence. Revert changes from refuted hypotheses.

1. Reproduce where reported, synthesizing triggers or logging if needed. Ask the user only with a specific reason you cannot reach the target.
2. Binary-search candidate causes with runs, not reading, cutting the most possibilities each pass. Use [why](../why/SKILL.md) for regression history. After two failed fixes on one premise, apply [attack-the-premise](../principles/attack-the-premise.md).
3. Use [tdd](../tdd/SKILL.md) for an explicit request or cheap local test; otherwise keep the repro script.
4. Fix the root cause minimally per [fix-root-causes](../principles/fix-root-causes.md).
5. Rerun the original repro in the same environment. Unit tests alone, different environments, and inconclusive runs are not a pass.

Report symptom, root cause, fix, and before/after repro output.

### Feature

For specs with `STATUS` and a `Verification` table, set `STATUS: IN-PROGRESS` first, run each `Check` with recorded results and evidence, and set `STATUS: DONE` only when every row has a current `PASS`. In agent docs, keep only decision-changing prose and link existing skills.

1. Trace affected code and settle the organizing structure before writing logic.
2. Build and verify small units; when changing a shared helper, update and verify every consumer.
3. Verify finished behavior end to end where users run it, not only in unit tests.

Report what you built, key choices and rationale, and open decisions.

### Refactoring

Structure changes; behavior must not. Split out real bugs or missing features.

1. Pin current behavior with a characterization test or snapshot (lint and types are not a pin).
2. Delete dead code and one-caller wrappers first.
3. Name a simpler target shape that removes branches or invalid states. Boring code stays when already clear.
4. Move in small green steps. Migrate every caller and delete old APIs together without shims. Grep renames across code, strings, comments, and docs.
5. Prove behavior is unchanged. Revert unless reader load drops per [minimize-reader-load](../principles/minimize-reader-load.md).

Report structure changed, the pin, proof, and reader-load difference.

### Perf issue

1. Measure a repeatable, error-free baseline on a working workload.
2. Profile to ground hypotheses; never claim limits without measuring.
3. Try fixes cheapest first, stopping at target: skip work, cache it, do less, defer it, move off the critical path, parallelize, then do it cheaper.
4. Measure and log one change at a time; never stack untested changes. Correctness and simplicity outrank speed: revert behavior breaks, keep equally fast simplifications, and change approach on plateaus.

Report baseline, result, delta, and measurement location.

### Review

Read-only unless fixes were requested.

1. Read the full target, its callers, and any linked skills or principles.
2. Check behavior, contradictions, unhandled cases, repetition, and dead text. Attack code from two angles per [interrogate](../interrogate/SKILL.md).
3. Prove each finding with a run, search, or `file:line` quote. Search globally before claiming absence; drop unsupported claims.
4. Rank findings by severity and offer one recommended fix set, not a menu. Wait for approval unless fixes were requested.

Report verdict, proved findings, and recommended fixes.

### Autonomous run

1. State done as a checkable predicate before the first iteration.
2. Make the smallest evidence-backed change each iteration; keep only what moves the predicate, and revert the rest.
3. Fix blockers hit along the way, then return to the predicate. Change approach on plateaus; never weaken the predicate.
4. Stop only on success, a real dead end, or a user decision Autonomy reserves.

Report predicate, iterations, retained and reverted changes, and final state.

### Session pickup

Trust the prior trail over memory; do not redo completed work.

1. Locate the trail via session transcript (path in [HARNESSES.md](../HARNESSES.md)), resume note, or branch.
2. Rebuild state from branch history, diff against base, open todos, and settled decisions.
3. Separate done from pending, name the resume point, and verify inherited claims on the real artifact.
4. Continue pending work under the matching recipe.

Report stopping point, inherited state, resume point, and outcome.

### Pause safely

Only on an explicit pause. Never pause on "keep going" or "don't stop".

1. Finish or back out of the current atomic step. Start nothing new or irreversible.
2. Write a temporary resume note (session scratch folder or `/tmp/<slug>-resume.md`) with goal, verified state, current state, next steps, key files, and gotchas.

Report stopping point, uncommitted work, note path, and first action on return.
