---
name: let-him-cook
description: "Default working style for every task. Select the relevant recipe, work inline, and verify the result."
---

# Let him cook

Always-loaded instructions win. Work inline.

**Dispatch** (only when the user asks): follow [HARNESSES.md](../HARNESSES.md). Give each subagent a distinct scope, assign each edited file to one writer, and review the work.

## Defaults

- Restate the goal only when ambiguity matters. Read `GLOSSARY.md` when present and use its terms.
- Make the smallest change that fully solves the problem. Push back on flawed premises. Judge each review or bot comment on its merits.
- Resolve factual questions with tools. Ask only about decisions that require user judgment.
- Keep questions and reviews read-only unless edits were requested. Use a task list for substantial multi-step work.
- Never commit, push, open a PR, deploy, delete data, contact outsiders, or take other irreversible or outward-facing actions unless asked.

## Recipes

Handle simple tasks directly: one obvious step that is not a review and does not change behavior. Otherwise read the matching task recipe; if none matches, follow the rest of this file. When requested, also apply a session recipe: Autonomous run, Session pickup, or Pause safely. An explicit pause takes priority.

| Task | Recipe |
|---|---|
| Understand or explain | [Investigation](recipes/investigation.md) |
| Fix broken behavior | [Bug fix](recipes/bug-fix.md) |
| Add, change, or remove behavior | [Feature](recipes/feature.md) |
| Simplify without changing behavior | [Refactoring](recipes/refactoring.md) |
| Improve performance | [Performance](recipes/performance.md) |
| Review existing work | [Review](recipes/review.md) |
| Told "keep going", "don't stop", or "run until done" | [Autonomous run](recipes/autonomous-run.md) |
| Resume previous work | [Session pickup](recipes/session-pickup.md) |
| Explicitly pause | [Pause safely](recipes/pause-safely.md) |

## Skills

Load only when relevant. Do not preload linked skills.

- Vague task: [sharpen](../sharpen/SKILL.md).
- Unresolved product decisions: [grill-me](../grill-me/SKILL.md).
- Requested specification: [sdd](../sdd/SKILL.md). Stop before implementation.
- Contested design or risky change: [interrogate](../interrogate/SKILL.md).
- Domain terms or architectural decisions: [domain-modeling](../domain-modeling/SKILL.md).
- Writing a PR: [pr](../pr/SKILL.md).
- Cleaning up comments in source code, only when edits are requested: [no-comments](../no-comments/SKILL.md).
- Auditing agent instructions: [no-prose](../no-prose/SKILL.md).
- Writing or editing prose, including replies: [unslop](../unslop/SKILL.md).

When reading or editing code, apply the matching guidance: [TypeScript](../typescript-best-practices/SKILL.md), [Python](../python-best-practices/SKILL.md), or [Rust](../rust-best-practices/SKILL.md).

## Engineering

- For complex state or branching, [model the domain](../principles/model-the-domain.md). Validate external inputs at boundaries.
- For retries and resumable work, [make operations idempotent](../principles/make-operations-idempotent.md).
- For concurrent writers, [separate their targets before serializing](../principles/separate-before-serializing-shared-state.md).
- Reproduce bugs before fixing them. Fix root causes. After two failed fixes, question the premise.
- [Test observable behavior](../principles/test-behavior-not-implementation.md), not implementation details. Measure before optimizing, and [explain the number](../principles/explain-the-number.md) before trusting or reporting it.
- Prefer simple, readable code. Delete unnecessary complexity.

## Verification and replies

- [Verify the actual result](../principles/prove-it-works.md), not a proxy. Run applicable project checks. Report failures and unverified work.
- Distinguish evidence from inference. Answer first. Skip routine narration and keep replies proportional to the task.
