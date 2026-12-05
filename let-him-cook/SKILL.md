---
name: let-him-cook
description: "Pick the skill or flow that fits a task, then run it inline: investigation, bug fix, feature, refactoring, perf issue, or review. A router over the skills in this repo. Use at the start of any nontrivial task, when unsure which skill applies, or for /let-him-cook."
---

# Let him cook

This skill runs inline, so you do every step yourself. Spawn subagents only when the user asks for it, per the Delegation section of [HARNESSES.md](../HARNESSES.md), which also maps tool and path terms.

This skill holds no technique of its own. It picks which of the other skills to run, and in what order. Before you state what a skill does or recommend one, read its `../<name>/SKILL.md`: the summaries here are for orientation only.

Then recommend **one** skill or one short sequence for the task, say why in a sentence, and name the skill that comes after it. Don't list the whole map back. Then run it. A one-step task, such as a quick lookup or a one-line edit, skips the flow: say so in one line and do it.

Be empirical: trust what you observed over what you inferred or remember, and say which claims you didn't check. Make every call that the code, the repo, or a run can settle. Leave the user only product or preference choices, each with your pick.

If the project has a `GLOSSARY.md`, read it first and use its terms for anything you name or write. Commit, push, or open a PR only when the user asked for it. The always-loaded instructions win over any step here.

A **flow** is a path through the skills. Most tasks travel one **main flow**, from task to shipped. [References](#references-underneath) sit underneath every step, and [Common situations](#common-situations) maps what the user says to a recipe or skill.

## The main flow: task → ship

1. **Get the goal right.** Restate the goal and the smallest change you expect to meet it. Don't wait for confirmation. Detour only when the task needs it:
   - **[sharpen](../sharpen/SKILL.md)** when the task is shallow or vague and a deeper version is worth more than a bigger one.
   - **[grill-me](../grill-me/SKILL.md)** when decisions are open that only the user can settle.
   - **[sdd](../sdd/SKILL.md)** when the user wants a written spec first. It stops before code.

2. **Build it.** Match the task to one [recipe](#recipes), then open a todo list with the recipe's steps, followed by steps 3 to 5 below unless the recipe is read-only. A step you skip stays in the list as `skip: <reason>`.
   - **Investigation** for a question about how or why something works, or which option to pick.
   - **Bug fix** for a defect.
   - **Feature** for new behavior, including a new or changed skill or agent doc.
   - **Refactoring** when the structure changes and the behavior must not.
   - **Perf issue** when something is too slow.
   - **Review** for a verdict on a change, PR, doc, or skill.

3. **Try to break it.** Before calling it done:
   - Verify against the running app, per [prove-it-works](../principles/prove-it-works.md), and run the project's checks: any verification skill covering the change, or the checks its `AGENTS.md` lists. When tests can't reach concurrency, retries, state machines, parsers, or invariants, run the project's formal verification skill when it has one.
   - Settle a contested design with a check that runs, not with review opinions. Run **[interrogate](../interrogate/SKILL.md)** only when nothing can run yet, and keep only the findings a run proves.

4. **Ship it clean.**
   - **[no-comments](../no-comments/SKILL.md)** on code with comments, before review.
   - **[pr](../pr/SKILL.md)** for the PR title and body.

5. **Keep what the session settled.** **[domain-modeling](../domain-modeling/SKILL.md)** when a term is settled or clashes with `GLOSSARY.md`, or a hard-to-reverse trade-off is decided, so the next agent uses the same words and doesn't reopen the decision.

## Recipes

### Investigation

Read-only. Edit nothing.

1. Trace the code the question is about. For a runtime or placement question, run [how](../how/SKILL.md). For a question about motivation or history, run [why](../why/SKILL.md).
2. Answer with an overview, key concepts, how it works, where things live, and gotchas, and drop any that don't apply. For a choice between options, answer with a recommendation and a tradeoffs table instead.

If the answer leads to a code change, stop and offer it. On a yes, switch to Bug fix or Feature.

**Reply:** the explanation or recommendation, with your real judgment. Push back when the premise is wrong.

### Bug fix

1. Reproduce it yourself with a focused case where it was reported.
2. Find the cause. Trace the affected code and run [why](../why/SKILL.md) for regression history. Rule hypotheses out with runs, not by reading. When two fixes on one premise fail, apply [attack-the-premise](../principles/attack-the-premise.md).
3. If the fix crosses a function boundary, sketch the types, signatures, and module boundaries before editing.
4. When the bug has a cheap local test target, write the failing test first per [tdd](../tdd/SKILL.md). Otherwise keep the repro script.
5. Fix the root cause with the smallest change, per [fix-root-causes](../principles/fix-root-causes.md).
6. Rerun the same repro.

**Reply:** what broke, the root cause, the fix, and the repro output before and after.

### Feature

When implementing a spec file that has a `STATUS` line and a `Verification` table, set `STATUS: IN-PROGRESS` at the start, run each requirement's `Check`, record the results in `Verification`, and set `STATUS: DONE` only when every row is `PASS`.

1. Trace the code the feature touches.
2. Name the data shape first, per [model-the-domain](../principles/model-the-domain.md).
3. If the code crosses a function boundary, sketch the types, signatures, and module boundaries first.
4. Build in small units and verify each before the next.

**Reply:** what you built, what you chose and why, and the decisions still open.

### Refactoring

A real bug or missing feature found on the way gets split out.

1. Trace the affected code to learn the current contract, then pin it with a characterization test or snapshot before moving anything.
2. Delete dead code and one-caller wrappers first.
3. Name the target shape. If it crosses a function boundary, sketch the types, signatures, and module boundaries first.
4. Move in small steps that keep the pin green. For an API change, migrate every caller and delete the old API in the same pass.
5. Prove behavior is unchanged. If the result doesn't lower reader load, per [minimize-reader-load](../principles/minimize-reader-load.md), revert it.

**Reply:** what structure changed, the pin it held against, the proof, and the reader-load difference.

### Perf issue

1. Measure a baseline and confirm the workload runs, errors are zero, and results repeat. Before you trust it, explain the number per [explain-the-number](../principles/explain-the-number.md).
2. Trace the code to ground hypotheses.
3. Try fixes in this order, cheapest first, and stop at the first that meets the target:
   1. Don't do it.
   2. Do it, but don't do it again.
   3. Do it less.
   4. Do it later.
   5. Do it when they're not looking.
   6. Do it concurrently.
   7. Do it cheaper.
4. Measure each attempt before trying the next, and explain each new number the same way. If a fix crosses a function boundary, sketch the new shape first.

**Reply:** the baseline number, the new number, the difference, and where the measurement lives.

### Review

Read-only unless the user asked for fixes.

1. Read the whole target and what it touches, not only the diff: the callers of changed code, or every skill and principle a skill links.
2. Look for wrong behavior, contradictions between parts, cases nothing handles, repeated text, and dead text. For code, attack it from at least two angles, per [interrogate](../interrogate/SKILL.md).
3. Prove each finding with a run, a grep, or a `file:line` quote. Grep the whole repo before you call something missing. Drop what you can't prove.
4. Rank the findings, most severe first.

If the findings call for changes, offer one recommended set of fixes, not a menu. On a yes, switch to the recipe each fix needs.

**Reply:** the verdict first, then each finding with its proof, then the fixes you recommend.

## References underneath

The recipes lean on these. Reach for one directly when the **knowledge**, not a process, is what's missing.

| When | Read |
| --- | --- |
| A fork you could settle by running something | Run it instead of asking. |
| Designing types | [type-system-discipline](../principles/type-system-discipline.md) |
| Editing `.ts`, `.tsx`, `.py`, `.pyi`, or `.rs` files | [typescript-best-practices](../typescript-best-practices/SKILL.md) for `.ts` and `.tsx`, [python-best-practices](../python-best-practices/SKILL.md) for `.py` and `.pyi`, [rust-best-practices](../rust-best-practices/SKILL.md) for `.rs` |
| State-changing operations that can retry or stop mid-run | [make-operations-idempotent](../principles/make-operations-idempotent.md) |
| Any reply to the user | [unslop](../unslop/SKILL.md) |

## Common situations

| You say | Reach for |
| --- | --- |
| "How does this work?" / "Where should this live?" | Investigation, with [how](../how/SKILL.md) |
| "Why is it like this?" / "When did this break?" | Investigation, with [why](../why/SKILL.md) |
| "This is broken" | Bug fix |
| "Add X" / "Build X" / "Write a skill for X" | Feature |
| "Clean this up" / "Make this code better" / "This is hard to change" | Refactoring |
| "It's slow" | Perf issue |
| "Review this" / "Should we improve this?" | Review |
| "Tear this apart" | [interrogate](../interrogate/SKILL.md) |
| "Is this the right task?" / "Go deeper" | [sharpen](../sharpen/SKILL.md) |
| "Grill me on this plan" | [grill-me](../grill-me/SKILL.md) |
| "Write a spec first" | [sdd](../sdd/SKILL.md), then Feature |
| "Write a failing test first" | [tdd](../tdd/SKILL.md) |
| "These comments just restate the code" | [no-comments](../no-comments/SKILL.md) |
| "Our agent docs are bloated or stale" | [no-prose](../no-prose/SKILL.md) over `AGENTS.md`, `CLAUDE.md`, rules, and skills |
| "The words drifted" | [domain-modeling](../domain-modeling/SKILL.md) |
| "Open a PR" | [pr](../pr/SKILL.md) |
| "What did you mean?" | [wait-what](../wait-what/SKILL.md), then pick the flow back up |
