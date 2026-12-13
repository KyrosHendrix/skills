---
name: sdd
description: "Write or revise one testable feature spec, then stop. Use /sdd."
---

# SDD

Edit only the spec. Never commit. For trivial or disposable work, explain and stop.

## Discover

[Restate](../in-your-own-words/SKILL.md) who needs what. Search by feature. Read matches and [trace](../how/SKILL.md) code, tests and contracts. Identify compatibility needs. Use glossary terms. Define new ones here.

Walk success and the costliest plausible failure. Consider boundaries, invalid inputs, permissions, retries, concurrency and partial failure. Specify visible results and state changes or guarantees.

Resolve facts locally. For open scope, behavior or acceptance decisions, recommend an answer, ask and wait. Record answers under Resolved. Never invent targets or ask implementation questions.

## Draft

Use [the template](spec-template.md). Cut placeholders and unused sections. Keep Non-goals, even if "None".

- Rank stories P1 to P3. P1 must work and test independently. End each Given/When/Then scenario with requirement IDs.
- Assign one observable obligation per ID: `THE SYSTEM SHALL <response>`, optionally prefixed by `WHEN <event>`, `IF <condition> THEN` or `WHILE <state>`. Resolve overlaps explicitly.
- Specify only public contracts. Include threshold, workload and conditions for measurements.
- Give each obligation a [check](../principles/test-behavior-not-implementation.md) with setup, action and expected observation. Manual checks count. On invite retry, verify IDs stay unchanged.

## Revise and verify

Edit in place. Preserve unrelated content and surviving IDs. Use fresh IDs for additions. Remove retired IDs everywhere. Clear Result and Evidence for new, affected, dependent or doubtful rows. Preserve valid evidence and status for wording changes.

Start READY. Retain active IN-PROGRESS. Reopen DONE as READY unless every row has current PASS evidence. Only implementers mark DONE.

Before saving:

- Trace every outcome. Remove duplicates and contradictions. Could two passing implementations disagree on P1 or failures? Fix gaps.
- Match identical nonempty ID sets across scenarios, Requirements and Verification. Require one definition, Check and row per ID. Leave unrun results blank.

Save new specs in the project's spec or design directory, otherwise `docs/specs/`. Use today's local `YYYY-MM-DD-<slug>.md` with 2 to 5 lowercase kebab-case words. Narrow colliding slugs.

Report path, one line per ID, exclusions and reruns needed. Stop.
