---
name: sdd
description: "Spec-driven development: write or revise one feature spec with testable requirements, then stop before implementation. Use for /sdd, 'write a spec for X', or 'update the spec for X'."
---

# SDD

Write or revise one spec, then stop. Do not edit code, tests, the glossary, or other docs, and do not commit. For a one-line fix or throwaway work, explain why a spec is not worth it and stop.

## Discover

1. [Restate the goal](../in-your-own-words/SKILL.md) in one or two lines (who needs what outcome) without waiting for confirmation.
2. Search for an existing spec by feature, not just filename. Read matches and [trace current behavior](../how/SKILL.md) across code, tests, and public contracts. Distinguish what must stay compatible from what changes. Use `GLOSSARY.md` terms if present; define new terms in the spec.
3. Walk one success path and the costliest plausible failure. Cover relevant invalid or boundary inputs, permissions, retries, concurrency, and partial failures, stating what callers see and what changes or stays unchanged. Do not add unrelated features.
4. Resolve facts from the repo first. If two plausible answers change scope, observable behavior, or acceptance criteria, ask the blocking question with a recommendation and wait until settled. Record consequential answers under Resolved. Never ask implementation questions or invent product decisions, limits, or performance targets.

## Draft

Use [spec-template.md](spec-template.md). Keep it short, cut placeholders and unused sections, and keep Non-goals (even if "None").

- Rank stories P1 to P3. P1 must work and be testable on its own. Write concrete Given/When/Then scenarios ending with the requirement IDs they exercise.
- Give each requirement a stable ID and one observable obligation using `THE SYSTEM SHALL <response>`, optionally prefixed with `WHEN <event>`, `IF <condition> THEN`, or `WHILE <state>`. Make overlapping conditions agree or state precedence.
- Specify filenames, fields, schemas, or error codes callers depend on; leave private functions, storage, and libraries out. State threshold, workload, and measurement conditions for measured targets.
- Give each requirement a [behavioral check](../principles/test-behavior-not-implementation.md) with starting state, action, and expected observation. Manual checks count, but a command alone is not enough. Ask what wrong implementation would still pass, then tighten the check.

Example (checking only that retry succeeds misses duplicate invites):

- Given one pending invite, when the owner retries it, then only the original invite remains pending (R1).
- R1: WHEN the owner retries a pending invite THE SYSTEM SHALL leave the list of pending invite IDs unchanged. Check: Start with pending invite A alone, retry it twice, then list pending IDs. Expect `['A']`.

## Revise without losing evidence

Edit existing specs in place. Preserve unrelated content and surviving IDs; allocate fresh IDs for additions and remove retired IDs from scenarios, Requirements, and Verification. Never renumber survivors.

Compare old and new acceptance conditions across scenarios, constraints, and checks. Clear Result and Evidence for new, affected, dependent, or doubtful requirements. Keep evidence only when it still proves the current requirement.

Start new specs `READY`, keep `IN-PROGRESS` during active work, and reopen `DONE` as `READY` unless every row has a current, evidenced `PASS`. Wording-only edits preserve valid results and status. Only the implementer marks work `DONE`.

## Review and save

Before saving:

- Trace every requested outcome to a scenario and requirement. Remove duplicates and contradictions. If a product decision is still open, return to the user first.
- Walk P1 and failure cases as an implementer. Fix any gap where two passing implementations could disagree on a promised outcome.
- Confirm scenarios, Requirements, and Verification share the exact same nonempty ID set, with one definition, one Check, and one verification row per ID. Leave unrun rows blank.

Save new specs in the repo's spec or design-doc folder, otherwise `docs/specs/`, named `YYYY-MM-DD-<slug>.md` (local date, 2 to 5 lowercase kebab-case words). Narrow colliding slugs instead of adding a numeric suffix.

Report the path, one line per requirement ID, deliberate exclusions, and any checks needing reruns. Stop before implementation.
