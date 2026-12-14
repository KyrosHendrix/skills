---
name: tdd
description: "Use only when the user explicitly asks for TDD, a failing test, or a regression test, or when a bug has an obvious cheap local test target. Skip when the test path is unclear, expensive, integration-heavy, or not requested."
---

# TDD bug fix

Make broken behavior executable before editing production code when a cheap, focused test path exists.

## Steps

1. Identify expected behavior, actual behavior, affected path, and smallest observable reproduction.
2. Pick the narrowest existing test setup for that codepath. Do not build new test infrastructure for a small fix.
3. Write one focused regression test before editing production code, testing behavior per [test-behavior-not-implementation](../principles/test-behavior-not-implementation.md). Use `GLOSSARY.md` terms if present. Make flaky bugs deterministic where possible and document the locked signal.
4. Run the test before fixing and confirm it fails for the intended reason. If it passes or fails for another reason, fix the test or repro first.
5. Make the smallest production change that restores expected behavior while preserving nearby contracts.
6. Rerun the regression test and nearby checks. Consider sibling coverage only after proving the core fix.

## When a test is impractical

Use the closest executable regression check instead: a targeted script, reproduction command, browser run, snapshot comparison, log assertion, or focused integration probe. Prefer no new test over a bad test that mostly exercises mocks, internal implementation details, timing, unrelated global state, broad fixture churn, or would be deleted right after proving the fix.

## Guardrails

- Avoid mock drift. Verify mock returns, throws, and writes against real responses, dependency docs or types, or contract tests.
- Never change test expectations to fit broken code. Weaken existing assertions only for a genuine, justified contract change.

## Report

Name the failing-before test or check and its failure, the passing-after rerun, and nearby checks. If failing-before evidence could not be demonstrated, explain why and name the regression check used instead.
