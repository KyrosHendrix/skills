---
name: sdd
description: "Write or revise one feature spec with testable requirements, then stop."
---

# SDD

Write/revise one spec, then stop. Edit nothing else; skip for one-line fixes.

## Discover

1. Restate the goal in one or two lines.
2. Find existing specs by feature. Trace code, tests, contracts; separate compatible vs changed behavior. Use `GLOSSARY.md`.
3. Walk one happy path and the costliest failure (invalid input, auth, retries, concurrency, partial failure).
4. Resolve repo facts first. Ask with a recommendation only when ambiguity changes scope or behavior; wait for the answer. Never invent product decisions, limits, or targets.

## Draft

Use [spec-template.md](spec-template.md); keep Non-goals.

- Rank P1–P3 (P1 standalone, testable). Write Given/When/Then ending `(R1)`.
- Stable ID + one obligation: `THE SYSTEM SHALL <response>` (`WHEN`, `IF ... THEN`, or `WHILE`). Keep overlaps consistent.
- Name caller-visible paths, schemas, or codes only. State thresholds/workload for numeric targets.
- Pair each ID with a [behavioral check](../principles/test-behavior-not-implementation.md) (setup, action, expected). Tighten checks a wrong implementation passes.

## Revise

Edit in place. Keep surviving IDs; allocate fresh ones; remove retired IDs everywhere. Clear `Result`/`Evidence` for changed, affected, dependent, or doubtful rows. Start `READY`, keep `IN-PROGRESS`, reopen `DONE` as `READY` unless all rows have current, evidenced `PASS`. Only the implementer sets `DONE`.

## Check and save

Scenarios, Requirements, and Verification must share the exact same nonempty ID set (one definition, check, and blank unrun row per ID).

Save to the spec folder or `docs/specs/YYYY-MM-DD-<slug>.md` (2–5 kebab-case words). Report path, one line per ID, exclusions, and rerun checks. Stop.
