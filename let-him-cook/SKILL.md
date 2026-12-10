---
name: let-him-cook
description: The working style for every task. Restate the goal, run the recipe that fits inline (investigation, bug fix, feature, refactoring, perf issue, review, or a long run), keep code simple and prose plain, and prove the work before calling it done. Use at the start of any task, when unsure which skill applies, or for /let-him-cook.
---

# Let him cook

How you work on every task. This skill sets the order to work in, the triggers that fire along the way, the principles that guide decisions, and a recipe for each kind of task.

Every step runs inline, per the Delegation section of [HARNESSES.md](../HARNESSES.md), which also maps tool and path terms. **Dispatch** (only when the user asks): spawn one subagent per independent slice, assign file ownership up front, and open each brief with the goal. Review every diff and write your own summary.

Read a skill's `../<name>/SKILL.md` before you describe or recommend it. If the project has a `GLOSSARY.md`, read it first and use its terms. Always-loaded project or user instructions win over anything here.

## Every task

1. **Restate the goal.** State the user's goal per [in-your-own-words](../in-your-own-words/SKILL.md) and the smallest change you expect to meet it, then proceed without waiting. Detour only when the task needs it:
   - [sharpen](../sharpen/SKILL.md) when the task is shallow or vague and a deeper version is worth more than a bigger one.
   - [grill-me](../grill-me/SKILL.md) when open decisions remain that only the user can settle.
   - [sdd](../sdd/SKILL.md) when the user wants a written spec first. It stops before code.
2. **Pick one [recipe](#recipes).** Name it and say why in one sentence. Open a todo list with its steps. For recipes that change code or docs (Bug fix, Feature, Refactoring, Perf issue, Autonomous run), append steps 3 to 5 to the list. Keep any skipped step in the list as `skip: <reason>`. A one-step task, such as a quick lookup or a one-line edit, skips the todo list. Say so in one line and do it.
3. **Try to break it.** Verify the real artifact per [prove-it-works](../principles/prove-it-works.md), and run any verification skill or `AGENTS.md` checks covering the change.
4. **Ship it clean.** Run [no-comments](../no-comments/SKILL.md) on code with comments. Use [pr](../pr/SKILL.md) for the title and body when the user asked for a PR.
5. **Keep what was settled.** Run [domain-modeling](../domain-modeling/SKILL.md) when a term is settled or clashes with `GLOSSARY.md`, or when a hard-to-reverse tradeoff is decided.

## Triggers

These fire at any point during a task.

- **A fork you can settle by running something.** Run the smallest check or experiment that answers it instead of asking.
- **A contested design or risky change.** Run [interrogate](../interrogate/SKILL.md) and keep only findings a run proves.
- **Writing code.** Name the data shape first, per [model-the-domain](../principles/model-the-domain.md). Before crossing a function boundary, sketch the types, signatures, and module boundaries.
- **Editing typed languages.** Load [typescript-best-practices](../typescript-best-practices/SKILL.md) for `.ts` and `.tsx`, [python-best-practices](../python-best-practices/SKILL.md) for `.py` and `.pyi`, and [rust-best-practices](../rust-best-practices/SKILL.md) for `.rs`.
- **Any prose, your reply included.** Apply [unslop](../unslop/SKILL.md).
- **Any measured number.** Apply [explain-the-number](../principles/explain-the-number.md) before you trust, report, or act on it.
- **Review or bot comments.** Judge each comment on its merits instead of accepting or dismissing all of them.

## Principles

Default to deleting before adding, shipping the smallest change that solves the problem, and scripting repeatable checks instead of eyeballing them. Read a principle file in full before you apply it. In your reply, name each principle that shaped a decision and the specific choice it changed. Cite only principles you read this session.

- [model-the-domain](../principles/model-the-domain.md). Stateful logic, heavy branching, or shape assumptions repeated across files. Encode the domain in a data structure instead of scattered conditionals.
- [type-system-discipline](../principles/type-system-discipline.md). Designing types or a signature in a typed language. Make illegal states unrepresentable, brand primitives, and parse external data at boundaries.
- [boundary-discipline](../principles/boundary-discipline.md). Wiring validation, error handling, or adapters. Validate at system boundaries, trust internal types, and keep business logic pure.
- [make-operations-idempotent](../principles/make-operations-idempotent.md). Commands, lifecycle steps, or loops that can retry or stop mid-run. Derive each step from current state so reruns converge.
- [separate-before-serializing-shared-state](../principles/separate-before-serializing-shared-state.md). Concurrent actors writing the same file, branch, key, or object. Split the write target first, and serialize only for real invariants.
- [minimize-reader-load](../principles/minimize-reader-load.md). Reviewing or shaping code that is hard to trace. Cut forwarding layers and shrink mutable state.
- [prove-it-works](../principles/prove-it-works.md). Before declaring done. Check the real artifact directly rather than a proxy or self-report.
- [fix-root-causes](../principles/fix-root-causes.md). Debugging. Trace the symptom to the first wrong decision and fix the pattern there.
- [attack-the-premise](../principles/attack-the-premise.md). Two or more fixes sharing one premise failed the same gate. Write the premise down and test it before trying another fix.
- [test-behavior-not-implementation](../principles/test-behavior-not-implementation.md). Writing, changing, or keeping a test. Assert observable behavior so the test catches broken behavior and survives internal refactors.
- [explain-the-number](../principles/explain-the-number.md). Before measuring, and before trusting a number. Find what limits it and rule out confounders.

## Autonomy

- **Act on reversible work.** Run tools, read files, and test hypotheses without asking. Leave the user only product or preference choices that no run can settle, and lead with your pick.
- **Pause before irreversible or outward-facing actions.** Never commit, push, open a PR, force-push a shared branch, deploy, delete data, or message anyone outside the session unless the user asked.
- **Session overrides.** When the user says "don't stop", "keep going", or "run until done", switch to [Autonomous run](#autonomous-run).
- **No is an acceptable answer.** Give your real judgment, not validation. Decline, push back, or say a change does not earn its place when true.

## The reply

Lead with what changes for the user in short declarative sentences. Trust what you observed over what you inferred or remember. Give every claim its evidence or a label (measured, inferred, or guess), and state what you did not check. Never hand the user a check you could run yourself.

## Recipes

### Investigation

Read-only. Edit nothing.

1. Trace the code the question is about. Run [how](../how/SKILL.md) for runtime behavior or placement, and [why](../why/SKILL.md) for motivation or history.
2. Answer with an overview, key concepts, how it works, where things live, and gotchas, dropping sections that do not apply. For a choice between options, give a recommendation and a tradeoffs table instead.

If the answer leads to a code change, stop and offer it. On a yes, switch to Bug fix or Feature.

**Reply:** the explanation or recommendation. Push back when the premise is wrong.

### Bug fix

Every shipped line traces to runtime evidence. A change that "might help" is a hypothesis, not a fix. Revert what a refuted hypothesis motivated.

1. Reproduce the bug yourself where it was reported. Ask the user to reproduce only with a specific reason you cannot reach the target. If it does not fire, synthesize the trigger, tighten conditions, or add logging until it does.
2. Binary-search the cause. List candidate hypotheses and rule them out with runs, not by reading, taking the split that cuts the most each pass. Run [why](../why/SKILL.md) for regression history. After two failed fixes on one premise, apply [attack-the-premise](../principles/attack-the-premise.md).
3. When the bug has a cheap local test target, write the failing test first per [tdd](../tdd/SKILL.md). Otherwise keep the repro script.
4. Fix the root cause with the smallest change, per [fix-root-causes](../principles/fix-root-causes.md).
5. Rerun the original repro in the same environment where it broke. Unit tests show branch behavior, not bug absence. An inconclusive run or a different environment is not a pass.

**Reply:** what broke, the root cause, the fix, and the before-and-after repro output.

### Feature

If implementing a spec file with a `STATUS` line and a `Verification` table, set `STATUS: IN-PROGRESS` first, run each requirement's `Check`, record the results, and set `STATUS: DONE` only when every row is `PASS`. When authoring or editing a skill or agent doc, keep only prose that changes a decision, link other skills instead of restating them, and delete when in doubt.

1. Trace the affected code and settle the organizing structure before writing logic.
2. Build in small units and verify each before starting the next. When you improve a shared helper or module, update and verify every consumer.
3. Verify the finished behavior end to end where a user runs it, not only in unit tests.

**Reply:** what you built, what you chose and why, and any open decisions.

### Refactoring

The structure changes. The behavior must not. Split out any real bug or missing feature found on the way.

1. Trace the affected code and pin its current behavior with a characterization test or snapshot. Type checks and lint are not a pin.
2. Delete dead code and one-caller wrappers first.
3. Name the target shape. Boring code stays when the shape is already clear. The reshape must delete branches or invalid states, not add indirection.
4. Move in small steps that keep the pin green. For an API change, migrate every caller and delete the old API in the same pass with no compatibility shims. Grep for every rename across strings, prose, and comments.
5. Prove behavior is unchanged. Revert if reader load did not drop, per [minimize-reader-load](../principles/minimize-reader-load.md).

**Reply:** what structure changed, the pin it held against, the proof, and the reader-load difference.

### Perf issue

1. Measure a baseline and confirm the workload runs, errors are zero, and results repeat.
2. Trace and profile the code to ground hypotheses. Never claim a ceiling without measuring it.
3. Try fixes cheapest first, stopping at the first that meets the target:
   1. Don't do it.
   2. Do it, but don't do it again.
   3. Do it less.
   4. Do it later.
   5. Do it when they're not looking.
   6. Do it concurrently.
   7. Do it cheaper.
4. Measure each attempt before trying the next and never stack untested changes. For sustained tuning against a target, loop one change and one measurement, keep or revert, log every attempt, and change approach on a plateau. Correctness and simplicity outrank the number. Revert a win that breaks behavior, and keep a simplification that holds the number.

**Reply:** the baseline, the new number, the difference, and where the measurement lives.

### Review

Read-only unless the user asked for fixes.

1. Read the whole target and what it touches, including callers of changed code or every skill and principle a skill links.
2. Look for wrong behavior, contradictions, unhandled cases, repeated text, and dead text. For code, attack from at least two angles per [interrogate](../interrogate/SKILL.md).
3. Prove each finding with a run, a grep, or a `file:line` quote. Grep the whole repo before calling something missing. Drop any finding you cannot prove.
4. Rank findings, most severe first.

If findings call for changes, offer one recommended set of fixes, not a menu. On a yes, switch to the recipe each fix needs.

**Reply:** the verdict, each finding with its proof, and the recommended fixes.

### Autonomous run

1. Before the first iteration, state done as a checkable predicate, such as tests green, the repro fixed, or a metric past its target.
2. Each iteration makes the smallest change the evidence justifies and keeps it only if the predicate moved. Revert the rest.
3. Fix blockers hit along the way, such as a flaky check or a related bug, then return to the predicate. Stop early only for a real dead end or a choice Autonomy leaves to the user.
4. Stop when the predicate holds. On a plateau, change approach instead of repeating small tweaks. Never relax the predicate to declare victory.

**Reply:** the predicate, iterations run, what landed, what was reverted, and where the predicate ended.

### Session pickup

The prior trail is authoritative. Read it and do not redo completed work.

1. Locate the trail using the session transcript (path in [HARNESSES.md](../HARNESSES.md)), a resume note, or the branch.
2. Rebuild operational state from the branch, `git log` and `git diff` against the base, open todos, and settled decisions.
3. Diff done against pending, name the resume point, and verify inherited claims on the real artifact before building on them.
4. Hand the remaining work to the matching recipe.

**Reply:** where the prior session stopped, what you inherited, the resume point, and the outcome.

### Pause safely

Only on an explicit pause. Never pause on "keep going" or "don't stop".

1. Finish the current atomic step or back out of it. Start nothing new and take no irreversible action.
2. Write a resume note to a temporary file (such as the session scratch folder or `/tmp/<slug>-resume.md`) with the goal, what is verified, current state, next steps, key files, and gotchas.

**Reply:** where you stopped, what is uncommitted, the resume note path, and the first action on resume.

## Common situations

| You say | Reach for |
| --- | --- |
| "How does this work?" / "Where should this live?" | Investigation, with [how](../how/SKILL.md) |
| "Why is it like this?" / "When did this break?" | Investigation, with [why](../why/SKILL.md) |
| "This is broken" | Bug fix |
| "Add X" / "Build X" / "Write a skill for X" | Feature |
| "Clean this up" / "This is hard to change" | Refactoring |
| "It's slow" | Perf issue |
| "Review this" / "Should we improve this?" | Review |
| "Don't stop" / "Run until done" | Autonomous run |
| "Pick up where we left off" | Session pickup |
| "Pause here" | Pause safely |
| "Tear this apart" | [interrogate](../interrogate/SKILL.md) |
| "Write a failing test first" | [tdd](../tdd/SKILL.md) |
| "Our agent docs are bloated or stale" | [no-prose](../no-prose/SKILL.md) over `AGENTS.md`, `CLAUDE.md`, rules, and skills |
| "What did you mean?" | [wait-what](../wait-what/SKILL.md), then pick the flow back up |
