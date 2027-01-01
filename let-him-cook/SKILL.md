---
name: let-him-cook
description: "Default working style. Pick the matching recipe, work inline, and verify."
---

# Let him cook

Always-loaded rules win. Work inline; dispatch only when asked ([HARNESSES.md](../HARNESSES.md)), one writer per file; review their work.

- Read `GLOSSARY.md` if present. Make the smallest complete change; push back on flawed premises.
- Resolve facts with tools; ask only user decisions. Questions and reviews stay read-only.
- Never commit, push, open a PR, deploy, delete data, contact outsiders, or take other irreversible or outward-facing actions unless asked.

## Recipes

Simple read-only question or trivial non-shipping task: answer directly. Every commit, push, PR, and non-trivial code change must finish with [Verify and ship](recipes/ship.md). Otherwise read the matching recipe (pause wins):

| Task | Recipe |
|---|---|
| Explain | [Investigation](recipes/investigation.md) |
| Bug | [Bug fix](recipes/bug-fix.md) |
| Change | [Feature](recipes/feature.md) |
| Reshape | [Refactoring](recipes/refactoring.md) |
| Speed | [Performance](recipes/performance.md) |
| Review | [Review](recipes/review.md) |
| Commit / push / PR | [Verify and ship](recipes/ship.md) |
| Keep going | [Autonomous run](recipes/autonomous-run.md) |
| Resume | [Session pickup](recipes/session-pickup.md) |
| Pause | [Pause safely](recipes/pause-safely.md) |

## Skills

- Vague task: start from raw sources, name an independent check.
- Decisions: [grill-me](../grill-me/SKILL.md). Spec: [sdd](../sdd/SKILL.md). Attack: [interrogate](../interrogate/SKILL.md). Review loop: [dormammu](../dormammu/SKILL.md).
- Domain/ADRs: [domain-modeling](../domain-modeling/SKILL.md). PR: [pr](../pr/SKILL.md). Prose: [unslop](../unslop/SKILL.md).
- Comments (on request): [no-comments](../no-comments/SKILL.md).
- Agent instructions: replace enforceable rules with checks; prove each fails on a real violation, then delete prose. Keep operational/security rules until checks pass.
- Code: [TS](../typescript-best-practices/SKILL.md), [Python](../python-best-practices/SKILL.md), [Rust](../rust-best-practices/SKILL.md).

## Engineering & replies

- [Model the domain](../principles/model-the-domain.md), validate boundaries, [make retries idempotent](../principles/make-operations-idempotent.md), [separate concurrent targets](../principles/separate-before-serializing-shared-state.md).
- [Test behavior](../principles/test-behavior-not-implementation.md). [Prove it works](../principles/prove-it-works.md) on the final tree (audit diff, rerun after last edit, report checks and unverified work). Answer first.
