---
name: sdd
description: "Spec-driven development: write or revise one feature spec with testable requirements, then stop before implementation. Use for /sdd, 'write a spec for X', or 'update the spec for X'."
---

# SDD

Write exactly one spec, then stop. Don't edit code, tests, the glossary or other docs. Don't commit. For a one-line fix or throwaway work, explain why a spec isn't worth it and stop.

## Before writing

1. [Restate the goal](../in-your-own-words/SKILL.md) in one or two lines. Identify who needs what outcome. Don't wait for confirmation.
2. Look for an existing spec by feature, not just filename. Read any match and [trace current behavior](../how/SKILL.md) through available code, tests and public contracts. Distinguish what must stay compatible from what the user wants to change. Use the project's glossary for entities and states. Define new terms in the spec.
3. Work through one success and the most costly plausible failure. Where relevant, try invalid or boundary inputs, denied access, retries, simultaneous actions and partial failure. For each relevant case, specify what the caller sees and what changes or must stay unchanged. Don't add unrelated features.
4. Resolve questions from the repo first. If two plausible answers change scope, observable behavior or what counts as a pass, ask the user the blocking question, recommend an answer and wait. Repeat until settled. Don't ask about implementation choices or invent product decisions, limits or performance targets. Record consequential answers under Resolved.

## Draft the spec

Use [spec-template.md](spec-template.md). Keep it short. Remove unused sections and all placeholders. Always keep Non-goals, with likely misunderstandings or "None".

- Rank stories P1, P2 or P3. P1 must work and be testable on its own. Give each story concrete Given/When/Then scenarios. End each scenario with the requirement IDs it exercises.
- Give each requirement a stable ID and one observable obligation. Use `WHEN <event> THE SYSTEM SHALL <response>`, `IF <condition> THEN THE SYSTEM SHALL <response>`, `WHILE <state> THE SYSTEM SHALL <response>`, or unconditional `THE SYSTEM SHALL <response>`. Make overlapping conditions agree or state which takes precedence.
- Specify filenames, fields, schemas or error codes when callers depend on them. Leave private functions, storage and library choices out. For measured targets, state the threshold, workload and measurement conditions.
- Give each requirement a [behavioral check](../principles/test-behavior-not-implementation.md). Include the starting state, action and expected observation. A manual check is fine. A command alone isn't enough. Ask what wrong implementation would still pass, then tighten the check.

Example: Checking only that a retry succeeds misses duplicate invites.

- Given one pending invite, when the owner retries it, then only the original invite remains pending (R1).
- R1: WHEN the owner retries a pending invite THE SYSTEM SHALL leave the list of pending invite IDs unchanged. Check: Start with pending invite A alone, retry it twice, then list pending IDs. Expect exactly `['A']`.

## Revise without losing evidence

Update the existing spec in place. Preserve unrelated content and stable IDs. Allocate fresh IDs for new obligations. Remove retired IDs from scenarios, Requirements and Verification. Never renumber the survivors.

Compare the old and new acceptance conditions, including changes in scenarios, constraints and checks. Clear both Result and Evidence for new or affected requirements, including those that depend on a change. Keep evidence only if it still proves the current requirement. If unsure, clear it.

New specs start `READY`. Keep `IN-PROGRESS` during active work. Reopen a `DONE` spec as `READY` if any requirement lacks a current, evidenced `PASS`. Wording-only edits preserve valid results and status. Only the implementer marks work `DONE`.

## Review before saving

- Trace every requested outcome to a scenario and requirement. Check that no requirement contradicts a constraint, a non-goal or another requirement. Merge duplicates. If a product decision is still open, return to the user before writing.
- Walk P1 and the relevant failure cases as an implementer. Can two implementations pass every check but disagree on a promised outcome? If so, fix the gap.
- Compare the IDs in scenarios, Requirements and Verification. All three sets must be identical and nonempty. Each ID has exactly one definition, one Check and one verification row. Leave unrun rows blank.

Save only after the review passes. For a new spec, use the repo's spec or design-doc folder, otherwise `docs/specs/`. Name it `YYYY-MM-DD-<slug>.md` using today's local date and 2 to 5 lowercase kebab-case words naming the feature, e.g. `password-reset`. On collision, use a more specific slug, not a numeric suffix.

Reply with the path, one line per requirement ID, deliberate exclusions and any checks that need rerunning. Stop before implementation.
